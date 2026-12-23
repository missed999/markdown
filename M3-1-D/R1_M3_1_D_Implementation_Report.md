# M3-1-D（R1 端，阶段二）语音会话控制接入实施报告

- **任务**：M3-1-D 阶段二（R1 原厂唤醒接入 `TvLinkWs`、`wakeup` 发送、`session.ready` 接收校验、会话隔离与清理）+ 阶段三（双端真机联调，T1 192.168.1.101 API 25 ↔ R1 192.168.1.106 API 22）
- **日期**：2026-12-23
- **依据**：TV 项目 `docs/R1-TV_Communication_Design_V1.md` V1.2（§5 / §5.6 / §9 / §11.1 / §11.3 / §16.2）、`docs/M3_Master_Taskbook.md` V2.0、`docs/M3_1_D_TV_Implementation_Report.md`、`r1docs/R1_PROJECT_STATUS.md`、`r1docs/R1_M3_1_C_Implementation_Report.md`
- **状态声明**：
  - **R1 端阶段二完成（代码/测试/文档）**：`TvSessionProtocol`、`TvSessionController`、`TvLinkWs` 会话控制路由、`XzBootstrap` 装配与 WakeupBridge 接入、WebConsole/状态观察输出；2026-12-23 收尾核对现有实现符合两项冻结规则，R1 代码未再修改。
  - **TV 端阶段一已完成**：本次收尾补齐 TV `wakeup_word` 1～128 字符/禁止 ISO 控制字符校验，JVM 145 套件/1998 用例、`:tv:assembleDebug`、`:tv:lintDebug` 通过。
  - **宿主纯逻辑自测通过**：收尾复验 `passed=118 failed=0`；完整构建链（javac → R8 → dex → Smali 合并 → Janus 验签）复验 **rc=0 / PASS**；APK 原厂内容逐字节未变。
  - **阶段三双端真机联调已执行并通过（2026-12-23）**：T1 192.168.1.101（Android 7.1.2 / API 25）↔ R1 192.168.1.106（Android 5.1.1 / API 22），使用本报告阶段二 APK（SHA-256 `fc8d8bae...787888`，R1 端未改代码）与 TV 真机阶段构建（`tv-debug.apk` 12,403,214 B / SHA-256 `c375b6f5...26f91c8`，含 `wakeup_timestamp` 日志模板修复）。§6.1～§6.4 全项、阶段一 §4.7 与阶段二 §5.6 真机项 **PASS**（仅 2 个失败注入分支真机未构造：TV `session.ready` 发送失败、R1 `wakeup` 发送失败，由 JVM/宿主自测覆盖）；真实原厂唤醒经 R1 播放本地唤醒词音频触发原厂 USC 引擎声学识别（msgcenter `key=wakeup` → `WakeupBridge` → 原厂 `SessionController`/A4 `enterASR` + TV 会话控制）完成。原 §6 真机清单已由 §9 逐项结果关闭（保留历史标题）。
  - **M3-1-D 会话控制功能与原厂唤醒通过，完整音频链路尚未实施；M3-1-D 验收待项目负责人确认，M3-1 整体未完成**；M5 冻结不变；OpusCodec 初始化失败仍在（独立、未修复/未绕过）。
  - 未实现 PCM、VAD、ASR、TTS、`audio.play`、`session.state`、`session.sleep`、命令执行；未修改 `WakeupBridge` / `UscTap` / `SessionController` / `AudioCapture` / `OpusCodec` / `TtsPlayer` / 任何 Smali Hook（含 A4）；未处理 OpusCodec 既有问题。

---

## 1. 修改文件清单

### 1.1 新增正式源码（`04-build-scripts/device/v2src/cn/workbuddy/r1client/`）

| 文件 | 职责 |
|---|---|
| `TvSessionProtocol.java` | M3-1-D 会话控制协议纯 Java 编解码：`wakeup` 字段校验与构造、`session.ready` 字段与 `audio_format` 精确校验、`error` 可选 `session_id` 解析；不依赖 Android/网络 |
| `TvSessionController.java` | R1 端语音会话控制状态机（纯 Java）：`IDLE/ESTABLISHING/READY/ENDED/FAILED`、活动会话唯一性、`session_id` 生成与失效历史（最近 256）、连接身份绑定、重复唤醒同 `session_id` 幂等重发、`session.ready` 匹配校验、TV `error` 处理、断开/替换/服务停止清理、旧消息与旧清理隔离、状态文本与日志出口 |

### 1.2 修改的现有源码

| 文件 | 改动 |
|---|---|
| `TvLinkWs.java` | ① 新增 `setSessionController(...)`、`getActiveConnectionId()`、`sendSessionText(...)`（仅当前连接 `READY` 可发送）；② 状态迁移通知同步分发给 `TvSessionController.onLinkStateChanged(...)`；③ 连接 `READY` 后仅将 `session.ready` 与协议 `error` 路由给会话控制层，其余消息仍按既有不支持消息处理（握手前行为不变）；④ `disconnect()` 开始关闭时通知 `CLOSING` 清理会话；⑤ 既有路径/子协议/`hello`/`hello.ack`/5 秒握手超时/10 秒 Ping-Pong/连接身份隔离逻辑保持不变 |
| `XzBootstrap.java` | ① 新增 `tvSession` 字段并在 7d 初始化块创建 `TvSessionController`，经 `Transport`/`LogSink` 适配 `TvLinkWs` 与 `android.util.Log` + `SessionLog`；② `WakeupBridge.OnWakeup` 回调在调用既有 `SessionController.onWakeup(word)` 之后独立调用 `tvSession.onWakeupEvent(word)`，异常捕获隔离；③ 调试唤醒 `op=wakeup` 同时模拟 TV 会话控制触发（不改变既有 `debugWakeup()` 原厂链路）；④ `tvLinkControl("status")` 与 `/api/status` 增加会话状态只读输出；⑤ `shutdown` 调用 `onServiceStopped()`；⑥ 初始化失败时 `tvSession` 置空，原厂链路不受影响 |

### 1.3 明确未修改

- 未修改 `WakeupBridge.java`、`UscTap.java`（A4 延迟 `enterASR()`）、`SessionController.java`、`AudioCapture.java`、`OpusCodec.java`、`TtsPlayer.java`、`XiaoZhiWs.java`、`OtaClient.java`。
- 未修改 `uni_smali/` 任何 Smali Hook（A1/A2/A3/A4/A5-A7 全部无 diff）、`keep_v23.pro`、`build_rel_V205.sh`、`build_v205.sh`、`Unisound.apk`、`libr1opus.so`、Manifest、`resources.arsc`、签名文件。
- 阶段二实施时未修改 TV 项目 Kotlin 源码/测试；2026-12-23 收尾仅按任务要求补齐 TV 端 `R1SessionControlProcessor` 的 `wakeup_word` ISO 控制字符校验及对应 JVM 测试，未改 M4/M5/统一输入体系/HTTP 协议/冻结参数（UDP 52180、TCP 52181、路径、子协议、V1、Java-WebSocket 1.6.0）。
- 未实现 PCM 上行、音频帧、VAD、ASR、`audio.play`/`audio.playback.done`、`session.state`、`session.sleep`/`session.sleep.ack`、TTS、命令执行；未启动 `AudioCapture`，未调用 `enterASR()`。
- 未修复或绕过既有 OpusCodec 初始化失败问题。

### 1.4 新增证据（`r1docs/evidence/m3-1-d/`）

| 路径 | 内容 |
|---|---|
| `tests/TvSessionControlSelfTest.java` | 宿主 JVM 会话控制纯逻辑自测（协议字段、连接未 READY、wakeup 发送、session.ready 匹配/不匹配/重复、TV error、发送失败、断开/重连、连接替换、旧清理隔离、服务停止、会话 ID 失效与多会话隔离） |
| `logs/session_control_selftest.txt` | 自测结果：`passed=118 failed=0` |
| `logs/build_check.txt` | 构建前自检全就绪（`PY=python`） |
| `logs/build_rel_V205_console.txt` | 完整构建链控制台输出（rc=0，Janus verify_v1 PASS） |
| `logs/dex_check.txt` | R8/合并 dex 统计、API 22 禁用引用检查、新类存在性、关键字符串、Smali 产物 |
| `logs/apk_integrity_check.txt` | APK 大小/SHA-256、原厂 134 条目与 Manifest/resources/签名逐字节一致性 |
| `logs/static_boundary_check.txt` | 修改范围、新类无外部业务/音频引用、原厂唤醒/音频文件与 Smali 无 diff |

---

## 2. R1 端实现说明

### 2.1 WakeupBridge 接入方式（保留原厂唤醒链路）

- `WakeupBridge` 本身**未修改**：仍只通过 msgcenter 总线 `type=33554432`（`key=wakeup`）接收原厂唤醒并回调 `OnWakeup.onWakeup(word)`。
- 接入点位于唯一装配处 `XzBootstrap.buildPipeline()` 的 `WakeupBridge.OnWakeup` 回调：
  1. 保留既有 `VoicePower.isOff()` 省电模式拦截；
  2. 先调用既有 `SessionController.onWakeup(word)`，原厂唤醒应答音、开麦、原厂会话流程不受影响；
  3. 再独立调用 `TvSessionController.onWakeupEvent(word)`，异常单独捕获，仅记录日志，不反向影响原厂流程。
- A4 Smali Hook（`UscTap.onWakeup(ctx)` 延迟 400ms 调 `ctx.engine().enterASR()`）与 `UscTap.java` **未修改**；原厂开麦仍由原厂唤醒事件链触发。TV 会话控制不调用 `enterASR()`、不启动录音、不改变原厂唤醒时序与触发条件。
- 调试入口 `op=wakeup`（`XzBootstrap.debugWakeup()`）在既有 `SessionController.debugWakeup()` 之后同样触发一次 `tvSession.onWakeupEvent("小智小智")`，仅用于调试联调，不改变原厂唤醒路径。

### 2.2 `wakeup` 发送实现（协议 §5.1 / §5.6.3）

- 触发条件：原厂唤醒通知到达且 TV WebSocket 连接状态为 `READY`（`TvLinkWs.State.READY`，已通过 `hello`/`hello.ack`）。
- 连接未 READY / 未连接时：记录 `module=tv_session stage=wakeup event=not_sent reason=link_not_ready`，**不发送、不缓存唤醒事件、不在未来连接或握手完成后补发**；不阻断、延迟或改变原厂唤醒和开麦流程（原厂 `SessionController.onWakeup(word)` 与 A4 开麦继续运行）。该行为已按协议 §5.6.7 正式冻结，不再是临时实现选择。
- 消息字段严格为协议 §5.1：
  ```json
  {"type":"wakeup","session_id":"session-<UUID>","wakeup_word":"小讯小讯","timestamp":<当前毫秒>}
  ```
  不新增字段，不写入设备身份/连接身份到 `session_id`。
- `session_id` 默认 `session-<UUID>`（44 字符，满足 1～128 字符、非全空白、无 ISO 控制字符；每次有效新会话唯一，跳过已失效历史值；不持久化，进程重启不恢复旧会话）。
- `wakeup_word` 发送前按协议 §5.6.3 相同规则校验（1～128 字符、非全空白、禁止 ISO 控制字符）；非法则不发送并记录 `invalid_wakeup_word`。
- `timestamp` 为当前毫秒时间戳（`> 0` 整数）；协议 §5.6.5 未定义 TTL，未引入时间窗。
- 当前存在活动会话（同连接）时再次收到原厂唤醒：按协议 §5.6.1 / §5.6.7 正式规则复用当前活动会话的 `session_id`，**不生成新 `session_id`**，使用相同 `session_id` 重发 `wakeup`；不启动第二个会话。TV 收到相同活动 `session_id` 的重复 `wakeup` 时幂等重发 `session.ready`，不创建第二个活动会话；不同 `session_id` 返回 `SESSION_BUSY`。
- 发送失败（返回 false 或异常）：记录 `wakeup_send_failed` / `wakeup_resend_failed`，清理当前活动会话、状态置 `FAILED` 并失效该 `session_id`；不重试发送、不触发原厂唤醒。

### 2.3 `session.ready` 接收与校验（协议 §5.2 / §11.3）

- `TvLinkWs` 仅在连接 `READY` 后将 `type=session.ready` 与协议 `error` 路由给 `TvSessionController`；握手前消息、其它未知消息和二进制帧仍按既有不支持消息处理，不改变 M3-1-B 语义。
- 校验内容：
  - JSON 可解析、`type` 为字符串 `session.ready`；
  - `session_id` 满足 1～128 字符、非全空白、无 ISO 控制字符；
  - `audio_format` 为对象，`codec == "pcm_s16le"`、`sample_rate == 16000`、`channels == 1`、`frame_duration_ms == 60`（严格整数，拒绝小数/字符串/错误值）；未知字段忽略。
- 会话匹配：
  - 当前必须存在活动会话；
  - `connectionId` 必须等于活动会话绑定的连接身份；
  - `session_id` 必须等于活动会话 `session_id`；
  - 会话状态必须为 `ESTABLISHING`，且连接当前仍为 `READY`；
  - 满足条件才进入 `READY` 并记录 `audio_format`；重复 `session.ready`（已 `READY` 同 `session_id`）记录 `duplicate_ready` 并忽略；
  - 旧会话 / 未知会话 / `session_id` 不匹配 / 连接不匹配 / 格式非法 / 链路未 READY 的消息一律忽略并记录原因，**不修改当前会话状态**。
- 收到匹配的 `session.ready` 后只更新会话控制状态与日志：**不启动 `AudioCapture`、不调用 `enterASR()`、不发送/启动 PCM、不启动 ASR**；`session.ready` 仅表示会话控制层双方就绪，不代表音频通道可用。
- 协议 `error` 消息：校验 `type=error`、`code` 非空字符串，解析可选 `message` / `session_id`；仅当连接与活动会话 `session_id` 均匹配时将会话置 `FAILED`（记录 `errorCode` / 原因）；缺少或不匹配 `session_id` 的错误忽略，避免旧消息污染新会话。

### 2.4 会话状态、隔离与清理

- 独立状态机：`IDLE`（无活动会话）/ `ESTABLISHING`（已发送 wakeup 等待 ready）/ `READY`（收到匹配 ready）/ `ENDED`（断开、连接替换、服务停止等结束）/ `FAILED`（发送失败或 TV error）。与 WebSocket 连接/握手状态（`TvLinkWs.State`）分离。
- 连接身份隔离：活动会话绑定 `connectionId` 与 `session_id`；`TvLinkWs` 状态迁移通知携带当前 `activeId`。
  - `CLOSING` / `DISCONNECTED` / `ERROR`：清理绑定该连接的活动会话，原因 `link_closing` / `connection_closed` / `link_error`；
  - 新连接 `CONNECTING`/`CONNECTED` 或新连接 `READY`：旧连接会话按 `connection_replaced` 清理，新连接 `READY` 仅表示连接就绪，**不恢复旧会话、不自动发送 wakeup**；
  - 旧连接迟到的清理通知（`connectionId` 与当前活动会话不匹配且非新连接建立）忽略，不影响新会话；
  - 服务停止（`onServiceStopped()`，或调试 `shutdown`）：清理活动会话，幂等。
- 失效历史：任何已结束/失败会话的 `session_id` 进入有界集合（最近 256），旧 `session.ready` / 旧 `error` / 新会话不匹配消息均不会驱动状态变化；新会话使用新 `session_id`，不继承旧会话状态。
- 时间边界：按协议 §5.6.5 当前不设置 `wakeup` 时间戳 TTL，也不设置独立会话建立超时；WebSocket 5 秒应用层握手超时仅约束连接握手，不是会话建立超时。
- 协议 §5.6.7 正式冻结：唤醒发生时 TV 未连接/WS 未 READY，R1 不发送、不缓存、不补发，仅记录 `not_sent`；活动会话期间再次原厂唤醒复用同 `session_id` 幂等重发，TV 幂等重发 `session.ready`；不同 `session_id` 在活动会话期间返回 `SESSION_BUSY`。收尾核对现有实现符合规则，未再修改 R1 代码。

### 2.5 日志

- 统一模块前缀 `module=tv_session`，包含 `stage`、`event`、`connectionId`、`session_id`、`wakeup_word`、`durationMs`、`reason`、`errorCode`、`message`、`resultCode`、`audio_format` 等字段；通过 `android.util.Log`（tag `R1_TV_SESSION`）与 `SessionLog` 双写。
- `TvLinkWs` 新增 `module=tv_ws stage=session` 事件：`sent`、`send_rejected`、`send_failed`、`session_ready_received`、`error_received`、回调异常。
- 不记录 PCM、Token、Cookie、Authorization 或敏感认证数据；日志只含会话控制标识与固定唤醒词。

---

## 3. 构建与宿主验证结果

### 3.1 宿主纯逻辑自测

- 命令：`javac` 编译 `TvSessionProtocol.java`、`TvSessionController.java` 与 `r1docs/evidence/m3-1-d/tests/TvSessionControlSelfTest.java`（classpath `04-build-scripts/device/javacp/orgjson.jar`），`java TvSessionControlSelfTest`。
- 结果：**`M3-1-D R1 session control self-test: passed=118 failed=0`**（2026-12-23 收尾复验结果一致；证据 `r1docs/evidence/m3-1-d/logs/session_control_selftest.txt`）。
- 覆盖：协议字段/音频格式校验、连接未 READY 不发送、合法 wakeup 精确字段、session.ready 匹配与不匹配/连接不匹配/格式非法、重复 wakeup 同会话重发、重复 session.ready、TV error（匹配/不匹配/无 session_id）、发送返回失败与异常、断开/重连不恢复、连接替换、旧清理隔离、服务停止幂等、session_id 失效跳过、多会话隔离。

### 3.2 完整构建链（`04-build-scripts/device/build_rel_V205.sh`）

环境：Windows / JDK 17.0.10（`JAVA_HOME=F:/Java`）/ Python 3.11（`PY=python`、`PYTHONIOENCODING=utf-8`）；命令 `bash 04-build-scripts/device/build_rel_V205.sh`；`build_check.sh` 全就绪。

| 项目 | 结果 |
|---|---|
| javac | `rc=0`，0 error；185 classes；关键 class 自检 OK |
| R8 | `rc=0`；`v22out/classes.dex` 1,073,844 B，`method_ids=4,621`，`class_defs=393`，`field_ids=1,588`，`string_ids=7,940` |
| baksmali / Smali 合并 | smali 393 文件；`v22_merged.dex` 7,121,452 B，`method_ids=45,985 / 65,536`，`class_defs=5,698`；原有 Hook/门禁/符号自检全部 `OK` |
| API 22 兼容检查 | R8 输出 `Ljava/util/function` 0、`Ljava/lang/invoke` 0、`Ljava/time/` 0、`Ljava/util/Optional` 0；合并 dex `Ljava/util/function` 0、`Ljava/time/` 0、`Ljava/util/Optional` 0；`Ljava/lang/invoke` 3 处，与原厂 `Unisound.apk classes.dex` 原始 3 处一致 |
| 新类存在性 | R8 与合并 dex 中 `TvSessionController`、`TvSessionProtocol`、`TvSessionController$Transport/$LogSink/$Clock/$SessionIdFactory/$State/$ActiveSession`、`TvLinkWs`/`$Client`、`TvAutoConnector`、`TvConfig`、`XzBootstrap` 均存在；Smali 产物存在 |
| Janus 构建与验签 | `dex=7,121,452 B`、`so=312,804 B`、`prefix=7,434,256 B`；`MANIFEST` 条目摘要 `ok=131 bad=0`；`CERT.SF sha-256-digest-manifest: OK`；`CERT.RSA(PKCS#7) 验签: OK`；**判定 PASS** |
| 最终 APK | `XiaoZhi_Unisound_V2.0.5.apk`（`04-build-scripts/device/`）；32,370,643 B；SHA-256 `fc8d8baeef3531aafeb0447b67ff33e0295e51c70cd0db359c3ac77c98707888`；`head8=dex\n035\0`；首次 PK 偏移 7,434,256；前缀内 ELF=1 |
| 原厂完整性 | 原厂 134 个 ZIP 条目顺序/名称/CRC/压缩大小/原始大小/内容逐字节一致（`metadata_diff=0`、`content_mismatch=0`）；`AndroidManifest.xml`、`resources.arsc`、`META-INF/MANIFEST.MF`、`CERT.SF`、`CERT.RSA` 逐字节一致；`Unisound.apk` SHA-256 仍为 `a0548242414666d27df9b099e85ab69697cc5c1599f019ce34dd2460f8841bd7` |
| 源码树版本 | 构建后 `XzBootstrap.VERSION` 已还原为 `1.3.329`，`_VERSION_dev.bak` 已清除 |

证据：`r1docs/evidence/m3-1-d/logs/build_check.txt`、`build_rel_V205_console.txt`、`dex_check.txt`、`apk_integrity_check.txt`。

> 说明：首次构建在 Janus 验签输出阶段因 Python 控制台 GBK 无法打印 `⇒` 字符而退出（Janus 已打印 PASS），使用 `PYTHONIOENCODING=utf-8` 重跑后完整 `rc=0`；2026-12-23 阶段二收尾再次执行完整构建链，结果与上述数据一致（APK 大小/SHA-256 相同），Janus PASS、原厂 134 条目/Manifest/resources/签名逐字节一致。宿主自测与完整构建通过不等于真机通过。

---

## 4. 任务 §5.6 R1 端测试项对照

| # | 测试项 | 结果 | 证据 / 说明 |
|---|---|---|---|
| 1 | TV 未连接时发生原厂唤醒 | **宿主自测 PASS；真机未执行** | `TvSessionControlSelfTest.testLinkNotReady`；不发送、不缓存、状态保持 IDLE；原厂链路未修改（静态） |
| 2 | TV 已连接 READY 时发生原厂唤醒 | **宿主自测 PASS；真机未执行** | `testValidWakeupAndReady` |
| 3 | `wakeup` 消息正常发送 | **宿主自测 PASS；真机未执行** | 校验 `type/session_id/wakeup_word/timestamp` 精确字段与仅 4 字段 |
| 4 | `session.ready` 正常接收 | **宿主自测 PASS；真机未执行** | `testValidWakeupAndReady`；校验 `audio_format` 进入 `READY` |
| 5 | `session_id` 匹配与不匹配 | **宿主自测 PASS；真机未执行** | `testSessionReadyMismatchAndInvalid`；不匹配/连接不匹配/格式非法均忽略 |
| 6 | 重复 `session.ready` | **宿主自测 PASS；真机未执行** | `testDuplicateWakeup`（`reason=duplicate_ready`，状态不变） |
| 7 | 旧会话消息到达 | **宿主自测 PASS；真机未执行** | `testDisconnectAndReconnect`、`testStaleCleanupIsolation`、`testMultipleSessionsIsolation` |
| 8 | 原厂 A4 开麦流程正常 | **静态检查 PASS；真机未执行** | `WakeupBridge.java` / `UscTap.java` / `SessionController.java` diff=0，`uni_smali` diff 为空；无 R1 真机无法执行开麦真机验证 |
| 9 | 原厂唤醒和 Java WakeupBridge 通知没有互相干扰 | **静态检查 PASS；真机未执行** | `XzBootstrap` 在既有 `SessionController.onWakeup` 之后独立调用 `tvSession.onWakeupEvent` 并 try/catch 隔离；两条链路无共享状态 |
| 10 | WebSocket 断开后的会话失效 | **宿主自测 PASS；真机未执行** | `testDisconnectAndReconnect`、`testClosingEndsSession`；`connection_closed` / `link_closing` |
| 11 | 自动重连后不恢复旧会话 | **宿主自测 PASS；真机未执行** | `testDisconnectAndReconnect`、`testReadyDoesNotRestore`；新连接 READY 仅连接就绪 |
| 12 | 连续多次唤醒时会话隔离正确 | **宿主自测 PASS；真机未执行** | `testMultipleSessionsIsolation`、`testConnectionReplaced`、`testSessionIdRetiredSkip` |

---

## 5. Android API 24/25 与 R1 API 22 兼容性

- R1 真机目标为 Android 5.1.1 / API 22，新增代码仅使用 Java 8 语言子集与 API 1+ 能力：`org.json.JSONObject`（原厂/Android 内置）、`java.util.UUID`、`LinkedHashSet`、`Character.isISOControl/isWhitespace`、`System.currentTimeMillis`；未使用 lambda、`java.util.function`、`java.time`、`Optional` 或 API 23+ 方法。
- R8 与合并 dex 检查：`java/util/function=0`、`java/time/=0`、`Optional=0`；合并 dex `java/lang/invoke=3` 与原厂基线一致；未新增依赖或修改 `keep_v23.pro`。
- 未修改 TV 端 `minSdk=24` / `targetSdk=34`；TV 阶段一 API 24/25 兼容说明不变。
- **R1 API 22 真机运行未验证**（当前无 R1 真机）。

---

## 6. 未执行的真机测试清单（历史记录：2026-12-23 阶段三已全部执行，结果见 §9）

> **2026-12-23 更新**：R1 真机可用后已按任务书第六章执行，本清单所有项目均由 §9 逐项结果关闭（PASS，除 §9 标注的 2 个失败注入分支未真机构造）；下表保留作为历史记录。

### 6.1 正常唤醒与会话建立（任务 §6.1，11 项）

| 场景 | 状态 |
|---|---|
| T1 正常开机，通信服务自动启动 | **未执行** |
| R1 正常开机，自动发现 TV | **未执行** |
| WebSocket 连接进入 READY | **未执行** |
| 此时没有活动语音会话 | **未执行** |
| 真实唤醒方式唤醒 R1 | **未执行** |
| R1 原厂唤醒流程正常触发（含 A4 原厂开麦） | **未执行** |
| R1 发送 `wakeup` | **未执行** |
| TV 收到 `wakeup` 并建立会话 | **未执行** |
| TV 返回匹配的 `session.ready` | **未执行** |
| R1 与 TV 会话状态一致 | **未执行** |
| 不自动启动额外录音、ASR 或 PCM 传输（原厂开麦本身除外） | **未执行** |

### 6.2 多次唤醒与会话隔离（任务 §6.2）

| 场景 | 状态 |
|---|---|
| 一次正常唤醒和会话建立 | **未执行** |
| 会话结束后再次唤醒 | **未执行** |
| 连续两次唤醒 | **未执行** |
| 会话尚未建立完成时再次唤醒 | **未执行** |
| 旧 `session.ready` 延迟到达 | **未执行** |
| 会话结束后旧消息再次到达 | **未执行** |
| 旧会话不污染新会话 | **未执行** |

### 6.3 连接异常与会话清理（任务 §6.3）

| 场景 | 状态 |
|---|---|
| 会话建立过程中断开 WebSocket | **未执行** |
| 会话 READY 后断开 WebSocket | **未执行** |
| TV 重启 | **未执行** |
| R1 进程重启 | **未执行** |
| R1 重新自动连接后再次唤醒 | **未执行** |
| 旧会话全部失效、新连接不继承旧 `session_id` | **未执行** |
| 不出现旧会话 READY、不重复启动原厂开麦 | **未执行** |

### 6.4 日志与证据（任务 §6.4）及阶段二原文 12 项

| 项目 | 状态 |
|---|---|
| 两端可关联日志（连接身份、设备 ID、wakeup 事件、`session_id`、状态转换、`session.ready` 收发、失败/超时/清理原因） | **未执行**（仅宿主机日志与代码日志字段已实现） |
| 阶段二 §5.6 第 1～12 项的真机部分（TV 未连接/READY 唤醒、wakeup 发送、`session.ready` 匹配、A4 开麦回归、WakeupBridge 与 A4 互不干扰、断开/重连/多次唤醒隔离） | **未执行** |

### 6.5 OpusCodec 既有问题对真机测试的影响边界

- M3-1-B 已发现 R1 `OpusCodec` native 初始化失败导致 `SessionController.pacedFlushLoop` 出现 NPE / `pending-flush` 线程异常；本阶段**未修复、未绕过、未伪造初始化成功、未删除 OpusCodec、未修改音频编码链路**。
- 本阶段只实现会话控制，不传输 PCM；后续真机测试需区分“会话控制结果”（wakeup/session.ready 状态与日志）与“音频链路结果”（OpusCodec/AudioCapture 既有异常），不得把未完成的 PCM 传输描述为音频会话完整可用。
- 在进入依赖完整音频会话的阶段前，必须单独处理 OpusCodec 问题。

---

## 7. 遗留问题与风险

1. **OpusCodec native 初始化失败（既有独立问题，未处理）**：`cn.workbuddy.r1client` 未安装 / `files/libr1opus.so` dlopen 失败 → `opus init failed`；debug 唤醒后 `SessionController.pacedFlushLoop` 调 `OpusCodec.encode` 抛 NPE（进程存活）。本阶段未改 `OpusCodec`/`SessionController`/`libr1opus.so`。
2. **R1 偶发系统失联观察项（M3-1-C 遗留）**：双端同时重启后曾出现一次 R1 adb/WS 失联、ping 正常，原因未确认；阶段三真机期间未出现整体失联复现（新增原厂 `WindowsService` 自杀进程观察，见 §9.5）。
3. **R1 WebConsole `op=tvws` 安全边界**：WebConsole 无鉴权，镜像端口/反代可能对局域网开放；正式发布前必须关闭或移除 `op=tvws`；本阶段未改变该入口安全模型，仅 `status` 输出追加会话状态并保持 `connect/disconnect/shutdown` 经 `TvAutoConnector` 转发。
4. ~~**真机验证缺口**~~（历史记录；2026-12-23 阶段三已执行并通过，见 §9）：当时无 R1 真机，阶段二所有真机交互与阶段三双端联调未执行；M3-1-D 未验收。
5. **两项协议行为已正式冻结**：唤醒时 TV 未连接/WS 未 READY 不发送、不缓存、不补发；活动会话期间再次原厂唤醒复用同 `session_id` 幂等重发（TV 幂等重发 `session.ready`，不同 ID 返回 `SESSION_BUSY`）。不再是待评审事项；R1 现有实现符合，收尾未修改 R1 代码。
6. **时间边界**：按协议 §5.6.5 未设置独立会话建立超时与 `wakeup` 时间戳 TTL；若 `session.ready` 迟迟不到，会话将停留在 `ESTABLISHING` 直到连接断开或后续事件，这是当前协议约定；引入异步建立超时须另行设计。WebSocket 5 秒应用层握手超时仅约束连接握手，不是会话建立超时。
7. **设备配对/认证未确定**：自动发现与 `hello`/`hello.ack` 仍不等同于可信认证。
8. **TV 阶段一实现差异已关闭**：TV `wakeup_word` ISO 控制字符校验已补齐并通过 JVM 测试（TV 145 套件/1998 用例）；R1 发送侧原本已校验，两端规则一致。
9. ~~**阶段三禁止提前开始**~~（历史记录；2026-12-23 阶段三已执行，见 §9）：当时未执行真实设备测试，未安装新 APK 到 R1，未重启设备，未修改设备配置/文件。

---

## 8. 最终报告（A～E）（阶段二收尾时点快照）

> **说明（2026-12-23 更新）**：本节 A～E 为阶段二收尾（尚无真机）时的快照，其中“真机未执行/NOT TESTED/未验收”状态已由 §9 阶段三双端真机联调结果关闭与更新；最终结论以 §9.6 与 TV 仓库 `docs/M3_1_D_TV_Implementation_Report.md` §10 为准。

### A. TV 端

- TV 端阶段一**已完成**（`R1VoiceSessionState`、`R1SessionControlProcessor`、`R1AudioSessionManager`、`R1WebSocketServer`、`AppContainer`）；本次收尾仅补齐 `wakeup_word` 1～128 字符/ISO 控制字符校验及 JVM 测试，详见 TV `docs/M3_1_D_TV_Implementation_Report.md` §1.6/§4。
- TV 端已实现：握手 READY 后接收 `wakeup`、字段校验（含 `wakeup_word` 控制字符）、活动会话唯一、`session.ready` 发送、`SESSION_BUSY`、失效历史（最近 256）、连接断开/替换/服务停止清理、旧会话消息隔离；本次 clean 验证 145 套件 / 1998 用例通过、assembleDebug 成功、lint 0 errors/2 warnings（TV 报告 §4）。
- 本次同步 TV 项目状态/任务书/通信设计实现状态说明，记录两项规则正式冻结、R1 阶段二完成（代码/测试/文档）、无真机、阶段三未开始、M3-1-D 未验收。

### B. R1 端

- **阶段二完成（代码/测试/文档）**：新增 `TvSessionProtocol.java`、`TvSessionController.java`；修改 `TvLinkWs.java`、`XzBootstrap.java`；收尾核对符合两项冻结规则，未再修改 R1 代码；未改原厂唤醒/开麦/音频/编解码/播放/Smali。
- WakeupBridge 接入：`XzBootstrap` 的 `WakeupBridge.OnWakeup` 回调先走既有 `SessionController.onWakeup`，再独立调用 `tvSession.onWakeupEvent(word)`，异常隔离；`WakeupBridge` 本体未改。
- `wakeup` 发送：仅 `TvLinkWs.State.READY` 时发送正式 4 字段消息；`session_id = session-<UUID>`；未连接不缓存；重复唤醒同 `session_id` 幂等重发。
- `session.ready` 接收：`TvLinkWs` 在 READY 后路由给 `TvSessionController`，校验 `session_id`、连接身份、`audio_format`（`pcm_s16le/16000/1/60`）；仅匹配当前 `ESTABLISHING` 会话进入 READY；不启动录音/开麦/PCM/ASR。
- 原厂 A4 开麦流程验证：静态确认 `UscTap.java`、`WakeupBridge.java`、`SessionController.java`、`uni_smali/`（A4 Hook）无修改；**真机开麦回归未执行**。
- 会话隔离：连接身份绑定、`session_id` 失效历史、旧 ready/error/清理忽略、重连不恢复、服务停止幂等；宿主自测覆盖。
- R8 / DEX / Smali 合并 / Janus 验签 / APK 完整性：见 §3.2（收尾复验 rc=0，Janus PASS，原厂 134 条目与 Manifest/resources/签名逐字节未变，APK 32,370,643 B / SHA-256 `fc8d8bae...787888`）。

### C. 双端真机测试（当前暂无 R1 真机，全部未执行）

| 场景 | 实际结果 | 日志证据 | 结论 |
|---|---|---|---|
| §6.1 正常唤醒与会话建立（11 项） | 未执行 | 无真机日志（仅宿主自测） | **NOT TESTED** |
| §6.2 多次唤醒与会话隔离 | 未执行 | 无真机日志 | **NOT TESTED** |
| §6.3 连接异常与会话清理 | 未执行 | 无真机日志 | **NOT TESTED** |
| §6.4 两端可关联日志与证据 | 未执行 | 无真机日志 | **NOT TESTED** |
| 阶段二 §5.6 R1 真机项（TV 未连接/READY 唤醒、wakeup/session.ready、A4 开麦回归、断开重连、多次唤醒） | 未执行 | 仅宿主自测与静态检查 | **NOT TESTED** |
| TV 端 T1 真机测试（阶段一遗留） | 未执行 | 无 T1 真机日志（本阶段未使用 T1） | **NOT TESTED** |

### D. 遗留问题

- OpusCodec native 初始化失败问题（既有、未修复/未绕过）。
- R1 偶发系统失联观察项（M3-1-C 遗留，未复测）。
- WebConsole `op=tvws` 调试入口发布前关闭/移除。
- 所有真机测试未覆盖（上述 §6 / §C）。
- 时间边界按协议保持：无 `wakeup` 时间戳 TTL、无独立会话建立超时；WebSocket 5 秒应用层握手超时不是会话建立超时；R1 第一版不实现主动结束会话/不新增 `session.sleep`。
- 两项协议行为已正式冻结，TV `wakeup_word` 校验缺口已关闭（见 §7 第 5/8 项）。
- 设备配对/认证未定。

### E. 最终结论

- **M3-1-D 会话控制功能**：TV 阶段一已完成（含 `wakeup_word` 校验补齐），R1 阶段二完成（代码/测试/文档）；JVM/宿主自测与构建通过；**未完成双端真机验证，不能标记 M3-1-D 验收通过**。
- **原厂唤醒流程**：R1 代码保持 `WakeupBridge`、`UscTap`（A4）与原厂 `SessionController` 未修改，静态检查通过；**原厂唤醒与开麦真机回归未执行，状态为未验证**。
- **完整音频链路**：本阶段未实施 PCM 上传、VAD、ASR、`audio.play`、TTS；OpusCodec 既有问题未解决，音频链路尚未完整可用。
- **下一步**：待 R1 真机可用后按任务书阶段三执行 T1（API 25）↔ R1（API 22）真实设备联调（正常唤醒/多会话隔离/连接异常清理/日志证据）；阶段三未开始，M3-1-D 未验收、M3-1 整体未完成，M5 冻结不变。


---

## 9. 阶段三双端真机联调（2026-12-23）

### 9.1 环境与安装

- **T1**：`q201`，`192.168.1.101:5555`，Android 7.1.2 / API 25，`device_id=tv-2b6936e9-3ac1-40cf-a589-f8cafef6e03e`；安装 `tv-debug.apk` 12,403,214 B / SHA-256 `c375b6f57031dcb060fd8fe79d4646aed65beb3d59ec908193087925d26f91c8`（`adb install -r` → Success，`flags` 保持 `SYSTEM … UPDATED_SYSTEM_APP`；该 TV 构建含真机阶段修复的 `wakeup_timestamp` 日志模板缺陷）。
- **R1**：`rk322x_echo`，`192.168.1.106:5555`，Android 5.1.1 / API 22，`device_id=r1-df03afa1-1444-4d2f-8599-e3bff002a7e1`；`adb push /data/local/tmp/XiaoZhi_Unisound_V2.0.5.apk` + `sh -c 'pm install -r …'` → `Success`，`codePath=/data/app/com.phicomm.speaker.device-2`，lastUpdateTime 2026-12-23 13:01:38；APK 32,370,643 B / SHA-256 `fc8d8baeef3531aafeb0447b67ff33e0295e51c70cd0db359c3ac77c98707888`（阶段二产物，**R1 代码未修改**）；重启（13:02:27）后自启、`tv link init ok (M3-1-D, auto discovery/connect + session control started)`。
- **PC**：`192.168.1.105`；使用 `adb forward tcp:18088 tcp:8088` 访问 R1 回环 WebConsole（状态查询/触发调试唤醒 `op=wakeup`、断开/重连、重启应用）；PC 侧另有 TV 协议探针 `TvWsProbe.java` 与 R1 用 TV 桩 `r1_session_stub.py`。
- **证据**：TV 仓库 `docs/evidence/m3-1-d/device/`（双端原始日志、状态 JSON、探针/桩日志）及 `docs/evidence/m3-1-d/tests/`；本仓库副本 `r1docs/evidence/m3-1-d/device/`（63 个文件）。跨端关联以 `session_id` / `device_id` / 时间为准（两端 `connectionId`/`id` 为各自本地计数）。

### 9.2 真实唤醒方式说明

本阶段“真实唤醒”指**原厂唤醒引擎声学触发**，非调试入口：在 PC 用 edge-tts 生成“小讯小讯”音频（`/sdcard/xunxun.mp3`，14KB 级 mp3），通过 R1 WebConsole `op=play_local` 由 R1 扬声器播放（系统音乐流音量临时 100），原厂 USC 引擎识别唤醒词并投递 msgcenter 总线事件：

```text
R1CLIENT: [wakeup-bus] notifyMsg what=33554432 arg1=3 arg2=-1 val={"data":{"wakeupWord":"小智小智","wakeupType":1},"from":"unisound","key":"wakeup",...}
R1CLIENT: wakeup src=bus:小智小智 state=IDLE
R1CLIENT: wake ack cue played (260ms), mic echo dropped 0ms
R1CLIENT: AudioCapture started: 16000Hz/out-mono rawCh=1 src=VOICE_COMMUNICATION aec=false gain=16 ...
R1CLIENT: mic ACQUIRED (attempt=1) -> unisound KWS paused, session owns the mic
R1_TV_SESSION: module=tv_session stage=session event=establishing connectionId=2 session_id=session-bf5c66d3-... wakeup_word=小智小智 wakeup_timestamp=1798003219497
R1_TV_SESSION: module=tv_session stage=wakeup event=sent connectionId=2 session_id=session-bf5c66d3-... wakeup_word=小智小智 timestamp=1798003219497
T1 R1AudioSessionManager: module=r1_session stage=session event=establishing connectionId=10 session_id=session-bf5c66d3-... wakeup_word=小智小智 wakeup_timestamp=1798003219497
T1 R1AudioSessionManager: module=r1_session stage=session event=ready connectionId=10 session_id=session-bf5c66d3-... durationMs=9 resultCode=SESSION_READY_SENT
R1_TV_SESSION: module=tv_session stage=session event=ready connectionId=2 session_id=session-bf5c66d3-... durationMs=67 audio_format=pcm_s16le/16000Hz/1ch/60ms resultCode=SESSION_READY
SessionLog: usc enterASR issued (delay 400ms)
```

- 该路径完整经过 `WakeupBridge.OnWakeup` → `SessionController.onWakeup`（原厂）→ A4 `UscTap.onWakeup`（`usc enterASR issued`）与 `TvSessionController.onWakeupEvent`（TV 会话控制），证明二者互不干扰、不改变原厂唤醒/开麦时序；测试后音频文件已删除，系统音乐流音量恢复为 60。
- 局限：不是人工对设备发声；若需纯人工发声复核可另行安排，不改变会话控制结论。

### 9.3 任务 §6.1～§6.4 逐项结果

| 场景 | 实际结果 | 结论 |
|---|---|---|
| §6.1-1 T1 开机通信服务自启 | T1 13:12:28 重启 → 13:12:58 `AssistantBootReceiver` 收 `BOOT_COMPLETED`/`service_start_requested` → 13:12:59 UDP 52180/TCP 52181 server started | **PASS** |
| §6.1-2 R1 开机自动发现 TV | R1 重启 → round=1 `discover event=accepted`（`tv_ip=192.168.1.101 ws_port=52181`）→ `connect event=ready attempt=1` | **PASS** |
| §6.1-3 WebSocket 连接 READY | R1 `stage=state event=READY id=1`，T1 `handshake event=completed connectionId=1`（另 13:02 安装后连接 id=1 / connectionId=2） | **PASS** |
| §6.1-4 此时无活动会话 | R1 `tvws status`：`linkState=READY`、`session: state=IDLE retiredSessionIds=0`；T1 `connection event=opened … activeSessionId=-`，无 `r1_session stage=session` | **PASS** |
| §6.1-5 真实唤醒 R1 | 见 §9.2（原厂引擎声学唤醒，`wakeup src=bus:小智小智`） | **PASS** |
| §6.1-6 原厂唤醒流程正常触发 | `wake ack cue played`、`AudioCapture started`、`mic ACQUIRED (attempt=1)`、`usc enterASR issued (delay 400ms)`、`handshake done -> LISTENING`；未因会话控制重复开麦 | **PASS** |
| §6.1-7 R1 发送 `wakeup` | `R1_TV_WS stage=session event=sent id=2 len=124`；`R1_TV_SESSION stage=wakeup event=sent … session_id=session-bf5c66d3-… wakeup_word=小智小智 timestamp=1798003219497`；T1 收到并 `establishing` | **PASS** |
| §6.1-8 TV 收到 `wakeup` 建会话 | T1 `r1_session stage=session event=establishing … session-bf5c66d3-…` → `event=ready durationMs=9 resultCode=SESSION_READY_SENT` | **PASS** |
| §6.1-9 TV 返回匹配 `session.ready` | R1 `stage=message event=received … {"type":"session.ready","session_id":"session-bf5c66d3-…","audio_format":{…}}` → `session_ready_received` → `stage=session event=ready durationMs=67` | **PASS** |
| §6.1-10 两端状态一致 | 两端 `session_id=session-bf5c66d3-b0ba-42ae-b799-fd7a369a3b16`、均 `READY`（`audio_format=pcm_s16le/16000Hz/1ch/60ms`） | **PASS** |
| §6.1-11 不自动启动额外录音/ASR/PCM | READY 后无 `AudioCapture`/`enterASR`/会话；会话控制代码不启动录音/ASR/PCM；R1 未发送二进制帧，T1 无二进制接收；声学唤醒中的 `AudioCapture`/`enterASR` 为原厂链路既有行为 | **PASS** |
| §6.2-1 一次正常唤醒建会话 | 同 §6.1（另调试唤醒 `session-867d3282-…` 两端 READY） | **PASS** |
| §6.2-2 会话结束后再次唤醒 | `op=tvws disconnect` 清理（`link_closing`/`connection_closed`）→ `connect` 重连 READY（`session: ENDED`）→ 再唤醒新建 `session-4a37fe32-…` READY | **PASS** |
| §6.2-3 连续两次唤醒 | 同 `session_id` 重发：R1 `duplicate action=resend_wakeup state=READY`，T1 `duplicate … action=session_ready_resent`，R1 二次 ready `ignored reason=duplicate_ready`；不新建第二会话 | **PASS** |
| §6.2-4 建立中再次唤醒 | T1 临时 `iptables DROP tcp 52181` 使 R1 停在 `ESTABLISHING`（`readyAt=0`）再次唤醒：R1 `duplicate action=resend_wakeup state=ESTABLISHING`；解除后 T1 建会话并重发 ready，R1 首条 ready → READY、次条 `duplicate_ready` 忽略 | **PASS** |
| §6.2-5 旧 `session.ready` 延迟到达 | R1 桩：会话 READY 后服务端断链，重连后下发旧 ready → `session_ready event=ignored reason=stale_session_id`；旧 error → `event=ignored reason=no_active_session`；新唤醒新会话 `session-34cbd779-…` 正常 READY | **PASS** |
| §6.2-6 会话结束后旧消息到达 | T1 探针：s1 结束后重连，旧 `wakeup s1` 丢弃 `stale_session_id`、旧 `audio.playback.done s1` 丢弃且连接保持；新会话 s2 建立后旧 s1 消息仍丢弃 | **PASS** |
| §6.2-7 旧会话不污染新会话 | 断连/重连/重启/替换后新会话均为新 `session_id`，旧失效 ID 不可复用，旧 ready/error/消息均忽略 | **PASS** |
| §6.3-1 建立过程中断开 WebSocket | R1 `state=ESTABLISHING readyAt=0` 时 `disconnect` → `cleanup event=session_ended reason=link_closing wasReady=false`；恢复并重连 READY 后 `session: ENDED`；新唤醒 `session-073a88b3-…` READY | **PASS** |
| §6.3-2 READY 后断开 WebSocket | 两端清理（R1 `link_closing wasReady=true`，T1 `connection_closed wasReady=true`、旧 `session_id` 进失效历史）；重连 READY 不恢复旧会话 | **PASS** |
| §6.3-3 TV 重启 | 活动会话 `session-073a88b3-…` 时 T1 重启：R1 13:12:51 pong 超时（1006）→ `cleanup reason=connection_closed wasReady=true` → 退避 → 13:13:02 自动重连 READY（attempt=7）；T1 自启后 `activeSessionId=-`；唤醒新建 `session-fab986cf-…` READY | **PASS** |
| §6.3-4 R1 进程重启 | (a) `op=restart_app`：约 8s 后自动发现/连接 READY（新进程），`session: IDLE`；(b) R1 整机重启（活动会话 `session-c61e18cf-…`）：T1 新连接替换时 `cleanup reason=connection_replaced wasReady=true`，新连接 `activeSessionId=-`；R1 新进程 READY、`session: IDLE`；(c) 原厂 `WindowsService` 自杀导致进程重启两次，第二次 AMS 自动拉起后自动重连 READY、`session: IDLE`（见 §9.5） | **PASS** |
| §6.3-5 重连后再次唤醒 | 各次重连/重启后首次唤醒均新建独立会话（`session-a9672aaf-…`、`session-4a37…`、`session-073a…`、`session-fab9…`）且 READY | **PASS** |
| §6.3-6 旧会话失效/不继承旧 ID | T1 断链/替换/停止均 retire 旧 ID；探针重放旧 wakeup 被 `stale_session_id` 丢弃；R1 重连后不沿用旧 session_id | **PASS** |
| §6.3-7 不出现旧会话 READY / 不重复原厂开麦 | 重连后 R1 `session: ENDED/IDLE`；每次真实唤醒仅一次 `AudioCapture started`/`usc enterASR issued`；断链/重连/会话控制不调用录音/开麦 | **PASS** |
| §6.3-8 TV 服务停止/重启清理（补充） | T1 `STOP_SERVICE`：T1 `session_ended reason=server_stopped wasReady=true`、服务器停止；R1 `cleanup reason=connection_closed wasReady=true`、`state=DISCONNECTED`；`START_SERVICE` 后 6s R1 自动重连 READY、`session: ENDED`（不恢复） | **PASS** |
| §6.4 日志与证据 | 两端日志均含连接身份、`device_id`、wakeup、`session_id`、状态转换、`session.ready` 收发、失败/清理原因；无 PCM/敏感数据；日志可跨端按 `session_id`/`device_id`/时间关联 | **PASS** |

### 9.4 阶段二 §5.6 R1 端 12 项真机结果

| # | 测试项 | 真机结果 | 证据（TV 仓库 `docs/evidence/m3-1-d/device/`） | 结论 |
|---|---|---|---|---|
| 1 | TV 未连接时发生原厂唤醒 | 真实声学唤醒在断连状态：`wakeup src=bus:小智小智` → `stage=wakeup event=not_sent reason=link_not_ready state=ENDED connectionId=2`；原厂 `wake ack cue played`/`AudioCapture started`/`mic ACQUIRED` 照常；重连后不补发（无 wakeup/session 日志） | `41_5_6_1_tv_not_connected_wakeup.txt`、`41b_no_replay_after_reconnect.txt`、`41b_status_after_reconnect.json` | **PASS** |
| 2 | TV 已连接 READY 时发生原厂唤醒 | 真实声学唤醒：`wakeup event=sent` → `session.ready` → `stage=session event=ready durationMs=67`（调试唤醒 `durationMs=151`） | `40_*`、`40b_*`、`40c_acoustic_sessionlog_excerpt.txt` | **PASS** |
| 3 | `wakeup` 消息正常发送 | 仅 4 字段，`session_id=session-<UUID>`、`wakeup_word=小智小智`、`timestamp` 毫秒；`len=124`；TV 收到同值；发送失败分支未真机构造（宿主自测 `testWakeupSendFailure` 类覆盖） | `21_*`、`22_*`、`40*` | **PASS**（失败分支：宿主自测） |
| 4 | `session.ready` 正常接收 | `session_ready_received` → `stage=session event=ready … audio_format=pcm_s16le/16000Hz/1ch/60ms resultCode=SESSION_READY` | `21_*`、`40*` | **PASS** |
| 5 | `session_id` 匹配与不匹配 | 桩错 ID ready → `ignored reason=session_id_mismatch`（仍 `ESTABLISHING`）；错 `sample_rate=8000` → `invalid connectionId=10 reason=invalid_sample_rate`（仍 `ESTABLISHING`）；正确 ready → READY；真实双端匹配一致 | `42_5_6_r1_stub_edges_r1log.txt`、`42_stub_edges.log`、`40*` | **PASS** |
| 6 | 重复 `session.ready` | 真机连续唤醒与桩重复 ready：`session_ready event=ignored reason=duplicate_ready`，状态不变 | `22_*`、`42_*`、`43_*` | **PASS** |
| 7 | 旧会话消息到达 | 桩 `stale_ready`：旧 ready `ignored reason=stale_session_id`、旧 error `ignored reason=no_active_session`；新唤醒新会话 READY | `43_5_6_r1_stub_stale_r1log.txt`、`43_stub_stale.log` | **PASS** |
| 8 | 原厂 A4 开麦流程正常 | SessionLog 13:20:19.811 `usc enterASR issued (delay 400ms)`；`wake ack cue played`/`AudioCapture started`/`mic ACQUIRED`/`handshake done -> LISTENING`；A4 `UscTap`/`SessionController`/Smali diff=0 | `40b_*`、`40c_acoustic_sessionlog_excerpt.txt` | **PASS** |
| 9 | 原厂唤醒与 WakeupBridge 通知互不干扰 | 同一次总线事件：`WakeupBridge [wakeup-bus] notifyMsg … key=wakeup` → `SessionController.onWakeup`（原厂流程）与 `TvSessionController.onWakeupEvent`（TV 会话）均完成；原厂 xiaozhi 会话与 TV 会话状态各自独立 | `40_*`、`40b_*`、`40c_*` | **PASS** |
| 10 | WebSocket 断开后的会话失效 | 断连/T1 停止/TV 重启/桩关闭：`cleanup event=session_ended reason=link_closing/connection_closed wasReady=true/false`，`session: ENDED`，旧 ID 进失效历史 | `12_*`、`25_*`、`26_*`、`27_*`、`41_*`、`43_*` | **PASS** |
| 11 | 自动重连后不恢复旧会话 | 重连 `state=READY` 但 `session: ENDED/IDLE`；不自动发 wakeup、不恢复旧 session_id | `20_*`、`23_*`、`26_*`、`27b_*`、`28_*`、`41b_*` | **PASS** |
| 12 | 连续多次唤醒时会话隔离正确 | 重复唤醒复用同 `session_id`；建立中重复（`state=ESTABLISHING`）；TV error 失败后新唤醒新 `session_id`（`session-60b56f67-…`）READY；跨连接 `retiredSessionIds` 递增、旧 ID 不复用 | `22_*`、`24_*`、`42_*`、`23_*` | **PASS** |

### 9.5 遗留与观察（阶段三新增）

- **OpusCodec 既有问题（未修复/未绕过）**：真机启动日志仍见 `mirror so -> /data/local/tmp failed … EACCES`、`r1client not installed`、`opus init failed` / `UnsatisfiedLinkError: No implementation found for long cn.workbuddy.r1client.OpusCodec.nativeEncoderCreate`；`r1client.log` 13:18:40 `so load FAIL … couldn't map "/data/data/com.phicomm.speaker.device/files/libr1opus.so"`、`opus init FAILED`。本阶段未依赖 Opus；声学唤醒会话中 `pending-flush` NPE 未出现（`flush pending: empty`）。进入依赖完整音频会话阶段前须单独解决。
- **原厂 `WindowsService` 自杀进程观察（新增）**：测试期间 R1 应用进程两次自行结束：13:14:51（`I/Process (1881): Sending signal. PID: 1881 SIG: 9` → `ActivityManagerService: Process com.phicomm.speaker.device (pid 1881) has died` → `Service crashed 2 times, stopping: …/WindowsService`，未自动拉起，后通过 R1 重启恢复）与 13:24:22（同样 SIGKILL，但 AMS `Scheduling restart of crashed service …/WindowsService in 1000ms` → 13:24:23 拉起 pid 1856 → 13:24:25 自动发现连接 READY、`session: IDLE`）。根因定位：原厂 `uni_smali/com/phicomm/speaker/device/ui/service/WindowsService.smali` 的 `onUnbind` 调 `stopSelf()`、`onDestroy` 无条件 `Process.killProcess(myPid())`；属原厂应用行为（非 M3-1-D 修改范围，未改动），触发 unbind 的来源未确认（一次在 `op=restart_app` 启动 MainActivity 后约 5 分钟，一次在声学唤醒/播放与桩测试后），列为观察项。
- **TV 日志模板缺陷（已修复）**：`R1AudioSessionManager` `wakeup_timestamp=$session.wakeupTimestampMs` 被 Kotlin 解析为对象字符串 + 字面量；真机发现后改为 `${session.wakeupTimestampMs}`，TV 重建/安装/重启后复测通过（TV 报告 §1.7/§10）。
- **未真机构造项**：TV `session.ready` 发送失败注入（JVM 覆盖）；R1 `wakeup` 发送失败注入（宿主自测覆盖）。
- 仍开放：WebConsole `op=tvws` 发布前关闭/移除；配对认证待决策；R1 Wi-Fi 关闭/恢复与路由器重启未执行；S5 失联观察项（本次未复现整体失联，但新增上述 WindowsService 观察）。

### 9.6 最终报告（B～E）

#### B. R1 端

- **修改文件清单**：阶段二新增 `TvSessionProtocol.java`、`TvSessionController.java`，修改 `TvLinkWs.java`、`XzBootstrap.java`、`WebConsole.java`（注释/状态输出）；阶段三 **未修改任何 R1 源码/Smali/构建脚本/资源**；真机安装产物即阶段二 APK（32,370,643 B / SHA-256 `fc8d8bae...787888`）。
- **`WakeupBridge` 接入方式**：`WakeupBridge` 本体未改；`XzBootstrap.buildPipeline()` 的 `WakeupBridge.OnWakeup`（`VoicePower.isOff()` 拦截后）先调既有 `SessionController.onWakeup(word)`，再独立 try/catch 调 `tvSession.onWakeupEvent(word)`；真机声学唤醒同时驱动两条链路。
- **`wakeup` 发送实现**：仅 `TvLinkWs.State.READY` 时发送正式 4 字段 `wakeup`；`session_id=session-<UUID>`；未连接/未 READY 不发送不缓存不补发（真机 `event=not_sent reason=link_not_ready`，重连后无补发）；活动会话重复唤醒复用 `session_id` 重发（真机 `duplicate action=resend_wakeup state=READY/ESTABLISHING`）；发送失败清理为 FAILED（宿主自测覆盖）。
- **`session.ready` 接收实现**：`TvLinkWs` 仅在连接 READY 后路由 `session.ready`/`error`；校验 `session_id`/`audio_format`/连接身份/当前 `ESTABLISHING`；真机桩验证错 ID、错采样率忽略，正确 ready 进入 READY，重复忽略，旧会话 ready/error 忽略，匹配 error 置 `FAILED(errorCode=INTERNAL_ERROR)` 后可新唤醒恢复。
- **原厂 A4 开麦流程验证**：真机声学唤醒 SessionLog `usc enterASR issued (delay 400ms)`（A4 延迟 400ms 调 `enterASR`），原厂 `wake ack cue`/`AudioCapture`/`mic ACQUIRED`/`handshake done -> LISTENING` 正常；会话控制不调用 `enterASR`、不启动 `AudioCapture`；原厂文件（`WakeupBridge.java`/`UscTap.java`/`SessionController.java`/`AudioCapture.java`/`OpusCodec.java`/`TtsPlayer.java`/`uni_smali/`）未修改（静态 diff=0）。
- **会话隔离机制**：连接身份绑定 + `session_id` 失效历史（最近 256）+ 状态机（IDLE/ESTABLISHING/READY/ENDED/FAILED）；断开/替换/错误/失败清理只作用于绑定会话，旧连接/旧会话消息忽略，重连不恢复，服务停止幂等；真机覆盖 §9.3/§9.4。
- **R8 / DEX / Smali 合并 / Janus 验签 / APK 完整性**：沿用阶段二结果（`build_rel_V205.sh` rc=0；R8 `method_ids=4,621`/`class_defs=393`；合并 dex 7,121,452 B、`method_ids=45,985`、`class_defs=5,698`；API 22 检查 `java/util/function=0`、`java/time/=0`、`Optional=0`、`java/lang/invoke=3` 与原厂一致；Janus `verify_v1` PASS；原厂 134 条目/Manifest/resources/签名逐字节一致；APK 32,370,643 B / SHA-256 `fc8d8bae...787888`）。本次真机安装后 `pm path` 为 `/data/app/com.phicomm.speaker.device-2/base.apk`。

#### C. 双端真机测试

逐项场景、实际结果、日志证据与 PASS/FAIL 见 §9.3（任务 §6.1～§6.4）与 §9.4（阶段二 §5.6 12 项）；TV 端 §4.7 真机项见 TV 仓库 `docs/M3_1_D_TV_Implementation_Report.md` §10.3-C.5（11 项 PASS，1 项失败注入未构造由 JVM 覆盖）。**所有已执行项 PASS；未执行/未构造项已明确标注，不视为通过。**

#### D. 遗留问题

1. OpusCodec native 初始化失败（既有、未修复/未绕过；真机启动日志确认仍在）。
2. R1 原厂 `WindowsService.onUnbind→onDestroy→killProcess` 进程自杀两次（新增观察，属原厂 smali，非 M3-1-D；AMS 重启后自动重连）。
3. R1 偶发系统失联观察项（M3-1-C 遗留；本次真机未整体失联复现）。
4. WebConsole `op=tvws` 发布前关闭/移除。
5. 两个失败注入分支真机未构造（TV `session.ready` 发送失败、R1 `wakeup` 发送失败）。
6. 真实唤醒采用 R1 播放唤醒词音频触发的原厂声学唤醒（经完整原厂引擎/总线/A4），非人工对设备发声。
7. 设备配对/认证待决策；R1 Wi-Fi 关闭/恢复与路由器重启未执行；`wakeup` 无 TTL/无独立会话建立超时、R1 第一版不实现主动结束会话（协议既定）。

#### E. 最终结论

- **M3-1-D 会话控制功能**：**通过**（TV 阶段一 + R1 阶段二完成；JVM 145 套件/1998 用例、lint 0E/2W、R1 宿主 118/118、构建/Janus/APK 完整性 PASS；双端真机 §6.1～§6.4 与前两阶段真机项除 2 个失败注入分支外均 PASS，`session_id` 两端一致、严格隔离、断连/重启/停止清理、重连不恢复）。最终验收待项目负责人确认。
- **原厂唤醒流程**：**通过**（真实原厂引擎声学唤醒 → `WakeupBridge` → 原厂 `SessionController`/A4 `enterASR` 与 TV 会话控制并行正常；TV 未连接时唤醒不发送且不影响原厂开麦；会话控制不触发录音/开麦）。
- **完整音频链路**：**尚未实施**（PCM 上行、Opus 编解码及既有 OpusCodec 问题、TV VAD、ASR、命令执行、`audio.play`/提示音、TTS、音频播放均不在 M3-1-D 范围；不得表述为音频会话完整可用）。M3-1 整体未完成，M3-1-E 全面联调在 M3-1-D 验收确认后开展；M5 冻结不变。
