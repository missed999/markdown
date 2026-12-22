# M3-1-C（R1 端，阶段二）实施与双端真机验证报告

- **任务**：M3-1-C UDP 自动发现、自动连接与断线恢复（阶段二：R1 端实施 + T1/R1 双端真机联调）
- **日期**：2026-12-22
- **依据**：TV 项目 `docs/R1-TV_Communication_Design_V1.md` V1.2（§16 自动发现与自动连接、§16.3 发现层消息 V1、§16.4 退避、§16.6 调试备用、§16.7 端口冻结、§16.9 验收）、`docs/M3_Master_Taskbook.md`、`r1docs/R1_PROJECT_STATUS.md`、`r1docs/R1_M3_0_BASELINE_REPORT.md`、`r1docs/R1_M3_1_B_Implementation_Report.md`
- **状态声明**：
  - **R1 端阶段二代码实施完成，宿主侧纯逻辑自测与完整构建链（javac → R8 → dex → Smali 合并 → Janus 验签 → APK 完整性）通过**。
  - **双端真机验证（T1 192.168.1.101 ↔ R1 192.168.1.106）已执行（2026-12-22）**：自动发现/自动连接/启动顺序/断线恢复/退避/IP 变化/5 秒握手超时/端口占用日志/device_id/连接与语音会话分离等核心场景 **PASS**；过程中发现并修复 **R1 半开连接不检测**缺陷（启用 10 秒 WebSocket 原生 Ping/Pong 活性检测，重建 APK 并重装后重测通过）。
  - **未执行/受限项**：R1 Wi-Fi 关闭/恢复真机（R1 无 root，关闭 Wi-Fi 后控制通道不可远程恢复）、路由器重启、旧连接超时并发替换场景；T1 开机自启仍受 ROM 限制（阶段一 FAIL 延续）；双端同时重启后曾出现一次 R1 系统卡死（用户断电恢复，原因未确认，列入观察）；既有 OpusCodec 初始化失败仍独立未解决。
  - **M3-1-C 核心功能与关键真机场景已通过；最终验收结论待项目负责人确认**（不得由实施方单方面标记）；M3-1-B 结论不回退；M5 冻结不变。
  - 未实现 PCM、ASR、TTS、`wakeup`/`session.*`/`audio.play`；未触碰 OpusCodec 既有问题（独立追踪）。

---

## 1. 修改文件清单

### 1.1 新增正式源码（`04-build-scripts/device/v2src/cn/workbuddy/r1client/`）

| 文件 | 职责 |
|---|---|
| `TvDeviceIdentity.java` | 设备身份解析纯逻辑（持久化 UUID 读取/校验、首次生成持久化、历史 `r1-001` 拒绝并重生成、持久化失败临时 UUID、UUID 生成失败返回 FAILED、禁止固定 ID 回退） |
| `TvRetryPolicy.java` | 1/2/4/8/16/30s 退避策略（封顶 30s，READY 后 reset） |
| `TvDiscoveryProtocol.java` | UDP 发现层消息 V1 纯协议实现：`r1.tv.discover` 请求构造、`tv.r1.discover.ack` 严格校验与解析（类型/版本/必填字段/类型/取值/未知字段忽略） |
| `TvDiscoveryClient.java` | UDP 52180 发现客户端：每轮独立 `DatagramSocket`（广播使能、2000ms 等待、150ms 轮询便于取消）、枚举当前 IPv4 接口子网广播地址 + `255.255.255.255` 兜底、首次合法响应即接受、finally 关闭 Socket |
| `TvAutoConnector.java` | 自动发现/自动连接/断线恢复管理器：单工作线程状态机（`DISCONNECTED → DISCOVERING → CONNECTING → CONNECTED → READY`）、`applyDiscoveredEndpoint(...)` 注入、复用既有 `TvLinkWs`、退避重试、网络变化监听（API 21+ `registerNetworkCallback`）、旧连接/旧任务隔离、不启动录音/语音会话 |

### 1.2 修改的现有源码

| 文件 | 改动 |
|---|---|
| `TvConfig.java` | `resolveIdentity()` 迁移到 `TvDeviceIdentity` 规则：删除 `r1-001` 回退；持久化读取/写入异常、临时 UUID 明确警告日志；身份无法生成时抛 `IllegalStateException`；`DEFAULT_DEVICE_NAME` 引用统一常量；`applyDiscoveredEndpoint(...)`/`clearDiscoveredEndpoint()` 既有接口保持不变并被自动连接管理器调用 |
| `TvLinkWs.java` | ① 新增 5 秒应用层握手超时：`onOpen` 起计时，超时任务绑定具体 `Client` 实例 + id + `handshakeCompleted`，仅当前连接仍为 `CONNECTED` 且未完成握手时置 ERROR、通知并 Close 1008 `handshake timeout`；旧连接迟到任务只记 `timeout_ignored`；握手中止/成功/关闭/替换/断开/ shutdown 取消任务并关闭单线程定时器（无残留线程）。② 新增 `Listener` 状态回调（回调在内部 `lock` 外执行），供自动连接管理器感知 CONNECTED/READY/ERROR/关闭。③ 既有路径/子协议/`hello`/`hello.ack`/单活动连接/旧回调 identity 忽略逻辑保持不变。④ **真机测试修复**：`setConnectionLostTimeout` 由 `0` 改为 `10` 秒（WebSocket 原生 Ping/Pong 活性检测，协议 §11.4 允许），检测 TV 重启/断电产生的半开连接并触发自动重连；日志增加 `connectionLostTimeoutSec=10` |
| `XzBootstrap.java` | `buildPipeline()` 7d 步骤改为 M3-1-C：创建 `TvConfig` → 预先 `resolveIdentity()` 校验（失败则初始化失败，不创建连接组件）→ `TvLinkWs` → `TvAutoConnector` → `start()` 自动发现/连接；独立 `try/catch` 隔离，异常仅记录日志，原厂唤醒/音频链路不受影响；`tvLinkControl` 的 `op=tvws` 调试动作改为经 `TvAutoConnector` 转发（`connect` 立即触发发现/连接、`disconnect` 暂停自动重连并断开、`shutdown` 释放线程/Socket/监听），新增 `tvAutoConnector()` 访问器 |
| `WebConsole.java` | 仅更新 `op=tvws` 注释说明其调试定位与安全边界；未改动其它逻辑/页面 |

### 1.3 新增测试与证据

| 文件 | 内容 |
|---|---|
| `r1docs/evidence/m3-1-c/tests/TvCoreLogicSelfTest.java` | 宿主 JVM 纯逻辑自测：设备身份 30+ 断言、退避序列、发现请求/响应 60+ 断言（94 项全通过） |
| `r1docs/evidence/m3-1-c/logs/core_logic_selftest.txt` | 纯逻辑自测结果：`passed=94 failed=0` |
| `r1docs/evidence/m3-1-c/logs/build_rel_V205_console.txt` | 完整构建链控制台输出（rc=0，Janus verify_v1 PASS） |
| `r1docs/evidence/m3-1-c/logs/dex_check.txt` | R8/合并 dex 检查（method_ids、新增类、API 22 引用检查、Smali 产物） |
| `r1docs/evidence/m3-1-c/logs/apk_integrity_check.txt` | APK 大小/SHA-256、原厂 134 条目与 Manifest/resources/签名逐字节对比 |
| `r1docs/evidence/m3-1-c/logs/device_precheck.txt` | R1 `adb connect 192.168.1.106` 设备环境、现有身份持久化、调试配置与 T1 端口只读检查 |
| `r1docs/evidence/m3-1-c/logs/01_*`～`16_*` | 2026-12-22 双端真机验证日志（首次连接、启动顺序、T1/R1 重启、T1 Wi-Fi 开关、IP 变化、WS 端口阻断、握手超时桩、端口占用、device_id、唤醒/会话分离、最终恢复等，见 §7） |
| `r1docs/evidence/m3-1-c/tests/{TvCoreLogicSelfTest.java,t1_wifi_toggle.sh,t1_wifi_test.sh,pc_stub_ws_no_ack.py,stub/*}` | 宿主纯逻辑自测、T1 Wi-Fi 定时开关脚本、异常场景 PC/设备桩源码 |
| `r1docs/evidence/m3-1-c/logs/build_rel_V205_console_fix1.txt` | 修复半开连接检测后的重建构建控制台输出（rc=0，Janus PASS） |

### 1.4 明确未修改

- 未修改 `SessionController.java`、`AudioCapture.java`、`TtsPlayer.java`、`OpusCodec.java`、`WakeupBridge.java`、`VoicePower.java`、`R1Lights.java`、`XiaoZhiWs.java`、`OtaClient.java`、`libr1opus.so`、`keep_v23.pro`、`build_rel_V205.sh`、`build_v205.sh`、`Unity/Unisound.apk`、`uni_smali/` 任何 Smali Hook、原厂 Manifest/resources/签名文件。
- 未改动 `01-parasite-src/`；未改动 TV 项目源码；TV 侧文档同步（M3-1-C 阶段二结果登记）在双端真机完成后执行。
- 未新增依赖、未改动已冻结参数（UDP 52180、TCP 52181、`/api/v1/r1/audio`、`r1-tv-audio`、V1、Java-WebSocket 1.6.0）。
- 未实现 PCM/ASR/TTS/`wakeup`/`session.*`/`audio.play`；未修改原厂唤醒流程；未调用 `enterASR()`/启动 `AudioCapture`。

---

## 2. UDP Discovery Client 实现说明

- **端口与消息**：严格按协议 §16.3：
  - 请求（R1 → TV 子网广播 UDP 52180）：`{"type":"r1.tv.discover","discover_version":1,"device_id":"r1-<UUID>","device_name":"R1 Speaker","timestamp":<ms>}`；
  - 响应（TV → R1 单播）：`tv.r1.discover.ack`，校验 `type`、`discover_version==1`（整数，拒绝字符串/小数/其它版本）、`device_id` 非空、可选 `device_name`（若出现非 null 必须为字符串）、必填 `timestamp` 正整数、`tv_ip` 合法可连接 IPv4 字面量（拒绝主机名、0.0.0.0、回环、组播/保留、前导零、越界）、`ws_port` 1..65535 整数、`ws_path` 以 `/` 开头且无空白/`#`/`?`、`ws_protocol=="r1-tv-audio"`、`ws_protocol_version==1`；未知字段忽略；非法 JSON/超长（>4096 字符）/类型错误一律拒绝并记录原因，不抛异常。
- **广播目标**：每轮重新枚举 `NetworkInterface.getInterfaceAddresses()`，对每个 up 且非 loopback 的 IPv4 接口取 `InterfaceAddress.getBroadcast()`，并追加 `255.255.255.255` 兜底（去重）；每次发送单独捕获异常并继续其它目标；目标为空/全部发送失败返回明确失败原因。
- **超时与取消**：请求发送后等待 2000ms（协议 §16.3.3 建议值）；接收循环使用 150ms 轮询，可由上层 `CancelCheck`（shutdown / 暂停 / 网络丢失）尽快取消；每轮独立 `DatagramSocket`，`finally` 关闭，无长驻 Socket 泄漏。
- **多 TV / 重复响应**：遵守 §16.3.4「先到先得」——本轮收到第一个合法响应立即接受并停止接收，其余忽略；同一时刻只有一条连接流程（单工作线程 + `TvLinkWs` 单活动连接约束），不会因重复响应/重复发现创建多个连接。
- **地址来源**：连接地址使用响应中的 `tv_ip` 与 `ws_port`、`ws_path`、`ws_protocol`、`ws_protocol_version`，通过既有 `TvConfig.applyDiscoveredEndpoint(tvIp, wsPort, wsPath, wsProtocol, wsProtocolVersion)` 注入；不硬编码 TV IP，不假设响应来源地址即 TV 长期地址。
- **调试备用（§16.6）**：仅当本轮发现无合法响应且设备存在可读 `files/tv_ws_debug.conf` 时，才回退尝试调试配置端点；发现失败时调用 `config.clearDiscoveredEndpoint()` 清除旧发现端点，避免无限重试过期 IP。日常连接以自动发现为准，不依赖该文件或 `op=tvws`。
- **限制与说明**：`timestamp` 的「明显异常旧消息」协议未量化阈值，与 TV 端一致仅校验必填正整数，未自行引入时间窗；发现不构成认证（§16.1），配对认证仍待决策。

---

## 3. `applyDiscoveredEndpoint(...)` 接入与自动连接/重连实现说明

- **接入**：`TvAutoConnector.runAttempt()` 发现成功后调用 `TvConfig.applyDiscoveredEndpoint(...)`；返回 false 时记录 `endpoint_rejected` 并按失败处理（不会绕过校验）。连接始终通过既有 `TvLinkWs.connect()` → `hello`/`hello.ack`，未新建任何 WebSocket Client、未修改 M3-1-B 握手协议。
- **单流程与资源**：`TvAutoConnector` 仅一条守护工作线程 `tv-auto-connector` 驱动「发现 → 注入 → 连接 → 等待 READY → 待机等待断线」；同一时刻最多一次发现、一次连接尝试；`TvLinkWs.connect()` 自身拒绝重复活动连接。每次发现结束关闭 Socket；每次连接失败/中止/暂停/关闭都调用 `TvLinkWs.disconnect()` 取消定时任务并释放 WebSocket 线程。
- **退避策略**：`TvRetryPolicy` 严格输出 `1000 → 2000 → 4000 → 8000 → 16000 → 30000 → 30000 …` ms；成功 READY 后 `reset()`；发现失败、连接失败/断线共用该策略；README 协议允许的「网络恢复/手动触发立即重试」通过 `earlyTriggerSeq` 打断退避等待，不额外创建定时任务。
- **断线与恢复触发**：
  - TV 关闭/服务停止/连接异常断开：`TvLinkWs.Listener` 通知状态离开 READY，管理器结束待机、清理连接并按退避重新发现（下一轮重新 UDP 发现获取最新 `tv_ip/ws_port`，不重试旧 IP）；
  - R1 Wi-Fi 断开：`ConnectivityManager.NetworkCallback.onLost` 置 `networkAvailable=false` 并唤醒管理器，主动断开当前连接并进入等待网络状态（期间每 5s 探测兜底，不空转刷屏）；Wi-Fi 恢复 `onAvailable` 置可用并立即触发一轮发现；
  - TV 重启 / TV IP 变化：旧 TCP 断开后走上述重新发现路径，自然获得新地址；
  - R1 进程重启：`XzBootstrap` 启动时自动 `start()` 重新发现，不依赖上次内存状态；
  - 网络监听回调仅唤醒/置标志，不执行阻塞网络操作。
- **旧连接隔离**：`TvLinkWs` 既有 `c != current` 忽略旧回调逻辑保留；新增监听回调仅在当前活动连接真实迁移时触发；握手超时任务绑定 `Client` 实例 + `activeId` + `handshakeCompleted`，旧连接超时仅记 `timeout_ignored`；管理器单线程串行连接，无并发连接/旧重试任务干扰。
- **待机与语音会话分离**：连接 READY 后仅保持 WebSocket 待机；不调用 `enterASR()`、不创建/启动 `AudioCapture`、不触碰 `SessionController` 任何方法；断线重连后不恢复旧语音会话（无会话状态可恢复）；原厂唤醒链路未修改。`TvAutoConnector.pauseAndDisconnect()`/`shutdown()` 仅影响通信链路，不影响原厂唤醒与录音链路。

---

## 4. 握手超时与 `device_id` 修正情况

### 4.1 5 秒应用层握手超时（R1 Client 侧）

- `TvLinkWs.HANDSHAKE_TIMEOUT_MS = 5000`；在 `onOpen` 校验 HTTP 101/子协议通过、进入 `CONNECTED` 时启动计时（单线程守护定时器 `tv-ws-handshake-timer`）。
- 5 秒内未收到合法 `hello.ack`（版本/status/device_id 校验通过）进入 `READY`：超时任务校验 `c == current && activeId == id && state == CONNECTED && !c.handshakeCompleted` 后置 `ERROR`、清握手字段、通知监听器、发送 Close 1008 `handshake timeout`；随后 `TvAutoConnector` 感知 ERROR 并按退避策略重新发现/重连。
- 成功后 `cancelHandshakeTimeoutLocked(true)` 取消任务并关闭定时器线程；连接关闭/断开/替换/停止同样取消并回收；旧连接迟到的超时任务不会关闭新连接或污染新连接状态（日志 `handshake event=timeout_ignored`）。
- `TvLinkWs.connect()` 日志与 `statusText()` 增加 `handshakeTimeoutMs=5000`，便于真机证据核对。

### 4.2 `device_id` 规则

- 新增纯逻辑 `TvDeviceIdentity` + `TvConfig.resolveIdentity()` 接入：
  1. 读取 `SharedPreferences("r1_ws_identity")` 的 `r1_device_id`，合法值严格为 `r1-<标准36字符UUID>` 且非 `r1-001`，直接沿用并跨重启稳定；设备现有 `r1-df03afa1-1444-4d2f-8599-e3bff002a7e1` 校验通过；
  2. 缺失/非法/历史 `r1-001`：生成新 UUID，写入持久化成功返回 `PERSISTED_NEW`（覆盖历史错误值）；日志 `device_id_generated value=... persisted=true` 或 `invalid_persisted_regenerated`；
  3. 持久化失败/异常：保留进程内临时 UUID 并记录明确警告 `device_id_temporary ... warning=using_temporary_uuid_until_process_exit`，同一进程重连复用该临时 ID，不会重连一次换一个；
  4. 连临时 UUID 也无法生成：`TvDeviceIdentity.resolve` 返回 `FAILED`，`TvConfig.resolveIdentity()` 抛 `IllegalStateException`，`XzBootstrap` 初始化 catch 记录 `tv link init FAILED`、不创建 `TvLinkWs`/`TvAutoConnector`，不会以固定 ID 继续连接；
  5. 已删除 `FALLBACK_DEVICE_ID` 与所有 `r1-001` 回退路径；`r1-001` 字符串仅保留为 `LEGACY_FIXED_DEVICE_ID` 识别/拒绝常量，不参与生成或连接。
- 宿主自测覆盖：首次持久化、重载稳定、已有设备 ID 不变、持久化失败临时 UUID、读写均异常、store 为空、历史 `r1-001` 重生成、非法持久化值重生成、UUID 抛异常/null/固定值/非法格式失败、大写 UUID 标准化、`isValidDeviceId` 拒绝规则。

### 4.3 连接活性检测（真机测试发现并修复）

- **问题**：初版 `TvLinkWs` 沿用 M3-1-B 的 `setConnectionLostTimeout(0)` 禁用 WebSocket 活性检测。真机 T1 重启（无 TCP FIN）后，R1 长期停留在 `READY` + 半开 TCP 连接，日志无任何断开/重连事件，不满足“TV 重启自动恢复”。
- **修复**：`CONNECTION_LOST_TIMEOUT_SEC = 10`，创建 `Client` 时 `setConnectionLostTimeout(10)`（协议 §11.4：WebSocket 原生 Ping/Pong 可用于连接保活，建议间隔 10～15 秒）。Java-WebSocket 定期发送 Ping，对端超时无 Pong 时以 `code=1006 ... did not respond with a pong in time` 关闭连接；`TvLinkWs` 置 `DISCONNECTED` 并通知 `TvAutoConnector`，随后按退避重新发现/重连。日志增加 `connectionLostTimeoutSec=10`。
- **验证**：T1 重启后 R1 在约 20～60 秒内检测到 `code=1006` 并进入退避重试，T1 服务恢复后自动重连 `READY`（证据 `05_t1_reboot_fixed_r1.txt`）；T1 Wi-Fi 断开/恢复（12 秒）同样触发并恢复（证据 `10_t1_wifi_toggle_r1.txt`）；正常连接持续 35 秒以上保持 `READY`（Ping/Pong 正常，无误判）。

---

## 5. 构建与宿主验证结果

### 5.1 宿主纯逻辑自测

- 命令：`javac` 编译 `TvDeviceIdentity/TvRetryPolicy/TvDiscoveryProtocol` + `TvCoreLogicSelfTest.java`，`java TvCoreLogicSelfTest`
- 结果：**passed=94 failed=0**（证据 `r1docs/evidence/m3-1-c/logs/core_logic_selftest.txt`）

### 5.2 完整构建链（`04-build-scripts/device/build_rel_V205.sh`）

环境：Windows / JDK 17.0.10（`JAVA_HOME=F:/Java`）/ Python 3.13；命令 `bash 04-build-scripts/device/build_rel_V205.sh`（前先 `bash 04-build-scripts/build_check.sh` 全就绪）。

| 项目 | 结果 |
|---|---|
| javac | `rc=0`，0 error；171 classes；脚本关键 class 自检 OK（含新 `TvAutoConnector`/`TvDeviceIdentity`/`TvDiscoveryClient`/`TvDiscoveryProtocol`/`TvRetryPolicy`）；仅有既有 deprecation/unchecked 注记 |
| R8 | `rc=0`；`v22out/classes.dex` 1,056,612 B，`method_ids=4549`，`class_defs=379`；新增编译警告与基线同类（仅既有 org.jetbrains.annotations 缺失与资源重名警告） |
| baksmali / Smali 合并 | smali 文件 379；`v22_merged.dex` 7,104,268 B，`method_ids=45,914 / 65,536`，`class_defs=5,684`；新类 Smali 均已生成；原有 Hook/门禁/符号自检全部 `OK` |
| API 22 兼容检查 | R8 输出：`Ljava/util/function` 0、`Ljava/lang/invoke` 0、`Ljava/time/` 0、`Optional` 0；合并 dex：`Ljava/util/function` 0、`Ljava/time/` 0、`Ljava/util/Optional` 0；`Ljava/lang/invoke` 3 处，与原厂 `Unisound.apk classes.dex` 原始 3 处一致；未引入 Java 8+ 库 API / 未使用 lambda 或 SLF4J fluent API |
| 新类存在性 | R8 与合并 dex 中 `TvAutoConnector`、`TvDeviceIdentity`、`TvDiscoveryClient`、`TvDiscoveryProtocol`、`TvRetryPolicy`、`TvLinkWs$Listener`、`TvLinkWs$Client`、`TvConfig$Endpoint`、`Slf4jProviderBootstrap` 均存在；Smali 产物存在 |
| Janus 构建与验签 | `dex=7,104,268 B`、`so=312,804 B`、`prefix=7,417,072 B`；`MANIFEST` 条目摘要 `ok=131 bad=0`；`CERT.SF sha-256-digest-manifest: OK`；`CERT.RSA(PKCS#7) 验签: OK`；**判定 PASS** |
| 最终 APK（含活性检测修复） | `XiaoZhi_Unisound_V2.0.5.apk`（`04-build-scripts/device/`）；32,353,459 B；SHA-256 `e3a1a73cf8623a539770ffe98654af9bf77d64c8918bb4544d8f79c961d46d9f`；`head8=dex\n035\0`；首次 PK 偏移 7,417,072；dex 含 `connectionLostTimeoutSec` / `setConnectionLostTimeout` |
| 修复前首次构建（留档） | 32,353,355 B；SHA-256 `e3b76773af4de1099085b9ea3fe450dca9f93010da98ff237cfc0af1d325c944`；合并 dex 7,104,164 B（`build_rel_V205_console.txt`） |
| 原厂完整性 | 原厂 134 个 ZIP 条目顺序/名称/CRC/压缩大小/原始大小/内容逐字节一致（`metadata_diff=0`、`content_mismatch=0`）；`AndroidManifest.xml`、`resources.arsc`、`META-INF/MANIFEST.MF`、`CERT.SF`、`CERT.RSA` 逐字节一致；`Unisound.apk` SHA-256 仍为 `a0548242414666d27df9b099e85ab69697cc5c1599f019ce34dd2460f8841bd7` |
| 源码树版本 | 构建后 `XzBootstrap.VERSION` 已还原为 `1.3.329`，`_VERSION_dev.bak` 已清除 |

证据：`r1docs/evidence/m3-1-c/logs/build_rel_V205_console.txt`（首次构建）、`build_rel_V205_console_fix1.txt`（活性检测修复重建）、`dex_check.txt`、`apk_integrity_check.txt`。

---

## 6. R1 WebConsole `op=tvws` 安全边界审查记录

- **现状**：`op=tvws`（`v=status|connect|disconnect|shutdown`）仍为开发调试入口；本阶段已改为经 `TvAutoConnector` 转发，自动发现/自动连接完全不依赖该入口；`status` 只读不干扰自动连接；`connect` 仅触发立即重试/恢复；`disconnect` 显式暂停自动重连并断开（保持调试语义，不会与自动重连互相打架）。
- **权限保护情况**：`WebConsole` 自身无鉴权（`/api/act` 局域网 GET/POST 可读可写，代码注释明确“只服务局域网，无鉴权”）。主端口 8088 自 v1.3.173 起仅绑定 `127.0.0.1`（本次设备检查确认设备上 8088 仅回环监听）；镜像端口（默认 8080，可由 `files/mirror_port` 配置，绑定 0.0.0.0）与 player 端 8080 反代/控制台共享同一套 handler 或转发 `/api`，若启用则局域网访问可到达 `/api/act`。**因此不得将未经认证的局域网访问视为可信授权。**
- **处置**：本次未重构 WebConsole（按任务边界）；`op=tvws` 仅限可信测试网络使用，**正式发布版本必须关闭或移除该入口**，除非未来有经过审批的独立安全设计。该风险继续列入 `R1_PROJECT_STATUS.md` §6。

---

## 7. 双端真机验证（2026-12-22）

- **环境**：T1 `q201` `192.168.1.101:5555`（Android 7.1.2 / API 25，TV 阶段一 debug APK）；R1 `rk322x_echo` `192.168.1.106:5555`（Android 5.1.1 / API 22，本报告最终 APK 32,353,459 B / SHA-256 `e3a1a73c...`）；PC `192.168.1.105`。
- **准备**：移除 R1 设备 `files/tv_ws_debug.conf`（备份为 `files/tv_ws_debug.conf.m3_1_c.bak`），全程自动发现/连接不依赖调试配置或 `op=tvws`。
- **结果总表**：

| # | 场景 | 结果 | 关键日志/证据（`r1docs/evidence/m3-1-c/logs/`） |
|---|---|---|---|
| 1 | 首次自动发现与自动连接（T1 先启、R1 后启） | **PASS** | R1 启动首轮 339ms 发现 `tv_ip=192.168.1.101 ws_port=52181` → `discovery_endpoint_applied source=discovery` → 连接 `id=1` → `hello/hello.ack` → READY；T1 记录 `ack_sent` 与 `handshake completed`；无人工输入；`01_first_auto_connect_r1.txt` / `_t1.txt` |
| 2 | 启动顺序：TV 先启 / R1 先启 / 双端同时启动 | **PASS** | `01`、`02`、`04_simultaneous_start_*.txt` |
| 3 | R1 先启、TV 长时间不可用（约 1.5 分钟）后启动 TV | **PASS** | R1 退避 7 轮（1/2/4/8/16/30s 封顶），TV 服务启动后 round 7 发现成功（122ms）→ READY；`02_tv_offline_then_online_r1.txt` / `_t1.txt` |
| 4 | R1 进程重启（TV 在线） | **PASS** | 约 8 秒内自动发现连接 READY（attempt=1）；`03_r1_process_restart_r1.txt` |
| 5 | R1 整机重启 / 断电重启（用户操作） | **PASS** | 开机自动启动应用、持续退避；T1 服务启动后自动连接 READY（同一 `device_id`）；`09_after_powercycle_recovery_*.txt` |
| 6 | T1 重启（无 FIN） | **PASS（修复后）** | 修复前不重连（见 §4.3）；修复后 R1 约 20～60s 检测 `code=1006 did not respond with a pong` → 退避 → T1 服务手动启动后自动重连 READY（id=2）；`05_t1_reboot_prefix_halfopen_bug.txt`（缺陷留档）、`05_t1_reboot_fixed_r1.txt` / `_t1.txt` |
| 7 | 双端同时重启 | **PASS（附异常观察）** | 双端重启后 R1 自动启动并退避；T1 服务手动启动后 13:51:59 自动连接 READY（T1 `connectionId=1`，`device_id=r1-df03...`）；**随后约 1 分钟内 R1 系统卡死**（ping 正常，adb 5555 不回包，WS 不重连），用户断电重启后恢复；R1 持久化日志显示重启后应用被拉起 3 次；原因未确认，列入观察；`08_simultaneous_reboot_t1.txt` |
| 8 | T1 仅 WebSocket 端口不可达（T1 `iptables DROP tcp 52181` 33 秒，UDP 52180 保持） | **PASS** | R1 检测断线；发现仍成功（UDP）；WS 连接失败 `SocketTimeoutException ... after 5000ms`；退避 2/4/8s；解除后 round 5 连接 READY（T1 `connectionId=5`）；`12_ws_port_blocked_recovery_*.txt` |
| 9 | T1 Wi-Fi 断开 12 秒并恢复 | **PASS** | T1 记录 `closed code=1006 Software caused connection abort`；R1 pong 超时 → round 13 失败（T1 未恢复）→ round 14 发现成功 → 连接 READY（id=2，T1 `connectionId=2`）；`10_t1_wifi_toggle_r1.txt` / `_t1.txt` / `_cycle.log` |
| 10 | T1 IP 变化往返（wlan0 临时增加 `192.168.1.10`，再移除） | **PASS** | T1 ack `tv_ip=192.168.1.10`；R1 发现并连接 `ws://192.168.1.10:52181` READY（`netstat` 指向 `.10`）；移除 `.10` 并重启 T1 服务后自动恢复 `.101`；`07_ip_change_to_10_*.txt`、`07_ip_change_back_to_101_*.txt` |
| 11 | 退避序列与 READY 重置 | **PASS** | 实测 `1000/2000/4000/8000/16000/30000 ms`，30s 封顶；READY 后重试计数重置；单工作线程无重复任务；`02`/`05`/`12` |
| 12 | 5 秒握手超时 + 非法发现响应（T1 临时桩，TV 应用停止） | **PASS** | 桩先发 `discover_version=2` 非法 ack → R1 `rejected reason=unsupported_discover_version=2`；合法 ack 后连接 id=6 → hello 无 ack → `handshake event=timeout id=6 timeoutMs=5000 action=close code=1008` → Close 1008 清理并重试；桩记录 `+5181ms CLOSE code=1008 reason=handshake timeout`；恢复真实 T1 后自动连接 READY（id=8）；`13_handshake_timeout_r1.txt`、`13_stub_t1.log`、`13_after_stub_real_t1_*.txt` |
| 13 | 端口占用日志（T1 WS 52181 被占用） | **PASS** | T1 `bind_failed port=52181 errorCode=R1_WS_BIND_PORT_IN_USE ... BindException`；UDP 52180 与 HTTP 18080 仍启动（HTTP 401）；释放后重启恢复，R1 自动重连 READY；`16_ws_port_occupied_t1.txt`、`16_after_ws_port_occupied_recovery_*.txt` |
| 14 | 连接与语音会话分离 | **PASS** | 自动连接 READY 后 R1 无 `AudioCapture`/`enterASR`/`session.*` 日志（计数 0）；`op=wakeup` 模拟原厂唤醒触发 `wakeup ... state=IDLE` → `wake ack cue played` → `AudioCapture started` → `handshake done -> LISTENING`；既有 OpusCodec NPE（`pending-flush`）按基线出现（独立遗留）；tvws 保持 READY 不受影响；重启 R1 自动重连后无自动录音；`14_wakeup_flow_r1.txt`、`14_reconnect_idle_r1.txt` |
| 15 | device_id 稳定性与持久化异常 | **PASS** | T1 重启/断电保持 `tv-2b6936e9-...`；R1 保持 `r1-df03afa1-...`；R1 持久化失败：`device_id_temporary ... warning=using_temporary_uuid_until_process_exit reason=persist_failed`（临时 `r1-ff50d89a-...`，T1 hello.ack 同步，`connectionId=3`），恢复后回到原 ID；T1 持久化失败：`module=identity stage=resolve event=temporary_device_id warning=device_id_persistence_unavailable`（`tv-a6f68f12-...`，R1 发现/hello.ack 同步），恢复后 `mode=persistent` 原 ID；`11_*`、`15_*` |

---

## 8. 未执行/受限项、遗留问题与风险

1. **R1 Wi-Fi 关闭/恢复真机（任务书 5.3-1）未执行**：R1 无 root，关闭 Wi-Fi 后 adb/控制通道全部中断且无远程恢复手段（adb shell 子进程随会话被杀，无法保留定时恢复脚本）。已用 T1 Wi-Fi 断开 12 秒恢复、T1 服务停止/重启、T1 重启、R1 整机重启、T1 仅 WS 不可达等覆盖网络中断与恢复；R1 `NetworkCallback` 分支由代码实现保证，未做真机 Wi-Fi 开关验证。
2. **路由器重启/网络短暂中断（5.3-7）未执行**：无路由器控制能力；等效的 T1 Wi-Fi 短暂中断 12 秒场景通过。
3. **双端同时重启后 R1 系统卡死一次（待观察）**：连接在 13:51:59 已自动恢复（PASS）；约 1 分钟后 R1 adb/WS 无响应而 ping 正常，用户断电恢复；R1 `r1client.log` 显示重启后应用被拉起 3 次；未见本功能代码导致系统级卡死的证据，但原因未确认，列为遗留观察项。
4. **T1 开机自启仍 FAIL（ROM 限制，阶段一遗留；后续已解决，见 §10）**：T1 重启后 `BOOT_COMPLETED` 未派发给本应用，需手动启动 TV 服务；R1 侧自动恢复在 TV 服务可用后生效。
5. **旧连接超时并发替换场景**：自动流程在超时前不会替换连接，未真机构造；超时任务绑定 `Client` 实例 + id 且关闭时取消，TV 端阶段一已验证 `stale_close_ignored`。
6. **既有 OpusCodec 问题**：未修复、未绕过；不影响自动连接控制链路，完整原厂唤醒会话仍受其阻断（`wake ack cue`/`AudioCapture`/会话握手已触发，随后 `pending-flush` NPE）；进入依赖完整音频会话前必须单独处理。
7. **安全边界**：自动发现不等于认证；WebConsole 无鉴权（主端口 8088 仅回环，镜像端口/反代可能对局域网开放），`op=tvws` 发布前必须关闭/移除（见 §6）。
8. **协议未量化项**：发现消息 `timestamp` 旧消息阈值未定义，仅校验必填正整数。
9. **M3-1-B 不回退**：M3-1-B 验收结论与冻结参数未改变；M5 保持冻结。

---

## 9. 结论

- **R1 端阶段二实施完成并完成 T1↔R1 双端真机联调**：UDP 52180 自动发现、`applyDiscoveredEndpoint(...)` 接入、复用 `TvLinkWs` 自动连接、退避重连（1/2/4/8/16/30s）、网络变化/IP 变化重新发现、5 秒握手超时、`device_id` 异常规则、连接活性检测（10 秒 WS 原生 Ping/Pong）均已落地并真机验证；宿主自测 94/94 通过；完整构建链与 APK 完整性验证 PASS（Janus `verify_v1` PASS，原厂内容逐字节未变）。
- **双端真机核心场景 PASS**：首次自动发现连接、启动顺序、T1/R1 重启恢复、T1 Wi-Fi 中断恢复、T1 IP 变化往返、退避、5 秒握手超时、端口占用、device_id、连接与语音会话分离均通过真机验证；**M3-1-C 具备验收条件，最终验收结论待项目负责人确认**（遗留项见 §8：R1 Wi-Fi 开关/路由器重启未执行、T1 开机自启 ROM 限制、同时重启后 R1 一次系统卡死待观察、OpusCodec 既有问题）。

---

## 10. 后续补充：T1 系统应用自启双端真机联调（2026-12-22）

- TV 侧部署系统应用副本后完成补充联调（R1 无代码/构建/协议变更）：S1 T1 单独重启×2、S2 T1 现场断电冷启、S4 T1 先自启/R1 后启动、S6 HTTP 401/200 + 停止不自动拉起 + 再重启、S7 APK 覆盖安装兼容、S3 双端同时重启×3 轮 + 连接后 10 分钟观察均 PASS；T1 开机自启 ROM 限制（此前需手动启动 TV 服务）已由系统应用副本解决并验证。
- **S5 异常复现**：S5（R1 先启动处于退避、T1 后开机自启）中 T1 自启并完成握手（T1 `connectionId=1`），随后约 20 秒 R1 adb 变 offline、ping 正常、WS 无响应，与早先同时重启后 R1 系统卡死的观察一致；R1 断电重启后 21:30:00 自动重连成功（T1 `connectionId=2`）；随后 S3 三轮同时重启与 10 分钟观察未复现。故障时 R1 失联无法取日志，原因仍未确认，保持观察项。
- **S2 断电冷启 PASS**：约 22:00:02 T1 现场断电约 5~10s 后重新上电（R1 保持在线），R1 22:00:12.488 检测 `code=1006` 并退避 1/2/4/8/16/30s；约 22:00:50 T1 冷启动（新进程 pid=5190），`AssistantBootReceiver` 收到 `BOOT_COMPLETED` 并自启；22:01:17 网络就绪 `LISTENING`，22:01:23 完成发现/握手，R1 重连 `READY id=2`；`device_id` 保持 `tv-2b6936e9-...`；无录音/会话。
- 证据：TV 仓库 `docs/evidence/m3-1-c/autostart_dual_20261222/verification_summary.txt`、`docs/M3_1_C_TV_Implementation_Report.md` §11；最终验收结论仍待项目负责人确认，M3-1 整体未完成。
