# M3-1-B（TV 端）正式 WebSocket Server 与连接握手实施报告

- **阶段**：M3-1-B（TV 端正式通信基础，非完整 M3-1）
- **日期**：2026-12-21
- **依据**：`AGENTS.md`、`docs/PROJECT_STATUS.md`、`docs/M3_Master_Taskbook.md`、`docs/R1-TV_Communication_Design_V1.md`（V1.2 参数冻结）、`docs/M3-0_TV_Baseline_Report.md`、`docs/M3_1_A_TV_Technical_Validation_Report.md`
- **结论**：TV 端正式 WebSocket Server、路径/子协议校验、`hello`/`hello.ack` 握手、连接状态管理与前台服务独立生命周期集成已完成；M3-1-A 临时验证组件已清理；构建、单测、lint、T1 真机自测通过。**真实 R1 正式 Client 的 hello/hello.ack 联调（B9）为 NOT TESTED**（R1 正式 M3-1-B Client 尚未实施，既有 M3-1-A 临时 Client 仅发送 PING，不能作为 B9 证据）。**M3-1 未完成，不提前标记。**

---

## 1. 修改文件清单

### 1.1 新增正式代码

| 文件 | 职责 |
|---|---|
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/model/R1WebSocketState.kt` | 连接/服务/握手状态模型（STOPPED/STARTING/LISTENING/CONNECTED/READY/ERROR） |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/ws/R1WebSocketServerConfig.kt` | 冻结参数配置：TCP 52181、`/api/v1/r1/audio`、`r1-tv-audio` |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/ws/R1WebSocketStartResult.kt` | 启动结果与错误码（`R1_WS_BIND_FAILED`、`R1_WS_BIND_PORT_IN_USE`、`R1_WS_START_TIMEOUT` 等） |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/ws/R1HelloProcessor.kt` | 纯协议解析：`hello` 校验、版本不兼容错误、`hello.ack` 构造、不支持消息错误 |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/ws/R1WebSocketServerLifecycle.kt` | 生命周期接口（启动/停止/状态/端口），供控制器与测试替身使用 |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/ws/R1WebSocketServer.kt` | 正式独立 WebSocket Server：路径/子协议校验、握手处理、单活动连接状态机、异常与资源释放 |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/ws/R1WebSocketServerController.kt` | 独立异步生命周期控制器（与 HTTP 控制器同级，独立状态与互斥锁） |

### 1.2 修改的现有文件

| 文件 | 改动 |
|---|---|
| `tv/src/main/java/com/msd/voicecontroltvbymsd/app/AppContainer.kt` | 唯一装配点构造 `r1WebSocketServer`；生成并持久化 TV `device_id`；`close()` 停止 Server |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/app/AssistantApplication.kt` | 进程级懒加载 `r1WebSocketController`（与 `serviceController` 同级） |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/input/service/AssistantForegroundService.kt` | 服务启动时调用 `r1WebSocketController.requestStart()`；`ACTION_STOP` 与 `onDestroy` 调用 `requestStop()`；不改变 HTTP 控制逻辑 |

### 1.3 新增测试

| 文件 | 内容 |
|---|---|
| `tv/src/test/java/com/msd/voicecontroltvbymsd/r1/ws/R1HelloProcessorTest.kt` | 9 用例：hello/hello.ack 字段、版本错误、非法字段、非 hello 消息、错误消息 |
| `tv/src/test/java/com/msd/voicecontroltvbymsd/r1/ws/R1WebSocketServerControllerTest.kt` | 7 用例：启动/失败/重复启动/启动中停止/重复停止/ERROR 后重启 |
| `tv/src/test/java/com/msd/voicecontroltvbymsd/r1/ws/R1WebSocketServerTest.kt` | 12 用例：真实 loopback Server（路径/子协议/握手/不支持消息/二进制帧/新连接替换/旧连接关闭不清理新状态/停止释放端口/重启/重复启动/绑定失败） |

### 1.4 删除的 M3-1-A 临时验证代码

- `tv/src/debug/AndroidManifest.xml`
- `tv/src/debug/java/com/msd/voicecontroltvbymsd/m3validation/M3ValidationControlActivity.kt`
- `tv/src/debug/java/com/msd/voicecontroltvbymsd/m3validation/M3ValidationWebSocketServer.kt`
- 删除后 `tv/src/debug/` 目录为空并移除；保留 Java-WebSocket 1.6.0 与 SLF4J 2.0.13 正式依赖。

### 1.5 文档与证据

- 新增 `docs/M3_1_B_TV_Implementation_Report.md`（本报告）
- 更新 `docs/PROJECT_STATUS.md`、`docs/M3_Master_Taskbook.md`
- 本地证据 `docs/evidence/m3-1-b/`（已被 `.gitignore` 忽略，README 说明文件清单）

### 1.6 明确未修改

未修改 `TvHttpServer`、`AssistantServiceController`、`AssistantServiceState`、`InputEventProcessor`、`CommandDispatcher`、M4 Parser、M5 任何模块；未改动 Java-WebSocket/SLF4J 依赖版本；未实现 UDP 52180 发现、自动发现/重连、wakeup/session.*、PCM/VAD/ASR/TTS/audio.play；未实现开机自启；未改变协议字段与冻结参数；未修改 R1 项目仓库源码。

---

## 2. 正式 Server 架构和生命周期说明

### 2.1 正式 Server 组件（`r1/ws/R1WebSocketServer`）

- 基于 `org.java_websocket.server.WebSocketServer`（1.6.0），默认配置监听 `0.0.0.0:52181`。
- 启动前显式 `setReuseAddr(true)`（落实 DEBT-47/M3-1-A 约束，避免 TIME_WAIT 下立即重绑失败；真实端口占用仍正常报告 `BindException`）。
- 使用 `Draft_6455(extensions=[], protocols=[Protocol("r1-tv-audio")])` 严格协商标子议；`R1LoggingProtocol` 记录 offer 与匹配结果。
- 在 `onWebsocketHandshakeReceivedAsServer` 中精确校验 `resourceDescriptor == "/api/v1/r1/audio"`，不匹配记录 `handshake_rejected reason=INVALID_PATH` 并抛出 `InvalidDataException`（库返回 404 并关闭）。
- 启动结果通过 `CountDownLatch` 等待 `onStart`/`onError` 明确报告：成功返回 `Started(port)`；失败/超时返回 `Failed(errorCode, message)` 并把状态置为 `ERROR`；任何失败均记录清晰 Log（`bind_failed`、`errorCode`、异常类型/消息），不静默忽略。
- 停止时先清理活动连接（Close 1001 `server stopping`）并调用 `WebSocketServer.stop(2000)` 释放监听与线程；幂等，重复停止不会重复释放。
- 连接事件按 `WebSocket` 实例 identity 绑定到当前连接；新连接建立时关闭旧连接并在锁内把状态重置为 `CONNECTED`（不继承 `READY`）；旧连接迟到的 `onClose` 被识别为 `stale_close_ignored`，不会清除新连接状态。
- 只维护**单个活动连接**：新连接到来时替换旧连接；不扩展多设备独立语音会话（协议第一版不支持多个 R1 同时独立会话；协议未明确 TV 侧并发连接数，该项列为待确认）。

### 2.2 生命周期控制器（`r1/ws/R1WebSocketServerController`）

- 与 `AssistantServiceController` 同级、完全独立：独立 `StateFlow<R1WebSocketState>`（由 Server 持有）、独立 `Mutex` 串行启动/停止、独立 `startPending`/`stopRequested` 去重。
- `requestStart()`：已在 STARTING/LISTENING/CONNECTED/READY 或启动请求处理中时幂等忽略；从 STOPPED/ERROR 可启动。
- `requestStop()`：STOPPED 且无启动请求时忽略；启动过程中收到停止请求时，启动完成后立即停止。
- 所有异常捕获并记录；启动失败不抛出到服务层，HTTP 服务不受影响。

### 2.3 与前台服务集成

- 宿主：现有 `AssistantForegroundService` 共同宿主，不新增常驻服务，不依赖 `MainActivity`。
- 启动：`onStartCommand` 非 STOP 分支在确保前台通知后调用 `r1WebSocketController.requestStart()`；重复调用幂等。
- 停止：`ACTION_STOP` 与 `onDestroy` 调用 `r1WebSocketController.requestStop()`；`onDestroy` 无条件请求停止（幂等），保证服务重建/销毁时清理 Server 资源。
- HTTP 与 WebSocket 状态、端口、启停、失败互不影响：`AssistantForegroundService` 只观察 HTTP 状态决定前台通知/HTTP FAILED 退出；WebSocket 失败仅记录并保持 `ERROR` 状态，不会触发 HTTP 停止或服务退出。
- 未引入开机自启动机制（按任务禁止）。

### 2.4 与 HTTP Server 隔离

- `TvHttpServer` 未修改，仍使用原配置（默认 18080）、协议、鉴权与行为；WebSocket Server 使用独立 TCP 52181、独立包 `r1/`、独立生命周期与状态。
- T1 实测：WebSocket 正常、停止/重启及 52181 绑定失败期间，HTTP 18080 始终 LISTEN；WS 运行期间带配对 Token 的 `/api/v1/status` 返回 200（`ok=true`、`serviceRunning=true`、`port=18080`），未带 Token 返回 401。

---

## 3. AppContainer 装配说明

- `AppContainer` 新增 `val r1WebSocketServer = R1WebSocketServer(tvDeviceId = resolveTvDeviceId(appContext))`，构造参数采用默认冻结配置（52181、`/api/v1/r1/audio`、`r1-tv-audio`），是唯一依赖装配点。
- TV `device_id`：协议只给出示例值，未定义生成规则。本实现使用应用私有 `SharedPreferences`（`r1_ws_identity` → `tv_device_id`）持久化生成 `tv-<UUID>`（首次生成后跨启动/服务重启保持稳定；异常时回退 `tv-001`）。该实现选择列入待确认项。
- `AssistantApplication.r1WebSocketController` 懒加载为 `R1WebSocketServerController(server = container.r1WebSocketServer)`，与现有 `serviceController` 装配方式同级；`AssistantForegroundService` 通过 `AssistantApplication` 获取该控制器。
- `AppContainer.close()` 同步停止 `r1WebSocketServer`，避免进程内测试/关闭时残留监听。

---

## 4. hello / hello.ack 字段及处理流程

### 4.1 协议字段（严格按 `R1-TV_Communication_Design_V1.md` §3.2 / §5.5）

R1 → TV `hello`（允许字段）：

```json
{
  "type": "hello",
  "protocol": "r1-tv-audio",
  "version": 1,
  "device_id": "r1-001",
  "device_name": "R1 Speaker"
}
```

校验规则（`R1HelloProcessor`）：

| 字段 | 规则 |
|---|---|
| `type` | 必填字符串，必须为 `hello`；其他类型按“当前阶段不支持的消息”处理 |
| `protocol` | 必填字符串，必须为 `r1-tv-audio`；不匹配拒绝握手并关闭（协议未定义专用错误码，不自行发明） |
| `version` | 必填数值且为整数；不等于 `1` 时发送协议定义的 `UNSUPPORTED_VERSION` 错误；缺失/非整数/字符串拒绝并关闭 |
| `device_id` | 必填非空字符串 |
| `device_name` | 可选（缺失或 null 接受为 null；非字符串拒绝）；空字符串归一为 null |
| 未知字段 | 忽略（不进入 ack，不新增协议字段） |

TV → R1 `hello.ack`（满足条件后发送，字段精确为四项）：

```json
{
  "type": "hello.ack",
  "version": 1,
  "status": "ok",
  "device_id": "<TV device_id>"
}
```

版本不兼容响应（严格协议示例）：

```json
{
  "type": "error",
  "code": "UNSUPPORTED_VERSION",
  "message": "Protocol version not supported"
}
```

### 4.2 处理流程

1. 新连接 `onOpen` → 状态 `CONNECTED`（`connectionId`、远端地址，`deviceId=null`），不继承上一连接 `READY`。
2. 握手前仅接受合法 `hello`：校验通过 → 发送 `hello.ack` → 成功后设置 `READY` 并记录 `device_id`/`device_name`。
3. `version` 不匹配 → 发送 `UNSUPPORTED_VERSION` error → Close 1008 → 回退 `LISTENING`。
4. 握手前收到 `wakeup` 等非 `hello` 消息，或握手后收到任何文本消息（包括重复 `hello` 及其他业务消息）→ 回复协议统一 `error`（`INTERNAL_ERROR` / `Message not supported`）→ Close 1008，不进入/不保持误判的握手成功状态。
5. 握手前收到二进制帧 → 记录并 Close 1008（不解析 PCM，不实现 M3-2）。
6. `hello` 结构不完整/JSON 非法/协议名不符 → 记录具体 reason 并 Close 1008（协议未定义专用错误码，不自行新增）。
7. 连接关闭：仅当关闭的是当前活动连接时清理握手状态与设备信息，状态回退 `LISTENING`（Server 仍监听）或 `STOPPED`；旧连接关闭被忽略。
8. 握手仅是协议一致性与设备信息确认，**不是安全认证**；配对/认证机制仍未冻结。

### 4.3 协议未定义细节的处理（先报告，不新增协议字段/消息）

- **握手超时**：协议未定义，本阶段未设置自动握手超时；未握手连接仅在断开/服务停止时清理（列为风险与待确认）。
- **同时连接数量**：协议未明确 TV 侧并发上限；按最小实现单活动连接、新连接替换旧连接，不扩展多设备独立会话。
- **不支持消息/重复 hello 的错误码**：协议无专用错误码，使用协议已定义的 `INTERNAL_ERROR` 统一错误消息并关闭连接；如需专用语义须双方确认后再改。
- **`device_id` 生成规则**：协议未定义，使用应用私有持久化 `tv-<UUID>`；M3-1-C 发现协议需使用同一标识，待确认。
- **`device_name` 必填性**：§3.2 示例包含但未标注必填；按设备显示名可选处理。

---

## 5. 连接状态模型

状态枚举（`R1WebSocketStatus`）：

| 状态 | 含义 | 触发 |
|---|---|---|
| `STOPPED` | Server 未启动 | 初始 / 停止完成 |
| `STARTING` | 正在启动/绑定端口 | `startWebSocketServer()` 开始 |
| `LISTENING` | 已监听端口，无活动客户端 | 绑定成功；活动连接关闭但 Server 仍监听 |
| `CONNECTED` | 客户端已连接但未完成握手 | `onOpen`；新连接建立时不继承旧 READY |
| `READY` | `hello` 校验通过且 `hello.ack` 已发送 | 握手成功 |
| `ERROR` | Server 启动失败或服务端错误 | 绑定失败/启动异常/超时/服务端错误；保留 errorCode/errorMessage |

- 状态对象同时暴露 `port`、`connectionId`、`remoteAddress`、`deviceId`、`deviceName`、`errorCode`、`errorMessage`、`startedAtMs`、`updatedAtMs`。
- 线程安全：生命周期操作由 `lifecycleLock` 串行；状态与活动连接字段由 `stateLock` 保护并通过 `StateFlow` 发布；连接 identity 校验防止旧连接回调污染新连接状态。
- 多个客户端：单活动连接模型；新连接替换旧连接（旧连接以 NORMAL 关闭），不默认支持多设备业务。

---

## 6. 临时测试代码清理清单

已删除（确认正式模块已替代验证功能后）：

1. `tv/src/debug/java/com/msd/voicecontroltvbymsd/m3validation/M3ValidationWebSocketServer.kt`（临时 Server/路径/协议/PING-PONG）
2. `tv/src/debug/java/com/msd/voicecontroltvbymsd/m3validation/M3ValidationControlActivity.kt`（临时 START/STOP/OCCUPY/RELEASE/STATUS 调试入口）
3. `tv/src/debug/AndroidManifest.xml`（临时 exported 调试 Activity 配置）
4. 空目录 `tv/src/debug/` 已移除

保留：`gradle/libs.versions.toml` 与 `tv/build.gradle.kts` 中的 Java-WebSocket 1.6.0 / SLF4J 2.0.13 API+NOP 依赖（版本未改）；项目原有调试工具未删除；R1 项目仓库未修改。

---

## 7. 构建及测试结果

| 验证 | 命令 | 结果 |
|---|---|---|
| Debug 构建 | `.\gradlew.bat :tv:assembleDebug --no-daemon --console=plain` | **BUILD SUCCESSFUL**；APK `tv/build/outputs/apk/debug/tv-debug.apk`，12,458,363 bytes |
| 单元测试（JVM） | `.\gradlew.bat :tv:testDebugUnitTest --no-daemon --console=plain` | **BUILD SUCCESSFUL**；137 套件 / 1917 用例，0 失败 0 错误 0 跳过（基线 134/1889 + 新增 3 套件/28 用例） |
| Lint | `.\gradlew.bat :tv:lintDebug --no-daemon --console=plain` | **BUILD SUCCESSFUL**；0 errors，2 warnings（均为既有 `OldTargetApi`、`DrawAllocation`，无新增告警） |

> JVM 单元测试与 loopback 集成测试通过不等于真机通过；真机结果见 §8/§9。验证层级区分：JVM 测试；T1 真机；PC 独立客户端；R1 真机仅使用 M3-1-A 临时 Client。

---

## 8. T1 真机日志和证据

环境：Phicomm T1 `q201`，Android 7.1.2 / API 25，`192.168.1.101:5555`；APK 安装成功；`AssistantForegroundService` 前台运行；TCP 18080 与 52181 同时 LISTEN。PC 客户端 IP 192.168.1.105。

证据文件位于 `docs/evidence/m3-1-b/`（本地忽略目录，README 有清单）：

- `pc_client_output.txt`、`pc_client_test.py`、`t1_ws_logcat_pc_test.txt`
- `t1_ws_logcat_lifecycle.txt`（启动/停止/重启/端口重绑）
- `t1_ws_logcat_bind_failure.txt`（52181 被占用绑定失败与 HTTP 隔离）
- `t1_ws_logcat_r1_connection.txt`、`r1_m3validation_logcat.txt`（R1 真机既有 M3-1-A 临时 Client 连接）
- `http_status_check.txt`（WS 运行期间 HTTP 18080 `/api/v1/status` 带 Token 返回 200；Token 不落盘）
- `t1_environment.txt`、`verification_summary.txt`

关键事实：

1. PC 独立 RFC6455 客户端连接 `ws://192.168.1.101:52181/api/v1/r1/audio`，子协议 `r1-tv-audio`：HTTP 101，响应头 `Sec-WebSocket-Protocol: r1-tv-audio`；发送 `hello` 收到 `{"type":"hello.ack","version":1,"status":"ok","device_id":"tv-2b6936e9-3ac1-40cf-a589-f8cafef6e03e"}`，字段精确四项。
2. 错误路径 `/api/v1/r1/audio-wrong`、错误子协议 `wrong-proto`、缺失子协议均返回 `HTTP/1.1 404 WebSocket Upgrade Failure`；T1 记录 `rejected reason=INVALID_PATH` / `subprotocol_offer ... accepted=false`。
3. `hello version=2` → `{"type":"error","code":"UNSUPPORTED_VERSION","message":"Protocol version not supported"}`，随后 WS Close 1008，状态回退 LISTENING。
4. 握手前 `wakeup` 与握手后 `session.ready`/`wakeup` → `error/INTERNAL_ERROR/Message not supported`，Close 1008，不误判握手成功。
5. 服务通过主界面停止后 18080/52181 均释放；重新启动后 WS 52181 重新绑定（durationMs=3）并再次完成 PC 握手；`am force-stop` 后两端口释放，重启服务恢复。
6. 用 `toybox nc -l -p 52181` 占用 52181 后启动服务：HTTP 18080 仍 LISTEN；WS 日志 `event=bind_failed port=52181 errorCode=R1_WS_BIND_PORT_IN_USE message=failed to bind 0.0.0.0:52181: java.net.BindException: Address already in use`；控制器 `start_failed`；期间 HTTP `/api/v1/status` 返回 401（服务正常响应）；释放占用并重启服务后恢复绑定。启动失败不静默、不导致 HTTP 退出。
7. `device_id` 持久化：服务重启后 `hello.ack` 返回同一 `tv-<UUID>`；`SharedPreferences` 异常时回退 `tv-001`。

关键日志摘录（完整见证据）：

```text
R1WebSocketServer: module=r1_ws stage=server event=started port=52181 path=/api/v1/r1/audio subprotocol=r1-tv-audio
R1WebSocketServer: module=r1_ws stage=handshake event=completed connectionId=1 device_id=r1-pc-evidence device_name=PC Test Client negotiatedProtocol=r1-tv-audio
R1WebSocketServer: module=r1_ws stage=connection event=closed connectionId=1 ... code=1000 ... remoteInitiated=true handshakeComplete=true nextStatus=LISTENING
R1WebSocketServer: module=r1_ws stage=server event=bind_failed port=52181 errorCode=R1_WS_BIND_PORT_IN_USE message=failed to bind 0.0.0.0:52181: java.net.BindException: Address already in use
R1WebSocketServer: module=r1_ws stage=server event=stopped port=52181
```

---

## 9. R1 真实设备联调结果

环境：R1 真机 `192.168.1.106:5555`，Android 5.1.1 / API 22；R1 现有 M3-1-A 验证 APK（Web Console 8088）运行中。

- 使用 R1 项目 M3-1-A 验证通过的临时 Client（`cn.workbuddy.r1client.m3validation.M3ValidationWsClient`，`op=m3ws`）手动配置 TV IP/端口（仅设备临时 `files/m3_1_a_test.conf`，测试后已恢复原值）连接 T1 正式 Server：
  - R1 日志：`client_open id=3 httpStatus=101 subprotocol=r1-tv-audio uri=ws://192.168.1.101:52181/api/v1/r1/audio`。
  - T1 日志：来自 `192.168.1.106` 的连接 `connected ... path=/api/v1/r1/audio subprotocol=r1-tv-audio`；随后该临时 Client 自动发送 `M3-1-A PING`（非 JSON），T1 按无效握手 Close 1008；R1 日志 `client_closed ... code=1008 reason=invalid handshake remote=true`。
- **已验证**：R1 真机（API 22）能连 T1 正式 Server TCP 52181；正式路径与子协议协商成功；非正式消息被正确拒绝。
- **B9（真实 R1 正式 Client 完成 hello/hello.ack）为 NOT TESTED**：R1 项目状态为 M3-1-B 待启动，尚无正式 `hello` Client；M3-1-A 临时 Client 按设计只发送 PING、不实现 hello，不能作为双设备握手通过证据。
- R1 项目源码未修改；R1 设备上的 `files/m3_1_a_test.conf` 已恢复为 `host=192.168.1.105, port=52181`；临时验证 Client 已通过 console `v=stop` 关闭（`ws_threads=count:0`）。

---

## 10. 遗留问题和风险

1. **B9 真实 R1 hello/hello.ack 联调未完成（阻塞 M3-1 验收）**：需要 R1 侧 M3-1-B 正式 Client 完成后，双方再执行 T1↔R1 真机握手联调与 T33；不得以 PC 客户端或 M3-1-A 临时 Client 替代。
2. **握手超时未定义**：协议未定义握手超时，本阶段未设置定时器；未完成握手的连接会保持 `CONNECTED` 直到客户端断开/服务停止。需双方确认是否以及如何定义握手超时（不在 TV 单侧发明协议）。
3. **同时连接模型待确认**：协议未明确 TV 侧并发连接上限；当前为单活动连接、新连接替换旧连接。若未来支持多连接/多设备会话需协议与任务书明确。
4. **错误映射待确认**：协议仅定义 `UNSUPPORTED_VERSION` 用于版本不兼容；`protocol` 不匹配/字段缺失使用关闭连接，不支持消息/重复 `hello` 使用 `INTERNAL_ERROR` + Close 1008。若 R1 需要专用错误码/不同行为须跨项目确认。
5. **`device_id` 规则未定义**：当前使用应用私有持久化 `tv-<UUID>`，回退 `tv-001`；M3-1-C UDP 发现协议需复用同一标识，待双方确认（多 TV 识别依赖该值）。
6. **`device_name` 必填性未明确**：当前按可选处理，缺失/空串接受；非字符串拒绝。
7. **握手不是安全认证**：当前可信局域网下无认证/配对；正式长期使用前需冻结配对认证方案（协议 §16.8 #1、任务书 §7.3）。
8. **绑定失败不自动重试**：本阶段未实现自动重连/退避（任务禁止）；52181 被占用时状态为 `ERROR`，需重启服务/释放端口后恢复。
9. **T1 长期稳定性与开机自启未验证**：本阶段未实现开机自启（待决策）；未做跨天长稳测试。
10. **R1 既有 OpusCodec 初始化问题**：独立既有问题，不属于本阶段 TV 改动；仍阻断 R1 完整原厂唤醒会话验证（由 R1 侧处置）。

---

## 11. 验收标准核对

| 编号 | 验收项目 | 结果 | 依据 |
|---|---|---|---|
| B1 | 正式 Server | **PASS** | `r1/ws/R1WebSocketServer.kt` 独立组件；§2、§7 |
| B2 | 端口 | **PASS** | T1 成功监听 TCP 52181；停止释放、重启重绑；§8 |
| B3 | 路径 | **PASS** | 正式 Path 101，错误路径 404 + INVALID_PATH；§8/JVM 测试 |
| B4 | 子协议 | **PASS** | `r1-tv-audio` 协商成功；错误/缺失拒绝；§8/JVM 测试 |
| B5 | 握手 | **PASS** | TV 端实现 + T1 上 PC 独立客户端 `hello`/`hello.ack` 成功、版本错误与非法握手关闭；JVM 测试；真实 R1 hello 见 B9 NOT TESTED |
| B6 | 状态 | **PASS** | 状态模型与转换 JVM 测试；T1 logcat 连接/关闭/旧连接替换；新连接不继承 READY |
| B7 | 生命周期 | **PASS** | 服务启动/停止/重启、force-stop 后恢复、重复启停幂等、端口释放；T1+JVM |
| B8 | HTTP 隔离 | **PASS** | 未修改 TvHttpServer；WS 运行/停止/绑定失败期间 18080 LISTEN；状态接口 200/401 验证 |
| B9 | 真机联调 | **NOT TESTED** | 真实 R1 仅用 M3-1-A 临时 Client 验证连接/路径/子协议；R1 正式 Client 未就绪，无真实 hello/hello.ack |
| B10 | 临时代码 | **PASS** | 删除 `tv/src/debug/` 下全部 M3-1-A 临时文件与 debug Manifest；§6 |
| B11 | 回归 | **PASS** | `assembleDebug`、`testDebugUnitTest` 137/1917、`lintDebug` 通过；§7 |
| B12 | 边界 | **PASS** | 未实现 UDP 发现/重连/wakeup/session/PCM/VAD/ASR/TTS/audio.play；未改 M4/M5/HTTP/协议冻结参数；未解冻 M5；未开机自启 |

> 说明：B5 为“TV 端握手实现与 PC 独立客户端验证 PASS”；**整项 M3-1 的 T1↔R1 真机握手联调需在 B9 完成后关闭**，当前不将 M3-1 标记完成。

---

## 12. 是否建议进入 M3-1-C

**有条件建议**：

- TV 侧 M3-1-B 通信基础（正式 Server、路径/子协议、`hello/hello.ack`、状态、生命周期、清理）已就绪，可通过 JVM/T1 自测，TV 侧代码具备继续开发的条件。
- 但 **B9（T1 与 R1 正式 Client 真机 hello 握手）仍为 NOT TESTED**，M3-1 未完成。建议先由 R1 侧提供正式 `hello` Client，完成 T1↔R1 真机握手联调与 T33 后再正式进入 M3-1-C；如项目负责人同意并行准备 TV 侧 UDP 52180 发现（M3-1-C），不得将 M3-1-B/M3-1 标记为完成，且需保留 B9 为未关闭项。

---

## 13. 已确认的兼容性处理（API 24/25）

- 新代码仅使用 Java 8 与 API 1+ 能力：`CountDownLatch`、`AtomicLong`、`InetSocketAddress`、`SharedPreferences`、`UUID`、`StateFlow`/`Mutex`；无 API 26+ 常量或方法。
- 未使用 `java.time`、新版文件 API、`Settings.Secure` 或高版本系统服务；无 `Build.VERSION.SDK_INT` 分支需求。
- Java-WebSocket 1.6.0 + SLF4J 2.0.13（NOP）已沿用 M3-1-A 通过 API 25 的验证配置；本次 T1（API 25）真机实际运行 Server、路径/子协议、握手、停止/重启、绑定失败与 HTTP 隔离通过。
- 未引入新依赖、未改变 minSdk/targetSdk/compileSdk 或构建链。
