# M3-1-B（R1 端）正式 WebSocket Client 与连接握手实施报告

- **阶段**：M3-1-B（R1 端，正式 WebSocket Client / 连接握手 / 状态管理 / 真机联调）
- **日期**：2026-12-21
- **项目**：Phicomm R1 XiaoZhi Client（`Phicomm_R1_XiaoZhi_Client-2.0.5`）
- **依据**：
  - TV 项目 `docs/M3_Master_Taskbook.md`（V1.4）
  - TV 项目 `docs/R1-TV_Communication_Design_V1.md`（协议 V1.2 / 应用协议版本 V1，参数冻结）
  - TV 项目 `docs/M3_1_B_TV_Implementation_Report.md`（TV 端正式 Server 实施与接口行为）
  - `r1docs/R1_PROJECT_STATUS.md`、`r1docs/R1_M3_0_BASELINE_REPORT.md`、`r1docs/R1_M3_1_A_Technical_Validation_Report.md`、`r1docs/R1_REFACTOR_SOURCE_AUDIT.md`、`r1docs/R1_REFACTOR_FILE_INVENTORY.csv`
- **结论摘要**：
  - R1 端正式 `TvLinkWs`（Java-WebSocket 1.6.0 `WebSocketClient`）、`TvConfig`、`Slf4jProviderBootstrap` 已实现并集成到 `XzBootstrap.buildPipeline()`（只初始化，不自动连接）。
  - 正式路径 `/api/v1/r1/audio`、子协议 `r1-tv-audio`、`hello` / `hello.ack` 握手、状态模型（`DISCONNECTED`/`CONNECTING`/`CONNECTED`/`READY`/`CLOSING`/`ERROR`）、主动断开与资源释放、错误/不支持消息处理已实现。
  - M3-1-A 临时组件 `cn.workbuddy.r1client.m3validation.M3ValidationWsClient`、`WebConsole` 的 `op=m3ws` 分支、设备上的 `files/m3_1_a_test.conf` 已清理。
  - 完整构建链路 `javac → R8 → dex → Smali 合并回编 → Janus 验签` 通过；最终 APK `32,324,287 B`，Janus `verify_v1` PASS，原厂 134 个 ZIP 条目 / Manifest / resources.arsc / 签名文件逐字节未变。
  - **真实 T1（Android 7.1.2 / API 25）与真实 R1（Android 5.1.1 / API 22）联调完成**：路径/子协议协商、正式 `hello` / `hello.ack`、READY、R1 主动断开、TV 主动停止服务（`server stopping` 1001）、TV 重启后 R1 保持断开并手动重连成功、R1 进程重启后无自动连接并使用同一 `device_id` 重新握手成功。
  - **未实现且按任务禁止未实现**：UDP 52180 发现、自动发现、自动重连/退避、`wakeup` / `session.*` / `audio.play` 应用消息、PCM 传输、开机自启。
  - 既有 **OpusCodec 初始化失败 / `libr1opus.so` 加载失败** 问题原样保留、未修复、未绕过，独立记录（见 §12）。

---

## 1. 修改文件清单

### 1.1 新增正式源码（`04-build-scripts/device/v2src/cn/workbuddy/r1client/`）

| 文件 | 职责 |
|---|---|
| `Slf4jProviderBootstrap.java` | 在首次触发 SLF4J `LoggerFactory` 初始化前设置 `slf4j.provider=org.slf4j.nop.NOPServiceProvider`（幂等，API 1+） |
| `TvConfig.java` | TV 连接端点配置（调试文件 `files/tv_ws_debug.conf`，host 必填 / port 可省略默认 52181）、R1 设备身份持久化（`r1-<UUID>` / 失败回退 `r1-001`）、后续 UDP 发现注入入口 `applyDiscoveredEndpoint(...)`；不实现任何 UDP/网络发现 |
| `TvLinkWs.java` | 正式 WebSocket Client 封装与状态机：Java-WebSocket 1.6.0 `WebSocketClient`、Draft_6455 + 子协议 `r1-tv-audio`、路径来自配置、`hello` / `hello.ack` 校验、错误与不支持消息处理、主动断开与资源释放、状态快照 |

### 1.2 修改的现有源码

| 文件 | 改动 |
|---|---|
| `XzBootstrap.java` | ① `buildPipeline()` 开头调用 `Slf4jProviderBootstrap.ensure()`；② 新增 `tvConfig` / `tvLink` 字段与独立初始化块（只创建组件，不连接；try/catch 隔离，失败仅记日志）；③ 新增 `tvLink()` / `tvLinkControl(action)` 调试控制入口；未删除或改写既有 `XiaoZhiWs` / `OtaClient` / `WakeupBridge` / `AudioCapture` / `SessionController` / `TtsPlayer` 初始化链 |
| `WebConsole.java` | 删除 M3-1-A 临时 `op=m3ws` 分支，新增正式调试入口 `op=tvws&v=connect|disconnect|status|shutdown`（仅手动触发；不实现自动发现/自动重连） |

### 1.3 删除的 M3-1-A 临时源码

| 文件/目录 | 处理 |
|---|---|
| `04-build-scripts/device/v2src/cn/workbuddy/r1client/m3validation/M3ValidationWsClient.java` | 已删除；`m3validation` 空目录已移除 |
| `WebConsole.java` 中 `op=m3ws` 临时分支 | 已删除 |
| 设备 `/data/data/com.phicomm.speaker.device/files/m3_1_a_test.conf` | 已通过 `run-as` 删除 |
| 设备 `/data/local/tmp/XiaoZhi_Unisound_V2.0.5.apk` | 测试后已删除 |

### 1.4 明确未修改

未修改 `SessionController.java`、`TtsPlayer.java`、`OpusCodec.java`、`AudioCapture.java`、`WakeupBridge.java`、`VoicePower.java`、`R1Lights.java`、`XiaoZhiWs.java`、`OtaClient.java`、`keep_v23.pro`、`build_rel_V205.sh`、`build_v205.sh`、`uni_smali/` 任何 Smali（A1～A10）、`Unisound.apk`、`resources.arsc`、原厂 Manifest/签名文件、`libr1opus.so`；未改动 `01-parasite-src/`；未改动 TV 项目仓库源码。

### 1.5 文档与证据

- 新增 `r1docs/R1_M3_1_B_Implementation_Report.md`（本报告）
- 更新 `r1docs/R1_PROJECT_STATUS.md`、`r1docs/R1_REFACTOR_SOURCE_AUDIT.md`（追加阶段记录，不改写历史调查事实）
- 本地证据：`r1docs/evidence/m3-1-b/`（构建、dex/APK 完整性、设备环境、响应记录、R1/T1 logcat、唤醒回归记录）

---

## 2. 正式 Client 架构与生命周期

### 2.1 组件职责

- **`TvLinkWs`**：唯一正式通信组件；内部静态类 `Client extends org.java_websocket.client.WebSocketClient`，使用组合方式持有并管理其回调，不把 `WebSocketClient` 直接暴露给业务层。
- **`TvConfig`**：配置与身份解析；不发起网络请求；不实现 UDP 发现。
- **`Slf4jProviderBootstrap`**：只负责 SLF4J provider 系统属性设置。
- **`XzBootstrap`**：唯一装配点，创建 `TvConfig` + `TvLinkWs` 并保存引用；**不调用 `connect()`**。
- **`WebConsole`（`op=tvws`）**：明确的联调测试入口，手动触发连接/断开/状态/释放；不接入 `SessionController` 任何业务路径。

### 2.2 初始化与销毁

- 初始化：`XzBootstrap.buildPipeline()` 在既有初始化序列末尾、WebConsole 启动之前创建 `TvConfig(app)` 与 `TvLinkWs(tvConfig)`，用独立 `try/catch` 包裹；异常只记 `tv link init FAILED` 并置空，**不影响原厂唤醒、音频采集、播放链路**。
- 连接触发：仅通过 `op=tvws&v=connect` → `XzBootstrap.tvLinkControl("connect")` → `TvLinkWs.connect()` 手动触发；**`SessionController.onWakeup()` 无任何 WebSocket 连接逻辑**，唤醒事件不会自动连接或恢复旧连接。
- 断开/释放：`op=tvws&v=disconnect|stop|release` 或 `shutdown` → `TvLinkWs.disconnect()/shutdown()`；幂等、有界等待关闭（2.5 s + 0.8 s 强关宽限），成功后清理 `current` 引用、握手字段，WebSocket 线程归 0。
- 进程退出：嵌入式宿主（原厂 Application）无 onTerminate 回调；进程结束时 OS 回收 Socket/线程。组件提供 `disconnect()`/`shutdown()` 供显式释放，且重复释放幂等。
- 防重复：`connect()` 在 `CONNECTING`/`CONNECTED`/`READY`/`CLOSING` 状态直接拒绝（`ERR already active state=...`）；`disconnect()` 重复调用幂等；旧连接的迟到回调按 `Client` 实例 identity 与 `current` 比对后忽略。

### 2.3 并发与状态可观察性

- 生命周期变更与状态字段由 `lock` 串行保护；对外状态字段为 `volatile`，状态读取不阻塞原厂音频线程。
- 所有关键事件使用 `android.util.Log` + 统一字段风格：`module=tv_ws stage=... event=...`。
- 状态文本 `statusText()` 提供 `state`、`id`、`endpoint`、`negotiatedProtocol`、`tvDeviceId`、`lastError`、`lastClose`、计数、`slf4jProvider`、Java-WebSocket 线程摘要。

### 2.4 SLF4J Provider 保证顺序

1. `XzBootstrap.buildPipeline()` 第一行（`SessionLog.init(app)` 之前）调用 `Slf4jProviderBootstrap.ensure()`。
2. `TvLinkWs` 类静态初始化块首先调用 `Slf4jProviderBootstrap.ensure()`，且 `TvLinkWs` 不继承 `WebSocketClient`（避免父类初始化先触发 Java-WebSocket 的 `LoggerFactory`）；实际 `WebSocketClient` 子类 `Client` 在 `connect()` 内实例化，晚于属性设置。
3. 真机启动日志确认：
   - `I/R1_SLF4J: slf4j_provider_set prop=slf4j.provider value=org.slf4j.nop.NOPServiceProvider prev=null`
   - `I/XZ: tv link init ok (M3-1-B, no auto connect)`
   - `status` 输出 `slf4jProvider=org.slf4j.nop.NOPServiceProvider`；无 `No SLF4J providers were found` 或 `NoClassDefFoundError`。
4. 正式代码不使用 SLF4J API / fluent API，仅使用 `android.util.Log`；`keep_v23.pro` 保持 M3-1-A 的最小规则 `-keep class org.slf4j.nop.NOPServiceProvider { *; }` 不变。

---

## 3. TV 地址与端口配置方式

- 本阶段仅手动测试配置：`files/tv_ws_debug.conf`（应用私有目录）。
  ```text
  host=192.168.1.101
  port=52181
  ```
  - `host` 必填，校验长度/非法字符（空白、`/`、`\`、`@`、`?`、`#`、`=`）；
  - `port` 省略时使用默认测试端口 `52181`（常量，允许冻结默认值），显式非法端口报错；
  - 路径/子协议/协议版本不放在调试文件：固定默认 `/api/v1/r1/audio`、`r1-tv-audio`、`1`；
  - 代码中**没有写死任何具体 TV IP**；缺少/非法配置时 `connect()` 返回明确 `ERR config error: ...` 并置 `ERROR`，不发起网络请求。
- 后续 M3-1-C 注入能力：`TvConfig.applyDiscoveredEndpoint(tvIp, wsPort, wsPath, wsProtocol, wsProtocolVersion)` 校验并保存“发现端点”，优先级高于调试文件；`resolveEndpoint()` 优先返回发现端点。校验要求 `ws_path` 以 `/` 开头、`ws_port` 1..65535、`ws_protocol == r1-tv-audio`、`ws_protocol_version == 1`；不合法返回 false 并记录拒绝原因。**本阶段未实现 UDP 52180 发现协议，也未调用该注入方法。**
- R1 设备身份：`SharedPreferences("r1_ws_identity")` 持久化 `r1_device_id`，首次生成 `r1-<UUID>`，异常回退 `r1-001`；`device_name` 固定为协议示例值 `R1 Speaker`。协议未定义生成规则，作为实现选择列入遗留待确认项。

---

## 4. `hello` / `hello.ack` 字段及处理流程

### 4.1 字段（严格按协议 §3.2 / §5.5）

R1 → TV `hello`（仅 5 个字段）：

```json
{
  "type": "hello",
  "protocol": "r1-tv-audio",
  "version": 1,
  "device_id": "r1-<uuid>",
  "device_name": "R1 Speaker"
}
```

TV → R1 `hello.ack` 校验字段：

| 字段 | 校验规则 |
|---|---|
| `type` | 必须为字符串 `hello.ack` |
| `version` | 必须为数值整数且等于 `1`；不等于 1 → 发送协议 `error`（`UNSUPPORTED_VERSION` / `Protocol version not supported`）→ Close 1008 → `ERROR`；缺失/非数值/非整数 → 记录原因并 Close 1008 → `ERROR` |
| `status` | 必须为字符串 `ok`，否则记录原因并 Close 1008 → `ERROR` |
| `device_id` | 必须为非空字符串（trim 后非空），保存为 `tvDeviceId` |
| 未知字段 | 忽略（不进入状态，不修改协议） |

协议 `error` 消息：解析 `code` / `message` 并记录为 `tv_error`，清理握手状态、Close 1008、置 `ERROR`。

### 4.2 处理流程与消息边界

1. WebSocket 连接成功（HTTP 101 且协商子协议与配置一致）→ 状态 `CONNECTED` → 发送一次正式 `hello`。
2. 收到合法 `hello.ack` 且仍为当前连接/处于 `CONNECTED` → 状态 `READY`，记录 `tv_device_id`、`negotiatedProtocol`。
3. 握手前收到非 `hello.ack` 文本（如 `wakeup`、`session.ready` 等）→ 发送协议 `error`（`INTERNAL_ERROR` / `Message not supported`）→ Close 1008 → `ERROR`。
4. 握手后（`READY`）收到**任何**文本消息（包括重复 `hello` 及其他业务消息）→ 发送 `error`（`INTERNAL_ERROR` / `Message not supported`）→ Close 1008 → `ERROR`。
5. 收到任何二进制帧（PCM 属 M3-2，本阶段不支持）→ 发送 `error`（`INTERNAL_ERROR` / `Message not supported`）→ Close 1008 → `ERROR`。
6. 非法 JSON、子协议不匹配、非 101 状态 → 记录明确 reason 并 Close 1008 → `ERROR`（不自行新增协议错误码）。
7. 连接关闭：清理 `negotiatedProtocol` / `tvDeviceId`；若为正常主动关闭/远端正常关闭 → `DISCONNECTED`；若为连接前失败/关闭 → `ERROR` + 明确 `lastError`。
8. 本阶段**不发送**除 `hello`、协议 `error` 之外的任何应用消息；**不新增** `device.register`、`tts.*` 等消息。
9. 本握手仅完成协议版本/设备信息确认，**不是安全认证**；配对/认证方案仍未冻结。

---

## 5. 连接状态模型

枚举：`TvLinkWs.State`：`DISCONNECTED`、`CONNECTING`、`CONNECTED`、`READY`、`CLOSING`、`ERROR`。

| 状态 | 含义 / 进入条件 | 离开 |
|---|---|---|
| `DISCONNECTED` | 未连接 / 正常断开完成（初始状态） | `connect()` 成功发起 → `CONNECTING` |
| `CONNECTING` | 配置解析成功、已创建 Client 并调用异步 `connect()` | `onOpen` → `CONNECTED`；`onError`/`onClose`/配置失败 → `ERROR`；`disconnect()` → `CLOSING` |
| `CONNECTED` | WebSocket 已连接且子协议匹配，已发送 `hello`，等待 `hello.ack` | 合法 ack → `READY`；握手失败/错误/不支持消息 → `ERROR`；断开 → `DISCONNECTED`/`ERROR` |
| `READY` | 握手成功（协议版本/字段校验通过） | 主动断开 → `CLOSING`→`DISCONNECTED`；远端断开 → `DISCONNECTED`；错误/不支持消息 → `ERROR` |
| `CLOSING` | 已请求关闭，等待关闭完成 | `onClose` → `DISCONNECTED`；关闭超时 → `ERROR` |
| `ERROR` | 配置错误、连接失败、握手失败、协议错误、关闭超时 | 下次 `connect()` 重置为 `CONNECTING`；显式 `disconnect()` 重置为 `DISCONNECTED` |

- 状态转换在 `lock` 内完成；`READY` 不会在断开/失败后残留（`onClose` / `failHandshake` 均清理握手字段）。
- 重建连接必须重新执行 `hello`/`hello.ack`；新连接实例使用新 `id`，不继承上一连接 `READY`。
- 真机实测覆盖：`DISCONNECTED → CONNECTING → CONNECTED → READY`（日志完整）、`READY → CLOSING → DISCONNECTED`、远端 1001 `server stopping` 主动关闭、R1 进程被杀后 TV 观察 1006、连接被拒绝 → `ERROR` + 明确 `lastError`（`ConnectException ... ECONNREFUSED`）并能再次连接成功。

---

## 6. M3-1-A 临时代码清理清单

| 项目 | 结果 |
|---|---|
| `m3validation/M3ValidationWsClient.java` 与 `m3validation` 目录 | 已删除；源码/最终 dex 检索 `M3ValidationWsClient` 为 0 |
| `WebConsole.java` `op=m3ws` 分支与 TEMP 注释 | 已删除；替换为正式 `op=tvws` 手动调试入口 |
| 设备 `files/m3_1_a_test.conf` | 已删除（设备验证 `No such file or directory`） |
| 临时测试 APK | 已删除 |
| Java-WebSocket 1.6.0 / SLF4J API 2.0.13 / SLF4J NOP 2.0.13 依赖与 `keep_v23.pro` 最小 keep | 保留（正式依赖，未改版本） |
| M3-1-A 证据目录 `r1docs/evidence/m3-1-a/` | 保留作历史证据 |

---

## 7. 完整构建、R8、dex 和 Janus 验签结果

命令（R1 项目根目录）：

```bash
bash 04-build-scripts/build_check.sh                       # rc=0，全部就绪
JAVA_HOME=F:/Java bash 04-build-scripts/device/build_rel_V205.sh   # rc=0
```

证据：`r1docs/evidence/m3-1-b/build_rel_V205_console.txt`、`build_check.txt`、`dex_check.txt`、`apk_integrity_check.txt`、`build_summary.txt`。

| 项目 | 结果 |
|---|---|
| javac | rc=0，149 classes，0 error；关键 class 自检通过 |
| R8 | rc=0；stand-alone `v22out/classes.dex` 1,026,696 B，`method_ids=4410`，仅既有 `org.jetbrains.annotations` 缺失与资源重名警告 |
| dex 合并 | `v22_merged.dex` 7,075,096 B，`method_ids=45,789 / 65,536`，`class_defs=5,662`，重复类 0；`TvLinkWs`、`TvConfig`、`Slf4jProviderBootstrap`、`TvLinkWs$Client`、`TvLinkWs$State` 均在；`m3validation` 类不在；`org/java_websocket/*` 42 类、`org/slf4j/*` 26 类 |
| API 22 兼容检查 | R8 输出 `Ljava/util/function` 0、`Ljava/lang/invoke` 0；合并 dex `Ljava/util/function` 0，`Ljava/lang/invoke` 3 处经比对属于原厂 `Unisound.apk classes.dex` 原始 3 处且逐字节未变；新增 Java-WebSocket/SLF4J/Client 代码无引用；未引入 `java.time` 等 API 24+ |
| Janus | `dex=7,075,096 B`、`so=312,804 B`、`prefix=7,387,900 B`；`MANIFEST 条目摘要 ok=131 bad=0`；`CERT.SF sha-256-digest-manifest: OK`；`CERT.RSA(PKCS#7) 验签: OK`；**判定 PASS** |
| 最终 APK | `XiaoZhi_Unisound_V2.0.5.apk` 32,324,287 B；SHA-256 `f6922069b9f6631439f95936087d2b3d6ae2cf90ff4a19f068ae29fb4442df28`；`head8=dex\n035\0`，首次 PK 偏移 7,387,900 |
| 原厂内容完整性 | 原厂 134 个 ZIP 条目顺序/CRC/压缩大小/原始大小/内容全部一致（`metadata_diff=0`、`content_mismatch=0`）；`AndroidManifest.xml`、`resources.arsc`、`META-INF/MANIFEST.MF`、`CERT.SF`、`CERT.RSA` 逐字节一致；`Unisound.apk` SHA-256 仍为 `a0548242...41bd7` |
| 源码树版本号 | 构建后 `XzBootstrap.VERSION` 已还原为 `1.3.329`，`_VERSION_dev.bak` 已清除 |

---

## 8. API 22 真机测试环境与日志

证据：`device_env.txt`、`r1_startup_logcat.txt`、`r1_ws_logcat_session1.txt`、`r1_ws_logcat_final.txt`、`final_smoke_responses.txt`。

| 项 | 值 |
|---|---|
| R1 设备 | `rk322x-box` / `phicomm` / `rk322x_echo`，`192.168.1.106`（wlan0 /24） |
| R1 系统 | **Android 5.1.1 / API 22**（`LMY49F release-keys`） |
| R1 应用 | `com.phicomm.speaker.device`，`versionName=V3.2.5.2-`，`versionCode=2`，`targetSdk=21`，`codePath=/data/app/com.phicomm.speaker.device-2` |
| T1 设备 | `q201`，`192.168.1.101`（wlan0 /24） |
| T1 系统 | **Android 7.1.2 / API 25** |
| 测试 PC | Windows，`192.168.1.105`，JDK 17.0.10，`JAVA_HOME=F:/Java` |
| 联调方式 | R1 与 T1 同一局域网真实 Wi-Fi 直连（非 adb reverse）；`adb connect 192.168.1.101` / `192.168.1.106` |
| 安装方式 | `adb push` 到 `/data/local/tmp/` + `adb shell "sh -c 'pm install -r ...'"` → Success（规避该 ROM adbd `/sbin/adbd` 对直接 `pm` 的 `create_subproc_thread` 限制） |
| R1 调试配置 | `files/tv_ws_debug.conf`: `host=192.168.1.101` / `port=52181`（仅设备临时配置，不写入 APK/代码默认值） |

关键启动日志（最终构建，`r1_ws_logcat_final.txt`）：

```text
I/R1_SLF4J( 4561): slf4j_provider_set prop=slf4j.provider value=org.slf4j.nop.NOPServiceProvider prev=null
I/XZ      ( 4561): tv link init ok (M3-1-B, no auto connect)
I/R1_TV_WS( 4561): module=tv_ws stage=connect event=requested id=1 endpoint=ws://192.168.1.101:52181/api/v1/r1/audio protocol=r1-tv-audio version=1 source=debug device_id=r1-df03afa1-1444-4d2f-8599-e3bff002a7e1 device_name=R1 Speaker timeoutMs=5000
I/R1_TV_WS( 4561): module=tv_ws stage=open event=connected id=1 httpStatus=101 negotiatedProtocol=r1-tv-audio uri=ws://192.168.1.101:52181/api/v1/r1/audio
I/R1_TV_WS( 4561): module=tv_ws stage=state event=CONNECTED id=1
I/R1_TV_WS( 4561): module=tv_ws stage=handshake event=hello_sent id=1 type=hello protocol=r1-tv-audio version=1 device_id=r1-df03afa1-1444-4d2f-8599-e3bff002a7e1 device_name=R1 Speaker
I/R1_TV_WS( 4561): module=tv_ws stage=message event=received id=1 state=CONNECTED text={"type":"hello.ack","version":1,"status":"ok","device_id":"tv-2b6936e9-3ac1-40cf-a589-f8cafef6e03e"}
I/R1_TV_WS( 4561): module=tv_ws stage=handshake event=completed id=1 state=READY version=1 tv_device_id=tv-2b6936e9-3ac1-40cf-a589-f8cafef6e03e negotiatedProtocol=r1-tv-audio
I/R1_TV_WS( 4561): module=tv_ws stage=state event=READY id=1
```

---

## 9. T1 与 R1 真实设备联调证据

证据：`final_smoke_responses.txt`、`t1_ws_logcat_final.txt`、`r1_m3_1_b_responses.txt`、`r1_m3_1_b_tv_graceful_stop.txt`、`r1_m3_1_b_tv_restart_reconnect.txt`、`r1_m3_1_b_process_restart.txt`、`t1_ws_logcat.txt`。

### 9.1 正向流程（路径/子协议/握手/READY）

- R1 HTTP 101，协商协议 `r1-tv-audio`，URI `ws://192.168.1.101:52181/api/v1/r1/audio`。
- T1 服务端日志确认：
  ```text
  I/R1WebSocketServer: module=r1_ws stage=handshake event=subprotocol_offer offer='r1-tv-audio' expected='r1-tv-audio' accepted=true
  I/R1WebSocketServer: module=r1_ws stage=handshake event=accepted resource=/api/v1/r1/audio protocolOffer=r1-tv-audio
  I/R1WebSocketServer: module=r1_ws stage=connection event=connected connectionId=4 remote=/192.168.1.106:52005 path=/api/v1/r1/audio subprotocol=r1-tv-audio
  I/R1WebSocketServer: module=r1_ws stage=handshake event=completed connectionId=4 device_id=r1-df03afa1-1444-4d2f-8599-e3bff002a7e1 device_name=R1 Speaker negotiatedProtocol=r1-tv-audio
  ```
- R1 状态：`state=READY ... tvDeviceId=tv-2b6936e9-3ac1-40cf-a589-f8cafef6e03e lastError=- ... wsThreads=count=2`。
- 重复连接请求在 `READY` 被拒绝：`ERR already active state=READY id=1`。

### 9.2 R1 主动断开与清理

- `op=tvws&v=disconnect` → `OK disconnected id=1 state=DISCONNECTED`。
- R1 状态：`state=DISCONNECTED negotiatedProtocol=- tvDeviceId=- lastError=- lastClose=code=1000 reason=r1 client disconnect remote=false ... closeCount=1 ... wsThreads=count=0`。
- 重复断开幂等：`OK already disconnected state=DISCONNECTED prevState=DISCONNECTED`。
- T1 日志：`connection event=closed connectionId=4 ... code=1000 reason=r1 client disconnect remoteInitiated=true handshakeComplete=true nextStatus=LISTENING`。

### 9.3 手动重连、TV 优雅停止与重启

- 断开后手动 `connect` → 新 `id=2` 重新 `hello`/`hello.ack`，T1 `connectionId=6` 新握手完成（状态 `READY`，计数 `connectRequests=2 openCount=2 readyCount=2`）。
- TV UI 点击「停止服务」（`AssistantForegroundService` 停止）：T1 端口 52181/18080 释放，T1 日志 `R1WebSocketServer ... stale_close_ignored remote=/192.168.1.106:58156 code=1001 reason=server stopping ...`、`server event=stopped port=52181`。
- R1 观察到远端关闭：`state=DISCONNECTED ... negotiatedProtocol=- tvDeviceId=- lastClose=code=1001 reason=server stopping remote=true ... wsThreads=count=0`；**未自动重连**。
- TV 重启服务（UI「启动服务」）：端口 52181/18080 恢复监听；R1 仍保持 `DISCONNECTED`；手动 `connect` → `id=5` READY，T1 `connectionId=2` 重新完成握手。
- 另做 TV 进程被终止（`am force-stop`）场景：R1 观察到 `lastClose=code=1006 reason= remote=true`，状态 `DISCONNECTED`、握手清理、线程 0；TV 服务恢复后手动连接成功。

### 9.4 连接失败与恢复

- T1 服务不可达（端口无监听）时 `connect` → R1 状态 `ERROR`，`lastError=client error: ConnectException:failed to connect to /192.168.1.101 (port 52181) after 5000ms: isConnected failed: ECONNREFUSED (Connection refused)`，`wsThreads=count=0`；未无限重试。
- TV 服务恢复后手动 `connect` → READY（无进程崩溃）。

### 9.5 R1 进程重启与设备身份持久化

- 强制停止 R1 应用（模拟进程退出）后 TV 观察到连接关闭 `code=1006 remoteInitiated=true ... nextStatus=LISTENING`。
- 重启 R1 进程：日志 `tv link init ok (M3-1-B, no auto connect)` 与 `slf4j_provider_set`，**无 `device_id_generated` 新生成日志**；状态 `state=DISCONNECTED ... connectRequests=0 ... wsThreads=count=0`（无自动连接）。
- 手动 `connect` 成功，T1 收到同一 `device_id=r1-df03afa1-1444-4d2f-8599-e3bff002a7e1`（`connectionId=3`），说明身份持久化与重连重新握手有效。

---

## 10. 对 A1～A7 Hook、原厂唤醒、AudioCapture、TtsPlayer 的影响分析

- **Smali Hook A1～A10**：未修改 `04-build-scripts/device/uni_smali/` 任何文件；构建脚本内置 Smali 自检（两个 music handler 落点、首帧开播让路等）全过；`XzBootstrap.init(Context)` 类名/签名保持不变。
- **原厂唤醒与播放（回归实测，最终构建）**：
  - 通过既有调试入口 `op=wakeup` 触发原厂唤醒链路：日志可见 `wake ack cue played (260ms)`、`playback started, buffered=260ms`、`AudioCapture started: 16000Hz/out-mono ...`、`handshake done -> LISTENING`；
  - 同一时间 `op=tvws&v=status` 仍为 `state=DISCONNECTED ... connectRequests=1 ...`（与唤醒前一致），T1 无新增 R1 连接日志 → **TvLinkWs 未被唤醒自动连接**，未恢复旧连接；
  - 原厂唤醒后伴随的既有 `OpusCodec.encode` NPE（`FATAL EXCEPTION: pending-flush`）与 M3-1-A 基线一致，独立记录见 §12，非本阶段引入，未被修改或绕过。
- **SessionController**：未修改任何行；`onWakeup()`/`onFrame()`/`pacedFlushLoop` 等业务行为保持原样；`TvLinkWs` 不被其调用。
- **TtsPlayer**：未修改；播放应答提示音路径保持；不因取消 TTS PCM 下行而删除或改写。
- **AudioCapture**：未修改；采集启动日志与基线一致。
- **WebConsole**：仅移除 M3-1-A 临时分支、新增手动 `op=tvws`；原有操作未改动。
- **构建/签名流程**：仅新增 3 个 Java 源文件、删除 1 个临时源文件、修改 2 个现有 Java 源文件；依赖/keep/脚本未动；构建产物仅 dex 前缀体积变化（+13,016 B 相对 M3-1-A APK 32,311,271 B），原厂 ZIP 条目内容与签名文件逐字节一致。
- **结论**：本阶段改动与 8 条不可违反约束一致；未触碰原厂 APK 资源、Manifest 二进制、签名流程、A1～A7 Hook、`TtsPlayer`、`OpusCodec`、`libr1opus.so`、`SessionController` 正式业务。

---

## 11. 协议实现细节与待确认项

1. **握手超时**：协议 V1.2 未定义 `hello`/`hello.ack` 超时；与 TV 端实现一致，本阶段**未发明握手超时定时器**；仅 WebSocket 建连超时 5 s。未完成握手连接由客户端主动断开/服务端停止/异常断开清理。列入待双方确认。
2. **`device_id` 生成规则**：协议仅给示例 `r1-001`；R1 采用 `SharedPreferences("r1_ws_identity")` 持久化 `r1-<UUID>`，异常回退 `r1-001`（与 TV 端 `tv-<UUID>` 策略对应）。列入待确认。
3. **错误映射**：版本不兼容使用协议已定义 `UNSUPPORTED_VERSION` + Close 1008；不支持消息/二进制使用 `INTERNAL_ERROR` / `Message not supported` + Close 1008（与 TV 端行为一致）；`hello.ack` 字段缺失/非法仅记录具体 reason 并 Close 1008，不新增错误码。如需专用错误码需跨项目确认。
4. **连接并发模型**：R1 单活动连接，重复连接请求直接拒绝；TV 端当前为单活动连接、新连接替换旧连接（见 TV 报告）；协议未明确多设备并发上限，保持不扩展。
5. **安全认证**：`hello/hello.ack` 仅确认协议一致与设备信息，不是安全认证；配对/认证机制仍未冻结，不得视为已完成。
6. **状态日志可见性**：本次联调已覆盖正向、断开、远端关闭、失败恢复与重启；未单独用伪造服务端验证 `hello.ack` 版本错误/非法字段/二进制帧的负向路径（代码路径已实现，列入建议补充测试项）。

---

## 12. OpusCodec 已知问题状态（独立记录，未解决）

- **状态：仍然存在（NOT FIXED）**。本阶段未修改 `OpusCodec.java`、`libr1opus.so`、`SessionController.java` 或伴随包/加载路径。
- 启动日志仍显示：`r1client not installed` → `UnsatisfiedLinkError: No implementation found for ... OpusCodec.nativeEncoderCreate` → `opus init failed`。
- `op=wakeup` 触发既有链路时仍出现：`java.lang.NullPointerException ... OpusCodec.encode` at `SessionController.pacedFlushLoop`（`FATAL EXCEPTION: pending-flush`）；进程未退出，`wake ack cue played (260ms)` / `playback started` / `AudioCapture started` 可观察。
- 该问题是 M3-0/M3-1-A 基线已记录的独立问题，**不属于 M3-1-B 引入，也未在 M3-1-B 修复**；仍会阻断完整的原厂唤醒→Opus 上行会话验证。M3 正式通信链路按协议使用 PCM，不依赖 Opus 编码，但既有 XiaoZhi 会话代码路径仍可能触发。

---

## 13. 遗留风险与是否建议进入 M3-1-C

### 13.1 遗留风险 / 待办

1. **真实设备联调完成但仅限本阶段控制握手**：`wakeup`/`session.ready`/PCM/`audio.play` 等均未实现（属后续 M3-1/M3-2/M3-3/M3-5），不得将 M3-1 整体标记完成。
2. **OpusCodec 初始化失败** 未解决（§12），继续阻断完整原厂唤醒会话；需在进入依赖原厂完整语音链路的阶段前由项目负责人决定处置方式（配套包/加载路径/明确不走 Opus 路径）。
3. **握手超时、`device_id` 规则、错误码映射** 待双方确认（§11）。
4. **自动发现/自动连接未实现**：`TvConfig.applyDiscoveredEndpoint(...)` 仅预留接口，未接 UDP 52180；`tv_ws_debug.conf` 仅调试备用，日常使用不得依赖手动配置。
5. **T1 端 UI 停止服务** 过程中发现 `AssistantForegroundService` 的 `ACTION_STOP` 未导出（shell 无法直接 `am startservice`），联调通过 T1 界面按钮停止服务完成；不影响 R1 侧实现，记录供后续 TV 开机自启/验收脚本参考。
6. **TV 端连接断开日志**：优雅停止时 T1 记录 `stale_close_ignored`（其服务端清理活动连接后旧 onClose 被忽略），但 R1 端正确收到 `code=1001 reason=server stopping` 并清理；TV 端日志语义不影响本阶段验收，供 TV 侧后续优化参考。
7. **负向协议测试补充**：建议后续用独立测试 Server 覆盖 `hello.ack` 版本错误/非法字段/不支持消息/二进制帧/握手前消息等边缘路径（当前代码已实现逻辑但未单独真机验证）。
8. **生产配置**：测试设备 R1 上保留了 `files/tv_ws_debug.conf`（指向 T1 `192.168.1.101:52181`）；正式发布或 M3-1-C 自动发现接通后必须移除/覆盖，不能作为默认依赖。

### 13.2 是否建议进入 M3-1-C

**建议进入，但有前置条件**：

- M3-1-B（R1 端正式 Client）已完成并通过真实 T1↔R1 握手、状态清理、重连与重启联调，具备继续开发通信层的基础。
- 进入 M3-1-C（UDP 52180 发现与自动连接）前建议确认：
  1. 项目负责人验收本报告并确认 §11 待确认项（握手超时、device_id、错误映射）；
  2. 明确 OpusCodec 问题处置策略后，再安排涉及原厂完整语音会话的联调；
  3. M3-1-C 需直接使用 `TvConfig.applyDiscoveredEndpoint(...)` 接口注入 `tv_ip/ws_port/ws_path/ws_protocol/ws_protocol_version`，不得绕过本阶段 Client 连接/握手状态机，不得在 `SessionController.onWakeup()` 中新增自动连接；
  4. 保留 M3-1-A/B 的构建链约束（`04-build-scripts/` 唯一源码、`keep_v23.pro` 最小 keep、经典 SLF4J Logger、API 22 兼容）。

---

## 14. 验收标准核对

| 编号 | 验收项目 | 结果 | 依据 |
|---|---|---|---|
| B1 | 正式 Client | **PASS** | `TvLinkWs` 独立组件、组合 Java-WebSocket 1.6.0 Client、状态机与资源释放；§2 |
| B2 | 构建依赖 | **PASS** | Java-WebSocket 1.6.0 + SLF4J 2.0.13 已在 `04-build-scripts/` 构建链（版本未改）；最终 APK 含 42 个 `org/java_websocket/*`、26 个 `org/slf4j/*` 类；§7 |
| B3 | SLF4J | **PASS** | 属性在 buildPipeline 最早 + TvLinkWs 静态块设置；真机日志确认 NOP provider，无 provider 警告/异常；无 fluent API；§2.4、§7 |
| B4 | javac | **PASS** | rc=0，149 classes，0 error；§7 |
| B5 | R8 | **PASS** | rc=0，stand-alone dex 1,026,696 B，method_ids 4410；§7 |
| B6 | dex | **PASS** | 合并 dex 7,075,096 B，45,789/65,536，5,662 类，0 重复；新增类完整；无新增 API 24+ 引用；§7 |
| B7 | Janus | **PASS** | `verify_v1` PASS，MANIFEST 131 条 OK，CERT.SF/RSA OK，原厂 134 条目/资源/签名逐字节未变；§7 |
| B8 | 路径和子协议 | **PASS** | R1 `httpStatus=101 negotiatedProtocol=r1-tv-audio`；T1 `resource=/api/v1/r1/audio subprotocol=r1-tv-audio`；§9.1 |
| B9 | 握手 | **PASS** | 正式 `hello` 5 字段发送；收到并校验正式 `hello.ack` 后 READY；T1 `handshake event=completed`；§9.1 |
| B10 | 状态 | **PASS** | CONNECTED/READY/CLOSING/DISCONNECTED/ERROR 真机转换；断开清理、失败恢复、重连重新握手、旧状态不残留；§5、§9 |
| B11 | 真机联调 | **PASS** | T1 API 25 ↔ R1 API 22 真实局域网握手、断开、TV 停止/重启、R1 进程重启、手动重连均通过；§9 |
| B12 | 临时代码 | **PASS** | `m3validation` 源码/目录、`op=m3ws` 分支、设备 `m3_1_a_test.conf` 已清理；dex 无临时类；§6 |
| B13 | 原厂链路 | **PASS（有范围说明）** | 未改 Hook/原厂音频/TtsPlayer/SessionController；`op=wakeup` 实测 `wake ack cue played`、`playback started`、`AudioCapture started`、`handshake done`；TvLinkWs 保持 DISCONNECTED 未自动连接；完整 Opus 唤醒会话仍受既有 OpusCodec 问题阻断（独立 NOT TESTED，非本阶段回归）；§10、§12 |
| B14 | 边界 | **PASS** | 未实现 UDP 52180 发现/自动重连/wakeup/session.*/audio.play/PCM；`applyDiscoveredEndpoint` 仅预留注入接口未接发现；未改 `SessionController` 业务、`TtsPlayer`、`OpusCodec`、`libr1opus.so`、A1～A10 Smali、签名/资源/Manifest；§1.4、§3 |

> 说明：B11 为 R1 端实施的 T1↔R1 真机联调证据；M3-1 整体的后续 UDP 发现/自动连接（M3-1-C 范围）尚未实施，不将 M3-1 标记为全部完成。
