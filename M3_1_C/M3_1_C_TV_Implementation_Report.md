# M3-1-C（TV 端，阶段一）实施报告

- **任务**：M3-1-C UDP 自动发现、自动连接与断线恢复（阶段一：TV 端）
- **日期**：2026-12-22
- **依据**：`AGENTS.md`、`docs/PROJECT_STATUS.md`、`docs/M3_Master_Taskbook.md`、`docs/R1-TV_Communication_Design_V1.md` §16（V1.2 参数冻结）、`docs/M3_1_B_TV_Implementation_Report.md`
- **结论**：TV 端阶段一代码实施完成，JVM 单元/集成测试、`:tv:assembleDebug`、`:tv:lintDebug` 通过；T1 真机验证已执行：UDP/HTTP/WS/端口冲突/网络断恢复及身份持久化通过，但**开机自启失败（T1 ROM 仅向系统/预装应用派发 `BOOT_COMPLETED`）**，IP 变化到不同地址的响应在阶段一未验证；阶段一真机验证未完全通过；**R1 端阶段二与 T1↔R1 双端真机联调已于 2026-12-22 完成（核心场景 PASS，含 T1 IP 变化往返验证；详见 §9 与 R1 仓库 `r1docs/R1_M3_1_C_Implementation_Report.md`）**；M3-1-C 最终验收结论待项目负责人确认，M3-1 整体未完成。【后续补充（2026-12-22）：T1 开机自启已通过系统应用副本方案解决，见 §10。】

---

## 1. 修改文件清单

### 1.1 新增正式代码

| 文件 | 职责 |
|---|---|
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/identity/TvDeviceIdentity.kt` | TV 设备身份解析：`SharedPreferences` 持久化 UUID、读取/写入异常处理、禁止固定 `tv-001`、临时 UUID + 警告、生成失败返回 `Failed` |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/discovery/R1DiscoveryModels.kt` | UDP 发现状态、配置（UDP 52180 / WS 52181 / `/api/v1/r1/audio` / `r1-tv-audio` / V1）、启动结果与内部错误码 |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/discovery/R1DiscoveryProcessor.kt` | 纯协议解析：校验 `r1.tv.discover` 请求并构造 `tv.r1.discover.ack` 响应 |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/discovery/R1UdpDiscoveryServer.kt` | UDP 52180 监听/响应服务、独立线程与 Socket 生命周期、网络状态更新、幂等启停 |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/discovery/R1UdpDiscoveryController.kt` | UDP 发现独立异步生命周期控制器（与 HTTP/WebSocket 控制器同级） |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/discovery/R1UdpDiscoveryLifecycle.kt` | UDP 发现生命周期接口、网络变化监听接口、身份初始化失败时的不可用实现 |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/discovery/AndroidR1NetworkChangeMonitor.kt` | `ConnectivityManager.registerDefaultNetworkCallback`（API 24+）网络变化监听 |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/ws/R1WebSocketServerUnavailable.kt` | 设备身份初始化失败时 WebSocket Server 不可用实现，不生成/使用固定 ID |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/input/service/AssistantBootReceiver.kt` | `BOOT_COMPLETED` 接收器：API 24/25 `startService`，API 26+ `startForegroundService`，失败记录明确日志 |

### 1.2 修改的现有代码

| 文件 | 改动 |
|---|---|
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/ws/R1WebSocketServer.kt` | 增加 5 秒应用层握手超时；超时任务绑定 `serverRef` + `WebSocket` 实例 + `connectionId`，旧连接/旧超时不影响新连接；握手成功/断开/替换/停止时取消超时任务并释放调度器 |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/ws/R1WebSocketStartResult.kt` | 新增内部错误码 `R1_WS_DEVICE_ID_UNAVAILABLE` |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/app/AppContainer.kt` | 装配 TV 身份解析、WebSocket Server（真实或不可用实现）、UDP 发现 Server 与网络监听；`close()` 同时停止 UDP 发现；移除固定 `tv-001` 回退 |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/app/AssistantApplication.kt` | 新增进程级 `r1UdpDiscoveryController` |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/input/service/AssistantForegroundService.kt` | 服务启动时启动 UDP 发现；停止/销毁时停止 UDP 发现；保持 HTTP/WebSocket/UDP 独立生命周期与独立失败隔离 |
| `tv/src/main/AndroidManifest.xml` | 新增 `ACCESS_NETWORK_STATE`、`RECEIVE_BOOT_COMPLETED` 权限；注册 `AssistantBootReceiver`（仅 `BOOT_COMPLETED`） |

### 1.3 新增/修改测试

| 文件 | 内容 |
|---|---|
| `tv/src/test/java/com/msd/voicecontroltvbymsd/r1/identity/TvDeviceIdentityResolverTest.kt` | 9 用例：首次持久化与复用、已有持久化身份稳定、读取异常、写入失败/异常临时 UUID、UUID 生成失败无固定回退、生成值落入旧回退 ID 被拒绝、拒绝 `tv-001` 并再生成、非法持久化值再生成 |
| `tv/src/test/java/com/msd/voicecontroltvbymsd/r1/discovery/R1DiscoveryProcessorTest.kt` | 9 用例：合法请求响应字段、配置参数、未知字段、非法 JSON/类型/版本/必填字段、缺失 `device_name` 可接受、缺失网络地址、重复请求 |
| `tv/src/test/java/com/msd/voicecontroltvbymsd/r1/discovery/R1UdpDiscoveryServerTest.kt` | 11 用例：默认参数、真实 UDP 绑定与应答、非法请求不崩溃、重复请求幂等、重复启停与端口释放、端口占用错误与恢复、非法绑定地址、网络断开/恢复、IP 变化、无网络启动后恢复、身份不可用实现 |
| `tv/src/test/java/com/msd/voicecontroltvbymsd/r1/discovery/R1UdpDiscoveryControllerTest.kt` | 8 用例：启动/失败/等待网络按活跃处理/重复启动合并/重复停止/启动中停止/ERROR 后重启 |
| `tv/src/test/java/com/msd/voicecontroltvbymsd/input/service/AssistantBootReceiverTest.kt` | 2 用例：仅 `BOOT_COMPLETED` 触发启动 |
| `tv/src/test/java/com/msd/voicecontroltvbymsd/r1/ws/R1WebSocketServerTest.kt` | 新增 3 用例：握手超时关闭并清理、握手成功后取消失效、旧连接超时不关闭/不污染新连接 |

### 1.4 明确未修改

- 未修改 M4 Parser、M5 任何模块、`TvHttpServer`、HTTP 18080 配置、`AssistantServiceController`、`InputEventProcessor`、`CommandDispatcher`。
- 未修改已冻结协议参数（UDP 52180、TCP 52181、`/api/v1/r1/audio`、`r1-tv-audio`、V1、Java-WebSocket 1.6.0）。
- 未修改 R1 项目源码；未实施阶段二。
- 未实现 PCM/VAD/ASR/TTS/audio.play/wakeup/session.*；未启动录音或语音会话。
- 未修改 `docs/R1-TV_Communication_Design_V1.md`（未发现协议冲突，协议参数未变）。

---

## 2. UDP Discovery 实现说明

### 2.1 协议行为（严格按 `R1-TV_Communication_Design_V1.md` §16.3）

- 监听：UDP `0.0.0.0:52180`（默认配置 `R1DiscoveryConfig.DEFAULT_PORT = 52180`）。
- 请求校验 `r1.tv.discover`：
  - `type` 必须为字符串 `r1.tv.discover`；
  - `discover_version` 必须为数值整数且等于 `1`；其他值直接丢弃、不响应；
  - `device_id` 必填非空字符串；
  - `device_name` 可选，出现且非 null 时必须为字符串；
  - `timestamp` 必填数值整数且 `> 0`；
  - 未知字段忽略；非法 JSON/字段/二进制数据安全丢弃，不崩溃。
- 响应 `tv.r1.discover.ack` 精确字段：
  `type`、`discover_version=1`、`device_id`（TV 持久化身份）、`device_name="Android TV Voice Assistant"`、`tv_ip`（当前有效 IPv4）、`ws_port=52181`、`ws_path="/api/v1/r1/audio"`、`ws_protocol="r1-tv-audio"`、`ws_protocol_version=1`、`timestamp`（当前毫秒时间）。
- 单播回请求源地址/端口；重复请求重复应答（协议 §16.3.3），不重复创建服务或资源。
- `tv_ip` 每次请求通过 `LanAddressProvider` 从当前网络接口重新选择可用 IPv4，不使用固定 IP；无可用地址时不响应。

### 2.2 说明与边界

- 协议中「丢弃明显异常的旧消息」未量化时间阈值；为避免 TV/R1 板端时钟偏差导致合法发现被误丢弃，当前仅校验 `timestamp` 为必填正整数，不自行引入未经确认的时间窗。
- 响应中的 `device_id` 来自 `AppContainer` 启动时解析的同一 TV 身份，UDP 与 WebSocket 共享；正常持久化成功时跨重启稳定。

---

## 3. 服务启动与生命周期说明

- **统一宿主、独立生命周期**：HTTP（`AssistantServiceController` + `TvHttpServer` 18080）、WebSocket（`R1WebSocketServerController` 52181）、UDP 发现（`R1UdpDiscoveryController` 52180）由同一个 `AssistantForegroundService` 启动/停止，但控制器、状态流、互斥锁独立。
- **服务启停**：
  - `onStartCommand` 非 `ACTION_STOP`：调用 HTTP `requestStart()`、WebSocket `requestStart()`、UDP `requestStart()`；
  - `ACTION_STOP` 与 `onDestroy`：分别请求停止三个控制器；
  - 重复启动/停止幂等，已运行时不会创建第二个 Socket/Server/线程；
  - UDP 或 WebSocket 启动失败只记录日志并保持各自 `ERROR` 状态，不停止 HTTP 服务；HTTP 失败按既有逻辑处理。
- **开机自启**：
  - Manifest 注册 `AssistantBootReceiver`，仅响应 `android.intent.action.BOOT_COMPLETED`；请求 `RECEIVE_BOOT_COMPLETED` 权限。
  - API 24/25 使用 `Context.startService`；API 26+ 使用 `Context.startForegroundService`，前台服务类型仍为既有 `connectedDevice`。
  - 已核对本地 Android 官方文档：`BOOT_COMPLETED` 启动前台服务属于 Android 12+ 后台启动限制豁免场景；Android 7.1.2 无该前台服务启动限制。
  - 启动异常捕获并记录 `module=service stage=boot event=start_failed` 明确日志；服务已运行时重复请求由控制器幂等忽略。
  - 用户通过现有界面/通知停止服务时，不产生额外重启路径；只在下次系统 `BOOT_COMPLETED` 时按开机自启策略启动。
- **不触发语音会话**：通信服务自动启动与自动发现只建立通信能力，不启动录音、不触发唤醒、不建立语音会话。

---

## 4. 网络变化处理说明

- 新增 `ACCESS_NETWORK_STATE` 权限与 `AndroidR1NetworkChangeMonitor`，使用 API 24+ 可用的 `ConnectivityManager.registerDefaultNetworkCallback`，监听 `onAvailable` / `onLost` / `onLinkPropertiesChanged`（兼容 minSdk 24 / T1 API 25）。
- 监听到变化时置位刷新标记，由 UDP 发现专用接收线程在轮询超时（200 ms）处理，避免在系统回调线程执行网络接口遍历；每次变化重新读取当前网络接口及 IPv4。
- 状态机：
  - 有可用 IPv4：`LISTENING`，`localIp` 为最新地址；
  - 无可用 IPv4：`WAITING_FOR_NETWORK`，`localIp=null`，对发现请求不响应旧地址；
  - 网络恢复/IP 变化后回到 `LISTENING`，响应使用新 IP。
- 每个发现请求都会重新查询当前 IP，即便遗漏网络回调也能避免返回旧地址；网络变化不重建 UDP Socket 或 WebSocket Server，不产生重复资源。
- 网络监听启动/停止与发现服务同生命周期，停止时注销回调；异常捕获不影响接收线程。
- 未实现语音会话（属 M3-3），因此不存在网络变化后恢复旧语音会话的路径。

---

## 5. 握手超时与 device_id 修正

### 5.1 5 秒握手超时（TV Server 侧）

- `R1WebSocketServer` 默认 `DEFAULT_HANDSHAKE_TIMEOUT_MS = 5000`；从 WebSocket `onOpen` 建立 `CONNECTED` 状态时开始计时。
- 仅当仍为当前 `serverRef`、当前 `activeConnection === conn`、`activeConnectionId` 一致且 `!activeHandshakeCompleted` 时，超时才清理状态、记录 `handshake event=timeout` 并发送 Close 1008（`handshake timeout`）；状态回到 `LISTENING`（Server 仍运行）。
- 超时任务绑定连接实例：新连接替换旧连接时取消旧任务；旧连接迟到的超时只记录 `timeout_ignored`，不关闭新连接、不污染新连接状态。
- 握手成功、连接关闭、新连接替换、服务停止时取消超时任务；`ScheduledThreadPoolExecutor(1)` 守护线程在停止/启动失败时 `shutdownNow()`，无残留线程。
- 原有单活动连接模型、路径/子协议校验、hello/hello.ack、连接身份隔离均未改变。

### 5.2 TV device_id 规则

- `TvDeviceIdentityResolver`：
  1. 读取 `SharedPreferences("r1_ws_identity")` 的 `tv_device_id`；有效值为 `tv-<UUID>`（36 位标准 UUID 文本）；
  2. 有效持久化值直接沿用，跨重启稳定；
  3. 拒绝历史固定回退值 `tv-001`（以及空值/非 `tv-UUID` 值）；
  4. 生成 `UUID.randomUUID()` 并通过 `SharedPreferences.Editor.commit()` 真实持久化；写入异常或返回 `false` 时保留临时 UUID 并返回 `Temporary` + 明确警告；
  5. UUID 生成返回空/抛异常（或生成结果非法）时返回 `Failed`，**不使用任何固定 ID**；
  6. 持久化读取异常时记录警告并继续尝试生成/持久化（成功为 `Persistent` 带警告，失败为 `Temporary`）。
- `AppContainer` 启动时解析一次该身份，WebSocket Server 与 UDP Discovery 共用同一 `device_id`；若 `Failed`，装配 `R1WebSocketServerUnavailable` 与 `R1UdpDiscoveryUnavailable`，两者的启动请求返回明确失败并记录 `DEVICE_ID_UNAVAILABLE` 日志，HTTP 18080 仍不受影响。

---

## 6. 测试与验证结果

### 6.1 JVM 单元/集成测试

命令：

```powershell
.\gradlew.bat :tv:testDebugUnitTest --no-daemon --console=plain
```

结果：**BUILD SUCCESSFUL**；`tv/build/test-results/testDebugUnitTest` 聚合 **142 套件 / 1959 用例，0 失败 0 错误 0 跳过**（M3-1-B 基线 137 套件 / 1917 用例；新增 5 个测试类，并在既有 WebSocket Server 测试中新增 3 个超时用例）。

### 6.2 构建与 Lint

| 验证 | 命令 | 结果 |
|---|---|---|
| Debug 构建 | `.\gradlew.bat :tv:assembleDebug --no-daemon --console=plain` | **BUILD SUCCESSFUL**；`tv/build/outputs/apk/debug/tv-debug.apk`，12,460,704 bytes |
| Lint | `.\gradlew.bat :tv:lintDebug --no-daemon --console=plain` | **BUILD SUCCESSFUL**；0 errors，2 warnings（均为既有 `OldTargetApi`、`DrawAllocation`，无新增告警） |
| 合并 Manifest 检查 | 读取 `tv/build/intermediates/merged_manifests/debug/processDebugManifest/AndroidManifest.xml` | 包含 `ACCESS_NETWORK_STATE`、`RECEIVE_BOOT_COMPLETED`、`AssistantBootReceiver` + `BOOT_COMPLETED`、`AssistantForegroundService` |

### 6.3 任务 §3.7 测试项对照

| # | 测试项 | 结果 | 证据/说明 |
|---|---|---|---|
| 1 | UDP 52180 正常绑定 | **JVM PASS；T1 PASS** | T1 `netstat` 显示 `udp :::52180`；启动日志 `started port=52180 localIp=192.168.1.101` |
| 2 | 合法发现请求得到合法响应 | **JVM PASS；T1 PASS** | T1 收到 `tv.r1.discover.ack`，全部字段正确（含 `device_id`/`tv_ip`/`ws_port`/路径/协议/版本） |
| 3 | 非法请求不导致服务崩溃 | **JVM PASS；T1 PASS** | T1 非法 JSON、`discover_version=2`、缺 `device_id` 均无响应；随后合法请求正常 ack |
| 4 | 响应中 TV IP 正确 | **JVM PASS；T1 PASS** | T1 响应 `tv_ip=192.168.1.101` |
| 5 | WebSocket 端口/路径/协议版本与正式配置一致 | **JVM PASS；T1 PASS** | ack 参数正确；T1 WS 握手 101 且子协议 `r1-tv-audio` |
| 6 | UDP 服务重复启动和停止 | **JVM PASS；T1 PASS（停/启与端口释放）** | T1 UI 停止服务后 18080/52181/52180 全部释放，重启恢复；重复 start 幂等由 JVM 覆盖 |
| 7 | UDP 端口被占用错误处理 | **JVM PASS；T1 PASS** | T1 临时 helper 占用 52180 后启动服务：日志 `bind_failed ... R1_DISCOVERY_BIND_PORT_IN_USE`；释放并重启后恢复 |
| 8 | HTTP 18080 不受 UDP 服务异常影响 | **JVM 隔离 PASS；T1 PASS** | 端口冲突期间 HTTP 18080 返回 401 仍存活、WS 52181 正常监听；HTTP 带 token 为 200 |
| 9 | 网络断开与恢复 | **JVM PASS；T1 PASS** | T1 Wi-Fi 关闭期间 UDP 无响应；日志 `WAITING_FOR_NETWORK` → `LISTENING`，恢复后 ack 正常 |
| 10 | TV IP 变化后发现响应更新 | **JVM PASS；T1 部分（不同 IP 响应未验证）** | DHCP 重连仍为 .101；手工改 .150 被 Wi-Fi framework 还原，期间应用记录 `ignored reason=network_unavailable`，未返回旧 IP；未取得不同 IP 的合法 ack |
| 11 | 握手超时与旧连接隔离 | **JVM PASS；T1 超时 PASS；旧连接隔离 JVM PASS** | T1 WS 101 后不发 hello，约 5 秒收到 close 1008 `handshake timeout`；日志 `handshakeTimeoutMs=5000` |
| 12 | device_id 重启持久化及异常回退策略 | **JVM PASS；T1 持久化 PASS（异常路径 JVM）** | 3 次重启前后 prefs 均为 `tv-2b6936e9-3ac1-40cf-a589-f8cafef6e03e`，非 `tv-001`；异常回退路径由 JVM 覆盖 |
| 13 | TV 重启后通信服务自动启动 | **T1 FAIL（ROM 限制）；JVM 策略/Manifest PASS** | 3 次重启后无进程/端口/`AssistantBootReceiver` 日志；T1 boot 记录仅派发 21 个系统/预装 receiver（query 27 个含本应用），用户应用均被排除；手工启动正常；见 `t1_boot_broadcast_evidence.txt` |

### 6.4 T1 真机测试证据（2026-12-22）

- 环境：T1 `q201`，Android 7.1.2 / API 25，`192.168.1.101:5555`；PC `192.168.1.105`；APK `tv-debug.apk`（12,460,704 bytes，SHA-256 `C4260DC0...91B2EA9`），`adb install -r` → `Success`。
- 通过项：UDP 52180 实际监听与合法/非法请求处理；HTTP 18080 未鉴权 401 / 带 token 200；WS 52181 路径/子协议与 5 秒握手超时（约 4944 ms 后 close 1008 `handshake timeout`，日志 `handshakeTimeoutMs=5000`）；UDP 端口占用错误与 HTTP/WS 隔离；Wi-Fi 关闭/恢复（`WAITING_FOR_NETWORK` → `LISTENING`，关闭期间无 UDP 响应）；`device_id` 3 次重启后保持 `tv-2b6936e9-3ac1-40cf-a589-f8cafef6e03e`。
- 未完全验证项：TV IP 变化到不同地址的响应。Wi-Fi 重连 DHCP 仍为 `.101`；手工改 `.150` 被 Android Wi-Fi framework 还原，期间应用记录 `WAITING_FOR_NETWORK` / `ignored reason=network_unavailable`，未返回旧 IP，但未取得不同 IP 的合法 ack。
- 失败项：**T1 重启后自动启动**。3 次重启后均无 `com.msd.voicecontroltvbymsd` 进程、无 18080/52181/52180 监听、无 `AssistantBootReceiver`/`stage=boot` 日志。Manifest/权限正确（`RECEIVE_BOOT_COMPLETED` granted，receiver `enabled=true/exported=true`），`cmd package query-receivers --brief -a BOOT_COMPLETED` 共 27 个 receiver 含本应用；但 T1 重启后 `BOOT_COMPLETED` 历史记录仅派发 21 个系统/预装 receiver（17 manifest + 4 动态 filter），所有用户安装/ stopped 应用均未派发，本应用也不在派发列表。手工启动服务正常。判断为 T1 ROM 限制，非本应用 Manifest/权限/类加载缺陷；验收项 13 在 T1 上 FAIL。
- 初始不可达尝试记录：`t1_connection_attempt.txt`；后续连接成功并执行上述验证。
- 证据记录：`docs/evidence/m3-1-c/t1_real_device_verification_20261222.txt`、`t1_boot_broadcast_evidence.txt`、`README.md`、`verification_summary.txt`。

---

## 7. 未完成项、遗留问题与风险

1. **T1 真机开机自启 FAIL（ROM 限制，阻塞验收）**：T1 三次重启均未派发 `BOOT_COMPLETED` 给本应用；实测仅派发系统/预装 receiver，用户安装应用均被过滤。Manifest/权限/类加载正确，手工启动正常。需决定 T1 侧白名单/系统权限/替代启动机制或接受该 ROM 限制；当前不修改代码迎合 ROM。
2. **T1 IP 变化响应未完全验证**：DHCP 重连仍为 `.101`，手工改 `.150` 被 Wi-Fi framework 还原；已验证断网期间不回旧 IP，但未取得不同 IP 的合法 ack。
3. **R1 端阶段二（2026-12-22 已完成）**：UDP 发现客户端、自动连接、退避重连、`applyDiscoveredEndpoint` 接入、R1 侧 5 秒握手超时与 `r1-001` 回退修正、WebConsole `op=tvws` 安全边界审查均已在 R1 项目 `04-build-scripts/` 实施并完成双端真机联调（详见 §9 与 R1 报告）。
4. **M3-1-C 整体状态**：TV 阶段一真机遗留 T1 开机自启 FAIL（ROM 限制）仍未关闭；双端真机核心场景已 PASS，最终验收结论待项目负责人确认（见 §9）。
5. **协议未量化项**：发现请求 `timestamp` 的「明显异常旧消息」无时间阈值，当前仅做必填正整数校验；如需 TTL/时钟窗需跨项目确认。
6. **安全边界**：发现不等于认证；配对/认证机制仍按协议 §16.8 #1 / 任务书 §7.3 待决策，本次未新增认证。
7. **M3-1-B 不回退**：既有 WebSocket 路径/子协议/hello 行为、B9 真机结论未被本次改动修改；M5 冻结保持。

---

## 8. 阶段一验收范围说明

- 本报告声明 **TV 端阶段一实现完成（JVM/构建/lint 通过）且 T1 真机已完成一轮验证**；不声明阶段一真机验证通过，不声明 M3-1-C 验收通过，不声明 R1 端或双端联调完成。
- 阶段一真机结果为：功能项 1～9、11～12 通过（第 11 项旧连接隔离、第 12 项异常路径仅 JVM），第 10 项部分验证，第 13 项开机自启因 T1 ROM 限制失败。
- 在开机自启限制处置及 IP 变化验证完成前，不进入阶段二 R1 实施。
- **2026-12-22 更新（阶段二完成后）**：经项目负责人批准进入阶段二；R1 端实施完成并完成双端真机联调（核心场景 PASS），阶段一遗留的 IP 变化响应在双端联调中通过 T1 `wlan0` 临时新增 `192.168.1.10` 验证（UDP 响应 `tv_ip=192.168.1.10`、R1 自动连接新地址、移除后恢复 `.101`）；T1 开机自启仍受 ROM 限制（未修复）。详见 §9。

---

## 9. 阶段二（R1 端）与双端真机联调结果（2026-12-22，来自 R1 项目报告）

- **R1 端实施**：新增 `TvDeviceIdentity`、`TvRetryPolicy`、`TvDiscoveryProtocol`、`TvDiscoveryClient`、`TvAutoConnector`；修改 `TvConfig`、`TvLinkWs`（5 秒握手超时 + 10 秒 WS 原生 Ping/Pong 活性检测修复）、`XzBootstrap`、`WebConsole`；完整构建链/Janus/原厂完整性 PASS；最终 APK 32,353,459 B / SHA-256 `e3a1a73c...`。
- **双端真机（T1 192.168.1.101 API25 ↔ R1 192.168.1.106 API22）PASS 项**：首次自动发现+连接（无人工输入、无 `tv_ws_debug.conf`）；TV 先/R1 先/同时启动；R1 先启 TV 离线 1.5 分钟后恢复；R1 进程重启/整机断电重启；T1 重启恢复（修复半开连接活性检测后）；T1 Wi-Fi 12 秒中断恢复；T1 IP 变化往返（`.10↔.101`）；退避 1/2/4/8/16/30s 与 READY 重置；5 秒握手超时（桩 +5181ms Close 1008 `handshake timeout`）与非法发现响应（`discover_version=2`）拒绝；T1 WS 52181 端口占用日志（`R1_WS_BIND_PORT_IN_USE`）且 HTTP 18080/UDP 52180 不受影响；自动连接后无 `AudioCapture`/`enterASR`/`session.*`，`op=wakeup` 原厂唤醒链路正常触发（既有 OpusCodec NPE 按基线出现）；两端 `device_id` 重启稳定及持久化失败临时 UUID 警告/恢复。
- **未执行/遗留**：R1 Wi-Fi 关闭/恢复（R1 无 root 无法远程恢复）与路由器重启未执行；双端同时重启后 R1 曾一次系统卡死（用户断电恢复，待观察）；T1 开机自启 ROM 限制；OpusCodec 既有问题；WebConsole `op=tvws` 发布前关闭/移除。
- **结论**：M3-1-C 双端实现完成、核心真机场景 PASS；**最终验收结论待项目负责人确认**。完整证据见 R1 项目 `r1docs/evidence/m3-1-c/` 与 `r1docs/R1_M3_1_C_Implementation_Report.md`。

---

## 10. 后续补充：T1 开机自启问题已解决（2026-12-22）

> 本节为报告完成后的补充说明；§1～§9 保留阶段一当时的失败记录与历史结论。

- **根因定位**：T1 `/system/framework/services.jar` 中 `ActivityManagerService` 在派发 `BOOT_COMPLETED` / `LOCKED_BOOT_COMPLETED` 前使用 `mBootCompletedWhiteListApps` 过滤接收者；该白名单来自 `framework-res.apk` 资源 `config_boot_completed_white_list`（当前为空数组）。过滤规则只保留 `ApplicationInfo.isSystemApp()` 为真的接收者或包名命中白名单的接收者，其余非系统应用接收者被移出派发列表。因此普通 APK 安装下 `AssistantBootReceiver` 收不到开机广播；T1 桌面“开机启动”设置只拉起 `MainActivity`，不会自动启动 `AssistantForegroundService`。
- **解决方式**：保留 `/data/app/com.msd.voicecontroltvbymsd-1` 原更新版本与全部应用数据，在 `/system/app/VoiceControlTV/VoiceControlTV.apk` 部署同一 APK 的系统应用副本；包标志变为 `SYSTEM + UPDATED_SYSTEM_APP`，`ApplicationInfo.isSystemApp()` 为真。部署、权限、SELinux 上下文、只读挂载恢复与回退步骤见 [T1 部署与恢复说明](T1_DEPLOYMENT_AND_RECOVERY.md)。
- **验证结果（2026-12-22，T1 真机，多次重启）**：`AssistantBootReceiver` 收到 `BOOT_COMPLETED` 并请求启动服务；18080/52181/52180 自动监听；R1 自动发现并完成 WebSocket 握手；`device_id` 保持 `tv-2b6936e9-3ac1-40cf-a589-f8cafef6e03e`。证据见 [t1_system_app_autostart_20261222.txt](evidence/m3-1-c/t1_system_app_autostart_20261222.txt)。
- **状态说明**：阶段一真机验收项 13 的后续验证通过；M3-1-C 最终验收结论仍待项目负责人确认，M3-1 整体未完成。

---

## 11. 后续补充：T1 系统应用自启双端真机联调（2026-12-22）

> 本节为针对“此前 T1 开机自启失败、现已采用系统应用副本部署”的补充双端联调记录；未修改任何 TV/R1 代码、协议或 APK，仅执行真机验证。

- **环境**：T1 `q201` Android 7.1.2 / API 25（`192.168.1.101`，系统应用副本部署，`/system` 只读，`flags` 含 `SYSTEM + UPDATED_SYSTEM_APP`）；R1 Android 5.1.1 / API 22（`192.168.1.106`，正式 APK，连接均为 `source=discovery`，未使用 `op=tvws`）。
- **结果**：

| 用例 | 结果 | 关键证据（`docs/evidence/m3-1-c/autostart_dual_20261222/`） |
|---|---|---|
| S1 T1 单独重启 ×2（R1 在线，不手工启动服务） | **PASS** | `01_S1_run1_*`、`02_S1_run2_*`：`AssistantBootReceiver` 收到 `BOOT_COMPLETED` 并自启；三端口自动监听；R1 约 10s 检测 `1006` 后按 1/2/4/8s 退避并自动重连 `READY`（id=6/7）；`device_id` 不变 |
| S4 T1 先自启、R1 后启动 | **PASS** | `03_S4_*`：T1 自启监听后启动 R1，首轮发现 150ms 成功，21:23:15 `READY id=1`，无录音/会话 |
| S5 R1 先启动处于退避、T1 后开机自启 | **功能连接 PASS + 异常复现** | `04_S5_t1_boot.txt`、`04b_S5_anomaly_r1_hang.txt`：T1 自启并收到 R1 发现，21:24:06 完成握手 `connectionId=1`；随后约 20s R1 adb 变 offline、ping 正常、T1 连接保持至 21:29:59 R1 断电重启时以 `1006 Connection reset by peer` 关闭；21:30:00 R1 自动重连 `connectionId=2` |
| S6 HTTP 鉴权与停止语义 | **PASS** | `05_S6_http_stop.txt`（Token 已脱敏）、`05b_S6_*`：无 token 401、带 token 200；UI 停止服务后三端口释放且 12s 内不自动拉起；再次重启后自启，R1 于 30s 退避轮次重连 `READY id=2` |
| S7 APK 覆盖安装兼容 | **PASS** | `06_S7_update.txt`：`adb install -r` 后 `codePath` 变为 `/data/app/...-2`，仍保留 `SYSTEM + UPDATED_SYSTEM_APP`；重启后自启，R1 重连 `READY id=3` |
| S3 双端同时重启 ×3 + 连接后 10 分钟观察 | **PASS** | `07_S3_round1_*`～`09_S3_round3_*`、`10_S3_long_observation.txt`：3 轮均双端自启并自动连接 `READY`（T1 记录 `connectionId=1`）；第 1/2 轮各 80s、第 3 轮 42 次×15s（21:42:00–21:52:42）持续采样：R1 ping/adb 全 ok、WS 持续 `ESTABLISHED`、T1 进程稳定、HTTP 无 token 抽检 401，无卡死/自动录音/会话 |
| S2 T1 断电冷启（现场断电上电） | **PASS** | `11_S2_cold_boot.txt` / `_t1.txt` / `_r1.txt`：约 22:00:02 现场断电，R1 22:00:12.488 检测 `1006` 并退避 1/2/4/8/16/30s；约 22:00:50 T1 冷启动（新进程 pid=5190，原 5198），`AssistantBootReceiver` 收到 `BOOT_COMPLETED` 并自启；22:01:17 网络就绪 `LISTENING`，22:01:23 完成发现/握手，R1 重连 `READY id=2`；`device_id` 保持 `tv-2b6936e9-...`；HTTP 401、无录音/会话 |

- **异常与风险**：S5 期间 R1 系统失联现象复现一次（2026-12-22 早先“双端同时重启后 R1 卡死”同类表现：ping 正常、adb offline、WS 无响应）；本轮 S3 三轮同时重启及 10 分钟观察未复现。原因未确认，保持观察项；不得据此宣称 R1 卡死问题已解决。既有 R1 Wi-Fi 开关/路由器重启、OpusCodec 问题、WebConsole `op=tvws` 安全边界不在本次范围。
- **验证层级/范围**：仅 T1/R1 真机联调与文档同步；未改代码，未运行单元测试/构建/lint（沿用 2026-12-22 既有 JVM/构建/lint 结果，不表述为本次重新验证）。完整汇总见 [证据目录汇总](evidence/m3-1-c/autostart_dual_20261222/verification_summary.txt)。
- **状态**：补充联调核心项 PASS（S1/S2/S4/S6/S7/S3）；遗留 S5 R1 失联复现记录；M3-1-C 最终验收结论仍待项目负责人确认，M3-1 整体未完成。
