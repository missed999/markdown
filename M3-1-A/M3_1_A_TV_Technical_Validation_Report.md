# M3-1-A（TV 端）WebSocket 技术验证实施报告

- **阶段**：M3-1-A（TV 端 WebSocket 技术验证，非正式通信模块开发）
- **日期**：2026-12-21
- **依据**：`M3_Master_Taskbook.md`、`R1-TV_Communication_Design_V1.md`（V1.2 参数冻结）、`M3-0_TV_Baseline_Report.md`、`AGENTS.md`
- **结论**：**A1～A10 全部 PASS**；Java-WebSocket 1.6.0 在 Phicomm T1（Android 7.1.2 / API 25）真机可正常绑定 TCP 52181、完成路径/子协议握手与文本消息收发；建议进入 **M3-1-B**。

---

## 1. 修改文件清单

### 1.1 正式纳入工程的改动

| 文件 | 改动 | 说明 |
|---|---|---|
| `gradle/libs.versions.toml` | 新增 `javaWebsocket=1.6.0`、`slf4j=2.0.13` 及三个 library 别名 | Java-WebSocket、SLF4J API、SLF4J NOP |
| `tv/build.gradle.kts` | 新增 `implementation(libs.java.websocket)`、`implementation(libs.slf4j.api)`、`implementation(libs.slf4j.nop)` | 仅依赖配置，不改既有依赖声明 |
| `tv/src/debug/AndroidManifest.xml` | 新增（debug 源集） | 仅注册临时验证 Activity，不进入 release |
| `tv/src/debug/java/com/msd/voicecontroltvbymsd/m3validation/M3ValidationWebSocketServer.kt` | 新增（debug 源集） | 临时最小 WebSocket Server 验证组件 |
| `tv/src/debug/java/com/msd/voicecontroltvbymsd/m3validation/M3ValidationControlActivity.kt` | 新增（debug 源集） | 临时真机控制入口（START/STOP/OCCUPY/RELEASE/STATUS） |
| `docs/M3_1_A_TV_Technical_Validation_Report.md` | 新增 | 本报告 |
| `docs/PROJECT_STATUS.md` | 更新 | 记录 M3-1-A 实际进度与验证证据（不标记 M3-1 完成） |

### 1.2 仅本地验证证据（`docs/evidence/` 已被 `.gitignore` 忽略）

- `docs/evidence/m3-1-a/README.md` 及同目录日志/输出文件（`tv_logcat_key.txt`、`client_valid_python.txt`、`client_valid_javawebsocket.txt`、`client_rejections.txt`、`port_lifecycle.txt`、`port_occupied.txt`、`http_isolation.txt`、`dependency_runtime.txt`、`dependency_insight_slf4j.txt`、`apk_contents.txt`、`t1_environment.txt`、`unit_tests.txt`）。

### 1.3 明确未修改

未修改 `InputEventProcessor`、`CommandDispatcher`、`InputEventType`/`InputSourceType`、M4 Parser、M5 任何模块、`TvHttpServer`、`AssistantForegroundService`、`AssistantServiceController`、通信协议文档与任务书冻结参数；未实现 UDP 52180、`hello/hello.ack`、`wakeup/session.ready`、PCM、VAD/ASR/TTS、自动重连。

---

## 2. Java-WebSocket 1.6.0 依赖解析结果（A1）

### 2.1 实际解析结果（Gradle `debugRuntimeClasspath`）

```text
+--- org.java-websocket:Java-WebSocket:1.6.0
|    \--- org.slf4j:slf4j-api:2.0.13
+--- org.slf4j:slf4j-api:2.0.13
\--- org.slf4j:slf4j-nop:2.0.13
     \--- org.slf4j:slf4j-api:2.0.13
```

`dependencyInsight --dependency org.slf4j` 结果：

```text
org.slf4j:slf4j-api:2.0.13
+--- debugRuntimeClasspath
+--- org.java-websocket:Java-WebSocket:1.6.0
|    \--- debugRuntimeClasspath
\--- org.slf4j:slf4j-nop:2.0.13
     \--- debugRuntimeClasspath

org.slf4j:slf4j-nop:2.0.13
\--- debugRuntimeClasspath
```

- **版本冲突**：无。SLF4J 仅解析出单一版本 `2.0.13`；项目原有依赖树中无其他 SLF4J 版本或重复 WebSocket 库。
- **重复依赖**：无（`:tv:checkDebugDuplicateClasses` 通过）。
- **传递依赖**：Java-WebSocket 1.6.0 POM 仅声明 `org.slf4j:slf4j-api`（版本由父 POM 管理为 `2.0.13`）；SLF4J API/NOP 均无其他传递依赖。
- **Jar 体积**：`Java-WebSocket-1.6.0.jar` 140,686 bytes；`slf4j-api-2.0.13.jar` 68,605 bytes；`slf4j-nop-2.0.13.jar` 4,940 bytes。

### 2.2 最终 APK 实际情况

- Debug APK：`tv/build/outputs/apk/debug/tv-debug.apk`，大小 **12,306,103 bytes**。
- APK 内确认包含（dex 类描述符检索）：`Lorg/java_websocket/server/WebSocketServer;`、`Lorg/java_websocket/client/WebSocketClient;`、`Lorg/slf4j/LoggerFactory;`、`Lorg/slf4j/nop/NOPServiceProvider;`、`Lorg/slf4j/helpers/NOPLogger;`。
- APK 内包含 `META-INF/services/org.slf4j.spi.SLF4JServiceProvider`，内容为 `org.slf4j.nop.NOPServiceProvider`。
- 临时验证类仅存在于 debug 构建（`tv/src/debug`），不进入 release 源集。

---

## 3. SLF4J 依赖和日志实现方案（A2）

- **选择**：`slf4j-api:2.0.13` + `slf4j-nop:2.0.13`。
- **理由**：
  1. 最简单、零额外框架、零传递依赖，仅增加约 4.9 KB 的 NOP 实现。
  2. 与 Java-WebSocket 1.6.0 声明的 SLF4J API 版本严格一致（2.0.13），不引入版本冲突。
  3. API 25 真机实测加载与运行正常，无 `NoClassDefFoundError`、无 SLF4J provider 警告导致崩溃。
- **取舍**：NOP 会抑制 Java-WebSocket 内部日志；本阶段验证组件的关键日志全部通过 `android.util.Log`（tag `M3_1A_WS`）输出，满足启动、绑定失败、握手拒绝、连接、消息、关闭、端口释放检查的可观测性要求。M3-1-B 如需库内部诊断日志，可在此依赖基础上实现一个小型 Android Log SLF4J Provider，或继续使用 NOP + 自有日志。

---

## 4. Gradle 构建与测试结果（A3）

| 验证 | 命令 | 结果 |
|---|---|---|
| Debug 构建 | `.\gradlew.bat :tv:assembleDebug --no-daemon --console=plain` | **BUILD SUCCESSFUL**（32 actionable tasks；仅有既有 Kotlin 警告，无新增依赖/编译错误） |
| 依赖解析 | `.\gradlew.bat :tv:dependencies --configuration debugRuntimeClasspath --no-daemon --console=plain` | 成功；Java-WebSocket 1.6.0 + SLF4J 2.0.13 |
| 依赖洞察 | `.\gradlew.bat :tv:dependencyInsight --configuration debugRuntimeClasspath --dependency org.slf4j --no-daemon --console=plain` | 成功；单一 slf4j-api 2.0.13 |
| 原有单元测试 | `.\gradlew.bat :tv:testDebugUnitTest --no-daemon --console=plain` | **BUILD SUCCESSFUL**；134 套件 / 1889 用例，0 失败 0 错误 0 跳过 |
| Lint | `.\gradlew.bat :tv:lintDebug --no-daemon --console=plain` | **BUILD SUCCESSFUL**；0 errors，4 warnings（2 条既有：`OldTargetApi`、`DrawAllocation`；2 条来自临时 debug Activity 的 `SetTextI18n`） |

> 注：本次未修改任何原有单元测试；上述 134 套件 / 1889 用例与 M3-0 基线一致，为本次实际运行结果。

---

## 5. 临时测试 Server 实现说明

### 5.1 组件定位与边界

- 位于 debug 源集包 `com.msd.voicecontroltvbymsd.m3validation`，类名与环境变量均以 `M3Validation` / `M3_1A_WS` 标识，独立可识别、可清理。
- 不接入 `AppContainer`、`AssistantForegroundService`、`TvHttpServer` 或正式 M3 通信包；验证结束后通过删除 `tv/src/debug` 下文件与 debug Manifest 即可整体移除。
- 未实现任何正式协议消息；测试文本常量仅用于本阶段：`M3-1-A PING` / `M3-1-A PONG`。

### 5.2 `M3ValidationWebSocketServer`

- 使用 `org.java_websocket.server.WebSocketServer`，监听 `0.0.0.0:52181`。
- 启动前显式 `setReuseAddr(true)`（见 §9 风险项；默认 `false` 在 TIME_WAIT 下会导致立即重绑失败）。
- `onStart()` 记录 `server_on_start`；`onError()` 记录 `server_on_error`，首次启动失败时以 `CountDownLatch` 返回 `StartResult.Failed`，并明确记录 `server_bind_failed` + 异常类型/消息（非静默失败）。
- 路径校验：重写 `onWebsocketHandshakeReceivedAsServer`，要求 `request.resourceDescriptor == "/api/v1/r1/audio"`，否则记录 `handshake_rejected reason=INVALID_PATH` 并抛出 `InvalidDataException`（Java-WebSocket 返回 `HTTP/1.1 404 WebSocket Upgrade Failure` 并关闭连接）。
- 子协议协商：通过 `Draft_6455(extensions=[], protocols=[Protocol("r1-tv-audio")])` 强制仅接受 `r1-tv-audio`；`LoggingProtocol` 包装记录收到的 `Sec-WebSocket-Protocol` offer 与匹配结果；匹配成功时响应头返回 `Sec-WebSocket-Protocol: r1-tv-audio`；不匹配/缺失时握手失败（HTTP 404）。
- 消息处理：收到文本 `M3-1-A PING` 时向原连接发送 `M3-1-A PONG` 并记录收发日志；其他消息仅记录忽略。
- 连接处理：`onOpen` 记录客户端地址、路径、协商子协议；`onClose` 记录关闭码、原因、是否远端主动断开；正确接受客户端主动断开。
- 关闭与释放：`stop(2000)` 释放监听；控制入口随后以普通 `ServerSocket`（`SO_REUSEADDR=true`）探测 52181 是否可重新绑定，记录 `port_release_check released=...`。
- 端口占用模拟：`OCCUPY` 在当前进程内用普通 `ServerSocket` 绑定 52181 模拟真实占用；`RELEASE` 释放；不改正式端口。

### 5.3 `M3ValidationControlActivity`

- 仅 debug Manifest 注册并 `exported=true`，通过 adb 启动并按 `action` extra 执行 `START` / `STOP` / `OCCUPY` / `RELEASE` / `STATUS`，所有操作在单线程 Executor 串行执行，日志 tag `M3_1A_WS`。
- `onDestroy` 会停止 Server 并释放占用 socket，避免测试残留；无 UI 业务逻辑，仅显示状态文本。
- 未修改/未启动/未停止 `TvHttpServer`；HTTP 18080 服务在验证期间由原有 `AssistantForegroundService` 独立运行。

---

## 6. T1 真机测试环境与测试步骤

### 6.1 环境

| 项目 | 值 |
|---|---|
| 设备 | Phicomm T1，型号 `q201`，Android `7.1.2`，API `25`，构建 `NHG47L/20180123` |
| 分辨率 | 1920×1080 |
| 设备 IP | 192.168.1.101（adb `192.168.1.101:5555` 已连接） |
| 客户端 PC | Windows，局域网 IP 192.168.1.105 |
| TV APK | `tv-debug.apk` 12,306,103 bytes，`adb install -r` 成功，versionCode 1 / versionName 1.0 |
| HTTP 服务 | T1 主界面启动 `AssistantForegroundService`，`0.0.0.0:18080` 监听，`/api/v1/status` 返回 `ok=true`、`port=18080` |

### 6.2 测试步骤

1. `adb connect 192.168.1.101`；`adb install -r tv-debug.apk`。
2. 启动原有 TV 主界面并确认键启动 `AssistantForegroundService`；验证 18080 LISTEN 与 `/api/v1/status`。
3. 通过 `am start ... M3ValidationControlActivity --es action START` 启动临时 WebSocket Server；检查 logcat 与 `netstat`。
4. PC 客户端（Python 自实现 RFC6455 客户端 + Java-WebSocket 1.6.0 Client）连接 `ws://192.168.1.101:52181/api/v1/r1/audio`，携带子协议 `r1-tv-audio`，发送 3 次 `M3-1-A PING` 并校验 `M3-1-A PONG`，随后主动 Close。
5. 发送错误路径（`/api/v1/r1/audio-wrong`）、错误子协议（`wrong-proto`）、缺失子协议、多个子协议（`r1-tv-audio, other`）握手并记录 HTTP 状态/响应头与 TV 端日志。
6. 客户端断开后发送 `STATUS` 确认 `connections=0`、`running=true`；重复连接/收发正常。
7. 紧接连接关闭后 `STOP`：记录 `server_stopped`、`port_release_check released=true`、TV `netstat` 无 52181 LISTEN、PC TCP 连接失败；随后立即 `START` 再次成功绑定并完成 PING/PONG。
8. `STOP` → `OCCUPY`（绑定 52181）→ PC TCP 连接成功 → `START`：记录 `server_bind_failed`（`java.net.BindException: Address already in use`）与 `server_start_result=FAILED`；期间 HTTP 18080 仍返回 401 响应 → `RELEASE` → `START` 成功并 PING/PONG。
9. 验证期间多次执行原有 HTTP `/api/v1/status`（带配对 Token，Token 不写入报告/证据），返回 `ok=true`、`serviceRunning=true`、`port=18080`。

---

## 7. 验收结果（A1～A10）

| 编号 | 验收项目 | 结果 | 证据 / 结论 |
|---|---|---|---|
| A1 | Gradle 依赖 | **PASS** | `debugRuntimeClasspath` 解析 `org.java-websocket:Java-WebSocket:1.6.0`；见 §2 与 `evidence/m3-1-a/dependency_runtime.txt` |
| A2 | SLF4J | **PASS** | `slf4j-api:2.0.13` 唯一版本，无冲突；`slf4j-nop:2.0.13` 提供 provider；APK 含 `NOPServiceProvider` 与 service 文件；见 §2/§3 |
| A3 | 构建 | **PASS** | `:tv:assembleDebug` BUILD SUCCESSFUL；`testDebugUnitTest` 134/1889 全通过；`lintDebug` 通过（0 errors） |
| A4 | API 25 | **PASS** | T1 API 25 真机启动 Server 并成功监听 52181；持续运行 8 分钟以上（进程 PID 7096 稳定），无 FATAL EXCEPTION；见 §8 日志与 `tv_logcat_key.txt` |
| A5 | 端口 | **PASS** | 52181 绑定成功；STOP 后 `port_release_check released=true`、`netstat` 无 52181；立即再次 START 成功；见 `port_lifecycle.txt` |
| A6 | 通信 | **PASS** | PC 独立 Python RFC6455 客户端与 Java-WebSocket 1.6.0 客户端均完成 101 握手并收到 `M3-1-A PONG`；见 `client_valid_python.txt`、`client_valid_javawebsocket.txt` |
| A7 | 路径 | **PASS** | 正式路径 `/api/v1/r1/audio` 握手 101；错误路径返回 `HTTP/1.1 404 WebSocket Upgrade Failure` 且 TV 记录 `handshake_rejected reason=INVALID_PATH`；见 `client_rejections.txt` |
| A8 | 子协议 | **PASS** | 请求 `r1-tv-audio` 时响应 `Sec-WebSocket-Protocol: r1-tv-audio`；错误/缺失子协议返回 404 且日志 `accepted=false`；多 offer 含 `r1-tv-audio` 时正确协商；见 `client_rejections.txt` 与 TV 日志 |
| A9 | HTTP 隔离 | **PASS** | WS 服务启动、绑定失败期间原有 HTTP 18080 始终 LISTEN；`/api/v1/status` 返回 200（带 Token）或 401（无 Token 的合法鉴权响应），`ok=true`、`serviceRunning=true`；见 `http_isolation.txt` |
| A10 | 异常处理 | **PASS** | 模拟 52181 占用后 START 明确记录 `java.net.BindException: Address already in use`、`server_bind_failed`、`server_start_result=FAILED`，不静默失败；释放后重新 START 成功；见 `port_occupied.txt` |

> 本阶段目标只验证 TCP 52181 的 WebSocket Server；**UDP 52180 发现、T32 的 UDP 部分未实现、未测试（NOT TESTED）**，不属于 A1～A10 验收项，留待 M3-1-B。**正式 `hello/hello.ack`、`wakeup/session.ready`、PCM 音频未实现、未测试（NOT TESTED）**，按任务边界不得在本阶段实现。

---

## 8. 关键日志与测试证据

完整 TV 关键日志见 `docs/evidence/m3-1-a/tv_logcat_key.txt`（共 88 行）；以下为关键摘录（时间来自 T1 logcat）：

```text
12-21 17:09:53.292  7096  7096 I M3_1A_WS: activity_created sdk=25
12-21 17:09:53.292  7096  7096 I M3_1A_WS: control_action action=START
12-21 17:09:53.312  7096  7198 I M3_1A_WS: server_on_start port=52181 path=/api/v1/r1/audio subprotocol=r1-tv-audio
12-21 17:09:53.313  7096  7197 I M3_1A_WS: server_start_result=SUCCESS port=52181

12-21 17:15:25.682  7096  7200 I M3_1A_WS: subprotocol_offer offer='r1-tv-audio' expected='r1-tv-audio' accepted=true
12-21 17:15:25.692  7096  7200 I M3_1A_WS: message_received remote=/192.168.1.105:50632 text=M3-1-A PING
12-21 17:15:25.692  7096  7200 I M3_1A_WS: message_sent remote=/192.168.1.105:50632 text=M3-1-A PONG
12-21 17:15:25.708  7096  7198 I M3_1A_WS: client_close remote=/192.168.1.105:50632 code=1000 reason=M3-1-A client done remote=true

12-21 17:15:26.601  7096  7200 W M3_1A_WS: handshake_rejected reason=INVALID_PATH resource=/api/v1/r1/audio-wrong expected=/api/v1/r1/audio protocolOffer=r1-tv-audio
12-21 17:15:27.721  7096  7200 I M3_1A_WS: subprotocol_offer offer='wrong-proto' expected='r1-tv-audio' accepted=false
12-21 17:15:29.057  7096  7200 I M3_1A_WS: subprotocol_offer offer='' expected='r1-tv-audio' accepted=false
12-21 17:15:30.174  7096  7200 I M3_1A_WS: subprotocol_offer offer='r1-tv-audio, other' expected='r1-tv-audio' accepted=true
12-21 17:15:30.174  7096  7200 I M3_1A_WS: handshake_accepted resource=/api/v1/r1/audio protocolOffer=r1-tv-audio, other negotiatedProtocol=r1-tv-audio

12-21 17:15:56.112  7096  7197 I M3_1A_WS: server_stopped port=52181
12-21 17:15:56.115  7096  7197 I M3_1A_WS: port_release_check port=52181 released=true detail=bind probe succeeded
12-21 17:16:05.038  7096  7312 I M3_1A_WS: server_on_start port=52181 path=/api/v1/r1/audio subprotocol=r1-tv-audio
12-21 17:16:05.038  7096  7197 I M3_1A_WS: server_start_result=SUCCESS port=52181

12-21 17:16:44.808  7096  7197 I M3_1A_WS: occupy_port_result=SUCCESS port=52181
12-21 17:16:47.310  7096  7197 E M3_1A_WS: server_bind_failed port=52181 message=bind failed: java.net.BindException: Address already in use
12-21 17:16:47.311  7096  7197 E M3_1A_WS: server_start_result=FAILED port=52181 message=bind failed: java.net.BindException: Address already in use
12-21 17:16:50.602  7096  7197 I M3_1A_WS: occupy_port_released port=52181
12-21 17:16:52.918  7096  7408 I M3_1A_WS: server_on_start port=52181 path=/api/v1/r1/audio subprotocol=r1-tv-audio
12-21 17:16:52.918  7096  7197 I M3_1A_WS: server_start_result=SUCCESS port=52181

12-21 17:17:32.819  7096  7197 I M3_1A_WS: server_status running=true connections=0 occupied=false port=52181
```

Python 独立客户端（正确路径 + 子协议）：

```text
REQUEST path=/api/v1/r1/audio protocols=['r1-tv-audio']
STATUS HTTP/1.1 101 Web Socket Protocol Handshake
HEADER sec-websocket-protocol: r1-tv-audio
NEGOTIATED_SUBPROTOCOL=r1-tv-audio
MESSAGE 1 SEND=M3-1-A PING RECEIVE=M3-1-A PONG fin=True
MESSAGE 2 SEND=M3-1-A PING RECEIVE=M3-1-A PONG fin=True
MESSAGE 3 SEND=M3-1-A PING RECEIVE=M3-1-A PONG fin=True
CLOSE_ACK opcode=8 payload=b'\x03\xe8M3-1-A client done'
```

Java-WebSocket 1.6.0 客户端（PC，模拟 R1 Client 角色）：

```text
CLIENT_OPEN httpStatus=101 protocol=r1-tv-audio resource=/api/v1/r1/audio
CLIENT_CONNECTED=true
CLIENT_MESSAGE M3-1-A PONG
CLIENT_CLOSE code=1000 reason= remote=false
```

错误路径/子协议响应：

```text
--- wrong path ---
STATUS HTTP/1.1 404 WebSocket Upgrade Failure
--- wrong subprotocol ---
STATUS HTTP/1.1 404 WebSocket Upgrade Failure
--- no subprotocol ---
STATUS HTTP/1.1 404 WebSocket Upgrade Failure
--- multiple subprotocols (contains r1-tv-audio) ---
STATUS HTTP/1.1 101 Web Socket Protocol Handshake
sec-websocket-protocol: r1-tv-audio
```

端口释放/占用与 HTTP 隔离证据片段：

```text
# STOP 后（紧接连接关闭）
port_release_check port=52181 released=true detail=bind probe succeeded
netstat: tcp 0 0 :::18080 :::* LISTEN   (52181 已消失)
PC tcp connect: TCP_CONNECT_FAILED (timed out)

# 占用 52181 后 START
occupy_port_result=SUCCESS port=52181
PC tcp connect: TCP_CONNECT_OK host=192.168.1.101 port=52181
server_bind_failed port=52181 message=bind failed: java.net.BindException: Address already in use
HTTP_STATUS 401  (18080 仍由原 HTTP 服务响应，鉴权拒绝为预期)
netstat: tcp 0 0 :::18080 LISTEN / tcp 1 0 :::52181 LISTEN (占用 socket)

# 释放后 START
occupy_port_released port=52181
server_start_result=SUCCESS port=52181
HTTP 18080 带 Token /api/v1/status -> 200, ok=true, serviceRunning=true, port=18080
```

---

## 9. 已知问题与风险

1. **Java-WebSocket 默认 `reuseAddr=false` 的 TIME_WAIT 重绑风险（重要，M3-1-B 必须处理）**
   - 首次测试（未设置 `setReuseAddr(true)`）中，客户端连接关闭后立即 `STOP`，随后用普通 `ServerSocket` 探测/重新绑定 52181 出现 `java.net.BindException: Address already in use`（TIME_WAIT 占用；见早期日志 17:04:32/17:04:34）。这不是端口仍被监听，而是无 `SO_REUSEADDR` 时无法立即重绑。
   - 在验证 Server 与端口探针显式设置 `SO_REUSEADDR=true` 后，STOP 后立即探测释放与再次绑定全部通过（§7 A5、§8 日志）。
   - **结论**：M3-1-B 正式 WebSocket Server 必须显式 `setReuseAddr(true)`（或等价策略），否则服务/连接关闭后 60 秒内重启/重绑可能失败；`SO_REUSEADDR` 不会允许同一端口被第二个活动监听 socket 占用，真实端口占用仍会正常报 `BindException`（已实测）。

2. **Java-WebSocket 无内置路径路由**
   - `WebSocketServer` 默认接受任意 HTTP Request-URI；正式模块必须在 `onWebsocketHandshakeReceivedAsServer` 中校验 `resourceDescriptor` 并拒绝不匹配路径（本验证用 `InvalidDataException`，库返回 HTTP 404 并关闭连接）。已验证满足协议路径要求。

3. **子协议需要显式配置 Draft_6455 协议列表**
   - 默认 `Draft_6455` 不限制子协议；正式模块应使用 `Draft_6455(..., listOf(Protocol("r1-tv-audio")))`（或等价严格协商逻辑），否则缺失/错误子协议不会被拒绝。已验证 `r1-tv-audio` 协商、拒绝错误/缺失子协议及多 offer 选择均符合预期。

4. **NOP 屏蔽 Java-WebSocket 内部日志**
   - `slf4j-nop` 使库内部 trace/debug/error 日志不可见；验证阶段通过 `M3_1A_WS` 自有日志覆盖关键状态。若 M3-1-B 排障需要库内部日志，应评估小型 Android Log 适配器（不引入大型日志框架）。

5. **Windows .NET Framework `ClientWebSocket` 的兼容性观察（不影响冻结选型）**
   - 使用 PowerShell 5.1 / .NET Framework `ClientWebSocket` 测试时，客户端拒绝了 Java-WebSocket 回显的 `Connection` 头值（含 `Keep-Alive, Upgrade` 组合），连接失败；同一服务端使用 Python RFC6455 客户端与 Java-WebSocket 1.6.0 客户端（PC JVM）均正常完成 101 握手、子协议协商与 PING/PONG。R1 冻结选型为 Java-WebSocket 1.6.0 Client，且已实测互通；若未来引入第三方客户端，需注意其 HTTP 头解析严格性。

6. **临时验证组件残留**
   - 临时 Activity 仅在 debug 构建中存在；正式进入 M3-1-B 前应删除 `tv/src/debug/` 下的 `m3validation` 文件与 debug Manifest，避免临时代码、测试消息常量或 `exported` 调试入口进入后续构建/发布。

7. **本阶段未覆盖项（非失败项）**
   - UDP 52180 发现服务、正式 `hello/hello.ack`、`wakeup/session.ready`、PCM 音频传输、VAD/ASR/音频播放、自动连接/重连、开机自启动均未实现且未测试（按任务边界）；T32 中 UDP 部分留待 M3-1-B；T33 的正式 hello/hello.ack 交互留待 M3-1-B（本阶段仅完成 Java-WebSocket 1.6.0 在 API 25 的 Server 运行与路径/子协议验证）。

---

## 10. 是否建议进入 M3-1-B

**建议进入 M3-1-B。** 理由：

- Java-WebSocket 1.6.0 在 T1 Android 7.1.2（API 25）真机运行正常：Server 绑定 TCP 52181、持续运行无崩溃、独立客户端连接、PING/PONG、客户端断开清理、端口释放与立即重绑、绑定失败明确报告均通过。
- Gradle 依赖解析无冲突；SLF4J 2.0.13 + NOP 方案简单可靠；APK 实际包含所需类与 provider，API 25 真机加载运行正常。
- 路径 `/api/v1/r1/audio` 与子协议 `r1-tv-audio` 可通过 Java-WebSocket 1.6.0 的握手回调与 Draft 协议列表满足协议要求。
- 原有 HTTP 18080 服务在 WebSocket 运行与绑定失败期间均不受影响。

进入 M3-1-B 时必须落实的工程约束（来自本阶段实测）：

1. 正式 WebSocket Server 显式 `setReuseAddr(true)`。
2. 正式模块实现路径校验（拒绝非 `/api/v1/r1/audio`）与严格子协议协商（仅 `r1-tv-audio`）。
3. 启动绑定结果必须通过 `onStart`/`onError` 明确上报并记录清晰错误，不静默失败。
4. 清理临时 `m3validation` 组件后，按 M3-1-B 正式设计接入 UDP 52180 发现、服务生命周期与正式消息处理。
5. 不得因 M3-1-B 改动 M4/M5 既有内部实现或破坏 HTTP 18080 服务。
