# M3-1-D（TV 端，阶段一）语音会话控制实施报告

- **任务**：M3-1-D 阶段一：TV 端语音会话控制与 `wakeup` / `session.ready` 处理
- **日期**：2026-12-23
- **依据**：`AGENTS.md`、`docs/PROJECT_STATUS.md`、`docs/M3_Master_Taskbook.md`、`docs/R1-TV_Communication_Design_V1.md` §5 / §9 / §11 / §16、`docs/M3_1_B_TV_Implementation_Report.md`、`docs/M3_1_C_TV_Implementation_Report.md`
- **结论**：**双端阶段均完成，且阶段三 T1（192.168.1.101，Android 7.1.2 / API 25）↔ R1（192.168.1.106，Android 5.1.1 / API 22）真机联调已执行并通过（2026-12-23）**。TV 阶段一完成（含 2026-12-23 真机阶段修复的 `wakeup_timestamp` 日志模板缺陷与收尾补齐的 `wakeup_word` 1～128 字符及 ISO 控制字符校验）；R1 阶段二完成；JVM 单元/集成测试（145 套件 / 1998 用例）、`:tv:assembleDebug`、`:tv:lintDebug` 通过；阶段三 §6.1～§6.4 全项、TV §4.7 12 项（其中“会话建立失败/`session.ready` 发送失败”真机未构造，仅 JVM 覆盖）、R1 §5.6 12 项（其中“`wakeup` 发送失败”真机未构造，仅宿主自测覆盖）已完成真机验证，逐项结果与证据见 §10；**M3-1-D 是否最终验收通过以项目负责人确认及 §8 验收标准逐项核对结论为准**。本阶段只实现会话控制（`wakeup` 接收、会话状态、`session_id` 管理、`session.ready` 发送、连接/服务清理与隔离），未实现 PCM、VAD、ASR、命令执行、`audio.play`/提示音、`session.sleep` 或 TTS；既有 OpusCodec 问题未修复/未绕过。
- **阶段二状态同步（2026-12-23）**：R1 端阶段二完成 `TvSessionProtocol` / `TvSessionController` / `TvLinkWs` 路由 / `XzBootstrap` 接入（`WakeupBridge`/`UscTap`(A4)/`SessionController`/`AudioCapture`/`OpusCodec`/`TtsPlayer`/Smali 未修改）；R1 宿主自测 118/118、完整构建/Janus/APK 完整性 PASS；**双端真机测试仍未执行、阶段三未开始、M3-1-D 未验收**。详见 R1 仓库 `r1docs/R1_M3_1_D_Implementation_Report.md`（§6/§8-C 列出未执行真机项）。TV 阶段一在本轮收尾仅补齐 `wakeup_word` 校验及测试（见下条），其余未修改。
- **评审细节修正（2026-12-23）**：已确认重复 `wakeup` 规则、`session.ready` 发送失败后的重试语义（首次建立失败不使 `session_id` 失效）、R1 主动结束会话暂不实现的范围决策；详见 §2.7。
- **协议与报告文档收口（2026-12-23）**：会话控制全部确认规则已正式写入 `docs/R1-TV_Communication_Design_V1.md` §5.6（含重复 `wakeup`、发送失败重试、字段 1～128 字符与 ISO 控制字符限制、错误码映射、无 TTL/无独立会话建立超时、R1 主动结束暂不实现）；本轮仅修订文档，未修改代码，未新增协议消息或字段。最近代码修正验证结果见 §4；T1/R1 真机仍未执行，R1 阶段二状态见文首同步（阶段二完成：代码/测试/文档，无真机），M3-1-D 仍未验收。
- **阶段三状态同步（2026-12-23 真机联调）**：T1 与 R1 真机可用，已安装本次构建的 TV debug APK（`12,403,214 B`，SHA-256 `c375b6f5...26f91c8`，含真机阶段修复的 `wakeup_timestamp` 日志模板缺陷）与 R1 APK（`32,370,643 B`，SHA-256 `fc8d8bae...787888`，R1 端未改代码）。完成阶段三 §6.1～§6.4 全部场景并补齐阶段一 §4.7、阶段二 §5.6 的真机项；真实唤醒通过 R1 原厂唤醒引擎声学触发（由 R1 播放本地唤醒词音频触发原厂 KWS/msgcenter 唤醒事件，非调试入口），验证了 `WakeupBridge→SessionController.onWakeup→TvSessionController.onWakeupEvent` 与 A4 `enterASR` 原厂链路。发现并修复 1 个 TV 日志模板缺陷（`R1AudioSessionManager` `wakeup_timestamp` 插值）；发现 1 个 R1 原厂环境观察项（原厂 `WindowsService.onUnbind→onDestroy` 自杀进程后 AMS 自动重启恢复，与 M3-1-D 代码无关）。真机测试逐项结果与证据见 §10。

- **阶段二收尾（2026-12-23）**：正式冻结两项协议行为（R1 离线/WS 未 READY 不发送、不缓存、不补发 `wakeup`；活动会话重复唤醒复用 `session_id`，TV 幂等重发 `session.ready`、不同 ID 返回 `SESSION_BUSY`）；TV 补齐 `wakeup_word` 1～128 字符/禁止 ISO 控制字符校验（非法返回 `INTERNAL_ERROR`，非法 `session_id` 仍返回 `INVALID_SESSION`）并补充 JVM 测试；R1 现有实现核对符合两项规则，R1 阶段二代码/测试/文档完成；最新验证见 §4；真机未执行、阶段三未开始、M3-1-D 未验收。

---

## 1. 修改文件清单

### 1.1 新增正式代码

| 文件 | 职责 |
|---|---|
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/model/R1VoiceSessionState.kt` | 会话状态模型：`IDLE` / `ESTABLISHING` / `READY` / `ENDED` / `FAILED`，独立于 WebSocket 连接状态 |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/session/R1SessionControlProcessor.kt` | 纯协议解析/构造：`wakeup` 字段校验、`session.ready`（含 `audio_format`）、`error`、类型/`session_id` 提取 |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/session/R1AudioSessionManager.kt` | 会话生命周期管理：活动会话唯一性、成功建立并结束的 `session_id` 复用拦截、`session.ready` 发送结果处理（首次发送失败不使 `session_id` 失效，允许重试）、连接替换/断开与服务停止清理、旧会话消息隔离、状态流与日志 |

### 1.2 修改的现有代码

| 文件 | 改动 |
|---|---|
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/ws/R1WebSocketServer.kt` | 握手完成后将 `wakeup` 交给 `R1AudioSessionManager`；发送 `session.ready` 或协议 `error`；非 `wakeup` 且携带不匹配 `session_id` 的消息按 §11.3 丢弃；连接打开/关闭/替换、Server 启动清理/停止时同步清理会话；构造参数新增默认 `sessionManager` |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/app/AppContainer.kt` | 装配进程级 `r1AudioSessionManager` 并注入 `R1WebSocketServer`；暴露只读 `r1VoiceSessionState: StateFlow<R1VoiceSessionState>` 供观察；`close()` 清理会话 |

### 1.3 新增测试

| 文件 | 内容 |
|---|---|
| `tv/src/test/java/com/msd/voicecontroltvbymsd/r1/session/R1SessionControlProcessorTest.kt` | 10 用例：合法 `wakeup`/未知字段忽略、非法 JSON/类型、`session_id` 规则、`wakeup_word`（缺失/空/全空白/超 128/ISO 控制字符/128 边界）、`timestamp`、`session.ready` 精确字段、`error` 可选 `session_id`、类型/`session_id` 提取 |
| `tv/src/test/java/com/msd/voicecontroltvbymsd/r1/session/R1AudioSessionManagerTest.kt` | 21 用例：连接建立不产生会话、合法唤醒与会话 READY、错误连接丢弃、无效消息、`INVALID_SESSION`（含控制字符）、`INTERNAL_ERROR`（含 `wakeup_word` 控制字符/超长）、无效消息不影响既有会话、`session.ready` 首次发送失败及同 ID 重试再次失败/成功后成功、新连接同 ID 重试、发送异常清理、重复唤醒幂等重发、重发失败清理并失效、`SESSION_BUSY`、断开清理并失效、连接替换、旧清理隔离、服务停止幂等、重连不恢复、已成功结束会话旧 ID 不可复用、旧会话消息与旧 `session_id` 丢弃 |
| `tv/src/test/java/com/msd/voicecontroltvbymsd/r1/ws/R1WebSocketSessionIntegrationTest.kt` | 8 用例（真实 loopback WebSocket Server）：握手前 `wakeup`、连接 READY 与会话 READY 分离及合法唤醒、无效字段不替换连接、重复唤醒/`SESSION_BUSY`、断开与重连隔离、旧会话延迟消息丢弃、连接替换清理、服务停止/重启清理、无活动会话时既有不支持消息行为回归 |

### 1.4 明确未修改

- 未修改 M4 Parser、M5 任何模块、`TvHttpServer`、HTTP 18080、`InputEventProcessor`、`CommandDispatcher`、`InputSourceType`、`UnifiedInputEvent`、`InputEventValidator`。
- 协议文档除按 2026-12-23 评审结论新增 `docs/R1-TV_Communication_Design_V1.md` §5.6 会话控制细节及交叉引用外，未修改冻结参数、消息类型或字段；WebSocket 应用协议版本仍为 V1。
- 阶段一未修改 R1 项目任何源码/文档（R1 阶段二后续实施见文首同步与 R1 报告）；本轮文档收口未修改 TV 代码或测试。
- 未实现 PCM 音频、VAD、ASR、`audio.play`/`audio.playback.done`、`session.sleep`、`session.state`、TTS、命令执行或音频播放。
- 未修改依赖版本、Gradle 构建链、`minSdk`/`targetSdk`；M5 冻结不变。

### 1.5 评审细节修正与文档收口（2026-12-23）

| 文件 | 具体变化 |
|---|---|
| `docs/R1-TV_Communication_Design_V1.md` | 本次文档收口：新增 §5.6 会话控制规则（重复 `wakeup`、`session.ready` 发送失败重试与失效历史、字段 1～128 字符/ISO 控制字符、错误码映射、无 TTL/无独立建立超时、R1 主动结束暂不实现），并同步 §5.1/§5.2/§5.4/§5.5/§9.3/§11.1/§11.3 交叉引用 |
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/session/R1AudioSessionManager.kt` | 上一轮代码修正：`session.ready` 首次发送失败分支移除 `retireLocked(session.sessionId)`：清理活动会话并记录 `FAILED`，但不把该 `session_id` 永久加入失效历史；已成功建立会话结束时仍按原逻辑将 `session_id` 加入失效历史 |
| `tv/src/test/java/com/msd/voicecontroltvbymsd/r1/session/R1AudioSessionManagerTest.kt` | 上一轮测试修正：原“发送失败并失效”用例改为覆盖首次失败、同 ID 重试再失败、同 ID 重试成功（19→20 用例）；新增新连接上同 ID 重试成功用例；既有已成功会话断开/重发失败后旧 ID 不可复用用例保留 |
| `docs/M3_1_D_TV_Implementation_Report.md` | 本次文档收口：将协议事项由“待确认”改为“已确认的设计决策”，记录代码修正验证结果与实现差异，保留真机未执行/未验收事实；阶段二状态见文首同步 |
| `docs/PROJECT_STATUS.md` | 本次文档收口：同步 TV 阶段一代码修正完成、测试计数与 APK 信息（阶段一已完成、无真机、未验收） |

上表代码与测试修改为 2026-12-23 上一轮评审修正内容；本轮只修改上述三份文档，未修改代码或测试。

未修改 M4、M5、统一输入体系、HTTP 服务、协议文档冻结参数或 R1 项目代码；未新增协议消息/字段/错误码；未处理 OpusCodec、认证、WebConsole 等独立遗留事项。

### 1.6 阶段二收尾（2026-12-23）

| 文件 | 具体变化 |
|---|---|
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/session/R1SessionControlProcessor.kt` | 补齐 `wakeup_word` 的 ISO 控制字符校验（拒绝原因 `wakeup_word_control_chars`，映射 `INTERNAL_ERROR`）；保留 1～128 字符/非全空白校验；不改变 `session_id` 校验及错误码映射 |
| `tv/src/test/java/com/msd/voicecontroltvbymsd/r1/session/R1SessionControlProcessorTest.kt` | 补充空字符串、129 字符、ISO 控制字符拒绝与 128 字符边界通过用例（9→10） |
| `tv/src/test/java/com/msd/voicecontroltvbymsd/r1/session/R1AudioSessionManagerTest.kt` | 补充非法 `session_id` 控制字符返回 `INVALID_SESSION`、非法 `wakeup_word`（控制字符/超长）返回 `INTERNAL_ERROR` 用例（20→21） |

本轮收尾仅修改上述 TV 校验实现、对应 JVM 测试及文档；R1 端代码未修改（核对符合两项冻结规则）。最新验证结果见 §4。

### 1.7 阶段三真机联调修正（2026-12-23）

| 文件 | 具体变化 |
|---|---|
| `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/session/R1AudioSessionManager.kt` | 修复 `establishing` 日志中 `wakeup_timestamp` 模板缺陷：原 `"wakeup_timestamp=$session.wakeupTimestampMs"` 在 Kotlin 中被解析为 `${session}.wakeupTimestampMs`，真机日志输出整个 `ActiveSession(...)` 对象而非数值时间戳；改为 `"wakeup_timestamp=${session.wakeupTimestampMs} "`。仅影响日志字段，不改变会话状态、协议字段或行为。 |

- 该缺陷由 T1 真机日志发现（`wakeup_timestamp=ActiveSession(...).wakeupTimestampMs`），修复后真机日志输出数值时间戳（例如 `wakeup_timestamp=1798002591201`），见 §10 证据 `21_6_1_wakeup_establish.txt` 与 `24_6_2_wake_during_establishing.txt`。
- 阶段三未修改 TV 其它源码、测试、M4/M5/统一输入体系/HTTP 协议/冻结参数；R1 端未修改代码，仅安装阶段二 APK（SHA-256 `fc8d8bae...787888`）进行真机测试。
- 新增真机证据与测试辅助：`docs/evidence/m3-1-d/device/`（双端真机日志、状态 JSON）、`docs/evidence/m3-1-d/tests/TvWsProbe.java`（PC 侧 TV WebSocket 协议探针源码，仅测试辅助）、`docs/evidence/m3-1-d/tests/r1_session_stub.py`（PC 侧 R1 用 TV 桩，仅测试辅助）；不进入 APK 构建。

---

## 2. 会话控制实现说明

### 2.1 状态模型与连接状态分离

- WebSocket 连接状态仍由 `R1WebSocketState.status` 表达（`STOPPED` / `STARTING` / `LISTENING` / `CONNECTED` / `READY` / `ERROR`），`READY` 只表示 `hello` / `hello.ack` 握手成功。
- 语音会话状态由 `R1VoiceSessionState` 独立表达：

| 状态 | 含义 |
|---|---|
| `IDLE` | 无会话尝试、无活动会话 |
| `ESTABLISHING` | 收到合法 `wakeup`，正在建立会话 |
| `READY` | 会话控制已建立且 `session.ready` 已成功发送（不代表音频/VAD/ASR 就绪） |
| `ENDED` | 会话已结束/取消/因连接断开、连接被替换或服务停止清理；无活动会话 |
| `FAILED` | 会话建立失败或发送 `session.ready` 失败；无活动会话 |

- 状态包含 `sessionId`、`connectionId`、`wakeupWord`、`wakeupTimestampMs`、`createdAtMs`、`readyAtMs`、`endedAtMs`、`updatedAtMs`、`endReason`、`errorCode`、`errorMessage`，通过 `StateFlow` 观察。
- 已验证：WebSocket 进入 `READY` 后会话状态仍为 `IDLE`；只有合法 `wakeup` 且 `session.ready` 发送成功后才进入 `READY`。

### 2.2 `wakeup` 接收（协议 §5.1 / §5.5 / §5.6）

前置条件：

1. 连接必须是当前活动连接且已完成 `hello` / `hello.ack` 握手（应用协议版本 V1 已由握手校验）；握手前收到 `wakeup` 仍按既有 M3-1-B 行为返回 `INTERNAL_ERROR` 并 Close 1008，不创建会话。
2. 连接已被新连接替换/关闭后，旧连接迟到消息由服务端按 `stale_connection` 忽略；管理器另行校验当前绑定 `connectionId`，不匹配时丢弃（`connection_mismatch`）。

字段校验（`R1SessionControlProcessor.parseWakeup`）：

| 字段 | 规则 |
|---|---|
| `type` | 必须为字符串 `wakeup`；非字符串拒绝；其他类型不属于 `wakeup` |
| `session_id` | 必填字符串，1～128 字符；禁止 ISO 控制字符；非法返回 `INVALID_SESSION`（协议 §5.6.3；TV 实现已校验） |
| `wakeup_word` | 必填字符串，1～128 字符，全空白拒绝；禁止 ISO 控制字符；缺失/类型错误/非法返回 `INTERNAL_ERROR`（协议 §5.6.3；TV 阶段一收尾已补齐 ISO 控制字符校验） |
| `timestamp` | 必填数值且为整数、`> 0`；无 TTL/时间窗（协议 §5.6.5）；校验失败返回 `INTERNAL_ERROR` |
| 未知字段 | 忽略，不写入会话、不进入 `session.ready` |

处理结果：

- 合法且无活动会话：创建 `ESTABLISHING` 状态并发送 `session.ready`；发送成功转 `READY`，失败则清理当前建立尝试、转 `FAILED` 且不保留活动会话；首次建立失败**不**将该 `session_id` 加入失效历史。
- 合法且与当前活动会话 `session_id` 相同：视为同一会话的幂等重试，不新建会话，重新发送 `session.ready`；重发失败则结束已成功建立的活动会话并清理为 `FAILED`，该 `session_id` 进入失效历史。
- 合法但 `session_id` 不同且存在活动会话：返回协议已有错误 `SESSION_BUSY`（`"Session already active"`），不得覆盖或清理当前活动会话。
- 已成功建立并结束的失效 `session_id`（保留最近 256 个）：按旧会话消息丢弃（`stale_session_id`），不建立新会话；首次建立发送失败未进入 `READY` 的 `session_id` 不属于失效历史，允许后续在有效连接上以相同 `session_id` 重发 `wakeup` 重新尝试建立。
- 无效字段：有活动会话时返回 `error` 且不改变当前会话；无活动会话时返回 `error` 并记录 `FAILED` 诊断状态。服务端不因会话级 `error` 关闭连接（字段/类型完全不可解析的既有不支持消息仍按 M3-1-B 行为返回 `error` + Close 1008）。
- 未引入 `wakeup` 的 `version` 字段；版本一致性由连接握手保证，不自行扩展协议。

### 2.3 `session_id` 管理

- `session_id` 取自 R1 `wakeup` 消息并原样关联本次会话；TV 不生成、不改写，也不把 `session_id` 当作设备身份或连接身份。
- 同一时刻仅允许一个活动会话（协议 §5.1：第一版不支持多个并发语音会话）。
- 仅当活动会话已经成功建立（进入 `READY`）后因断线、连接替换、服务停止或重复唤醒重发失败而结束时，将其 `session_id` 加入有界历史集合，禁止已结束/失效的 `session_id` 驱动后续会话；首次建立阶段 `session.ready` 发送失败不加入该集合。未知新 `session_id` 在已有活动会话时返回 `SESSION_BUSY`。
- 记录并维护 `connectionId` 与会话绑定，旧连接/旧会话的延迟消息、清理回调与超时任务不能修改新会话；新会话进入时创建全新状态，不继承旧状态。

### 2.4 `session.ready` 发送（协议 §5.2）

发送内容严格为协议字段：

```json
{
  "type": "session.ready",
  "session_id": "<wakeup 的 session_id>",
  "audio_format": {
    "codec": "pcm_s16le",
    "sample_rate": 16000,
    "channels": 1,
    "frame_duration_ms": 60
  }
}
```

- 仅在合法 `wakeup` 通过校验并完成会话创建后发送；不在仅收到 `wakeup` 前提前发送，也不在连接握手成功时发送。
- 发送动作由 `R1WebSocketServer.sendText` 执行；返回失败或抛异常视为本次会话建立失败：状态转 `FAILED`、清空活动会话，但**不**将该 `session_id` 加入失效历史。后续 R1 在有效连接（同一连接或重连后的有效连接）上使用相同 `session_id` 重发 `wakeup` 时，TV 允许重新尝试建立；重试成功进入 `READY`，再次失败仍清理建立尝试并保留后续重试可能性。
- 仅在会话已经成功建立后因断线、连接替换或服务停止而结束时，原 `session_id` 才进入失效历史，禁止重新建立。
- 重复 `wakeup` 重发同一 `session.ready`，不重复创建会话；重发失败按已建立会话结束处理并加入失效历史。
- 当前不设置独立会话建立超时；WebSocket 5 秒应用层握手超时（`hello` / `hello.ack`）不是会话建立超时（协议 §5.6.5）。
- 本阶段未初始化 VAD/音频缓存/PCM 接收（属 M3-2/M3-3）；`session.ready` 只表示会话控制层完成，不得解释为音频通道或完整语音会话就绪。

### 2.5 会话清理与隔离

| 触发 | 行为 | 状态/原因 | 幂等与隔离 |
|---|---|---|---|
| 新连接打开/替换旧连接 | 结束绑定到旧连接的活动会话，绑定新 `connectionId` | `ENDED` / `connection_replaced` | 旧连接迟到关闭/消息不影响新连接 |
| 活动 WebSocket 断开 | 结束绑定该连接的活动会话 | `ENDED` / `connection_closed` | 旧连接关闭回调不影响新会话 |
| TV 服务停止/Server 启动清理/`close()` | 清理活动会话并解除连接绑定 | `ENDED` / `server_stopped` | 重复清理无副作用；重启后不恢复旧会话 |
| 会话建立失败 / `session.ready` 首次发送失败 | 清理建立尝试，不保留活动会话；`session_id` 不加入失效历史 | `FAILED` / `session_ready_send_failed` | 同一 `session_id` 可在有效连接上重试建立；重试再次失败仍保留重试可能 |
| 重复唤醒重发失败（已建立会话） | 清理已建立的活动会话 | `FAILED` / `session_ready_resend_failed` | 旧 `session_id` 失效，禁止复用 |
| 收到不匹配的 `session_id` | `wakeup` 按旧会话丢弃；非 `wakeup` 且 `session_id` 不匹配活动会话或属于已失效会话时按 §11.3 丢弃消息，不执行控制、不关闭连接 | 保持当前会话 | 活动会话状态不变 |
| 自动重连后 | 新连接仅进入连接 `READY`，不会恢复断线前会话；已成功结束的旧 `session_id` 仍被拦截 | 保持 `ENDED` | 需要新 `wakeup` 建立新会话 |
| 首次建立发送失败后重连 | 新连接绑定新 `connectionId`，不恢复失败尝试；相同 `session_id` 可重发 `wakeup` 重新建立 | 成功后 `READY` | 连接身份隔离保持，旧连接回调和消息不影响新会话 |

协议已确认的设计边界（协议 §5.6.5 / §5.6.6）：当前不设置 `wakeup` 时间戳 TTL 或独立会话建立超时（WebSocket 5 秒握手超时不是会话建立超时）；第一版会话控制暂不实现 R1 主动结束会话，不新增消息，依赖 WebSocket 断开触发清理。

### 2.6 日志

- 会话日志统一字段前缀：`module=r1_session`，包含 `stage`、`event`、`connectionId`、`session_id`、`wakeup_word`、`durationMs`、`reason`、`errorCode`、`message`、`resultCode`。
- 服务端新增日志：`stage=session`、`event=error_send_failed`、`event=message_discarded`；连接状态日志保留原有 `connectionId` / `close code` / `nextStatus`。
- 不记录 PCM、Token、Cookie、Authorization 等敏感字段；日志仅记录会话控制标识与状态。

### 2.7 已确认的会话规则与设计决策（2026-12-23，正式写入协议 §5.6）

以下事项已由评审正式确认并写入 `docs/R1-TV_Communication_Design_V1.md` §5.6，作为 **M3-1-D 正式会话处理规则/设计决策**，不再列为待确认问题：

1. **重复 `wakeup`**
   - 相同 `session_id`：幂等处理，重新发送 `session.ready`，不创建新会话。
   - 不同 `session_id` 且当前已有活动会话：返回 `SESSION_BUSY`，不覆盖、不清理原活动会话。
2. **`session.ready` 发送失败与失效历史**
   - 首次发送失败：清理本次建立尝试，不将 `session_id` 加入失效历史；R1 可在有效连接（同一连接或重连后的有效连接）上使用相同 `session_id` 重试，重试成功后进入 `READY`，再次失败仍保留后续重试可能。
   - 已成功建立的会话结束后（断线、连接替换、服务停止或已建立会话重发失败），其 `session_id` 进入失效历史，不允许重新使用。
   - 连接身份隔离、单活动会话约束及旧会话消息隔离保持有效。
3. **`wakeup` 字段约束**
   - `session_id`、`wakeup_word` 均为 1～128 字符，全空白拒绝，禁止 ISO 控制字符；两端必须遵守相同校验规则。
   - 实现说明（2026-12-23 收尾更新）：TV 与 R1 两端均已校验 `session_id` 与 `wakeup_word` 的 1～128 字符、全空白拒绝及 ISO 控制字符禁止规则；TV 对非法 `wakeup_word` 返回 `INTERNAL_ERROR`、对非法 `session_id` 返回 `INVALID_SESSION`，并已补充 JVM 测试（§1.6/§4）。
4. **错误码映射**
   - 非法 `session_id`：`INVALID_SESSION`。
   - `wakeup_word` 或 `timestamp` 缺失、类型错误或数值不合法：`INTERNAL_ERROR`。
   - 不新增错误码。
5. **暂不设置时间限制**
   - 当前不设置 `wakeup` 时间戳 TTL，只校验必填、整数、正数。
   - 当前不设置独立会话建立超时；未来引入异步会话初始化时再单独设计。
   - WebSocket 5 秒应用层握手超时不得解释为会话建立超时。
6. **R1 主动结束会话**
   - 第一版会话控制暂不实现：不新增 R1→TV 消息类型或字段，不实现 `session.sleep`（既有 TV→R1 `session.sleep` 定义保留于协议 §5.4，供后续会话结束阶段实现）。
   - 当前通过 WebSocket 断开清理会话（协议 §11.1）。

---

## 3. 统一输入体系边界说明

- 检查现有输入架构：`InputEventProcessor` 接收 `UnifiedInputEvent`（文本 + `InputSourceType`），调用 `IntentParser` 并经 `CommandDispatcher` 提交任务；`InputSourceType` 当前包含 `MANUAL` / `MOBILE_TEXT` / `MOBILE_ASR` / `TV_MIC_ASR` / `EXTERNAL_ASR` / `MINA`。
- 本阶段 R1 的 `wakeup` 是会话控制信令，不是已经完成的 ASR 文本，**不创建 `UnifiedInputEvent`、不调用 `InputEventProcessor`、不调用 M4/M5**，避免把唤醒词或音频冒充文本指令。
- 本阶段未新增 `InputSourceType`。协议任务书 M3-4 规划的 `R1_AUDIO` 来源应在真实 ASR 文本接入时按统一入口语义一次性评估并新增；当前不因来源标记而提前扩大改动。
- 未修改 `InputEventProcessor`、`CommandDispatcher`、`UnifiedInputEvent`、`InputEventValidator`；后续 ASR 文本仍必须经现有统一输入入口进入 M4/M5，不得另建 R1 专属命令执行链。

---

## 4. 构建与测试结果（JVM）

> 以下为 2026-12-23 阶段三真机联调期间（`wakeup_timestamp` 日志模板修复后）的实际结果；阶段二收尾的 clean 构建记录保留在下一行作对照。

| 验证 | 命令 | 结果 |
|---|---|---|
| 全量单元/集成测试 + lint（日志模板修复后） | `.\gradlew.bat :tv:testDebugUnitTest :tv:lintDebug --no-daemon --console=plain` | **BUILD SUCCESSFUL**；`tv/build/test-results/testDebugUnitTest` 聚合 **145 套件 / 1998 用例，0 失败 0 错误 0 跳过**；lint 0 errors / 2 warnings（既有 `OldTargetApi`、`DrawAllocation`） |
| Debug 构建产物（已安装到 T1，阶段三真机使用版本） | `:tv:assembleDebug`（日志模板修复后） | `tv/build/outputs/apk/debug/tv-debug.apk`，**12,403,214 bytes**，SHA-256 `c375b6f57031dcb060fd8fe79d4646aed65beb3d59ec908193087925d26f91c8`；`adb install -r` 至 T1 成功，`flags` 保持 `SYSTEM … UPDATED_SYSTEM_APP`，重启后自启并自动连接 READY |
| 阶段二收尾 clean 构建（历史对照，已由上一行替代为真机版本） | `.\gradlew.bat :tv:clean :tv:testDebugUnitTest :tv:assembleDebug :tv:lintDebug --no-daemon --console=plain` | **BUILD SUCCESSFUL**；145 套件 / 1998 用例（0 失败）；`tv-debug.apk` 12,308,270 bytes，SHA-256 `8973DE3B0C503160DB8E20E85A39D9F9BEC833CB75AF45B12142BC544D7EBC47`；lint 0 errors / 2 warnings |

> 验证层级：**JVM 单元/集成测试 + 构建 + lint + T1 真机 + R1 真机**（真机结果见 §7 与 §10）；JVM 通过不等于真机通过，真机结论以 §10 逐项记录为准。

---

## 5. 任务 §4.7 测试项对照

| # | 测试项 | 结果 | 覆盖位置 |
|---|---|---|---|
| 1 | WebSocket 未 READY 时收到 `wakeup` | **JVM PASS** | `R1WebSocketSessionIntegrationTest.wakeupBeforeHandshakeIsRejectedAndDoesNotCreateSession`；既有 `R1WebSocketServerTest.unsupportedBusinessMessagesAreNotTreatedAsHandshakeSuccess` |
| 2 | WebSocket READY 后收到合法 `wakeup` | **JVM PASS** | `connectionReadyIsIndependentFromSessionReadyAndValidWakeupSendsSessionReady`；`R1AudioSessionManagerTest.validWakeupEstablishesSessionAndSendsSessionReady` |
| 3 | `wakeup` 消息字段错误 | **JVM PASS** | `R1SessionControlProcessorTest`（非法 JSON/类型/字段、空/超 128/ISO 控制字符 `wakeup_word`、`session_id` 非法）；`R1AudioSessionManagerTest`（`INVALID_SESSION`/`INTERNAL_ERROR` 映射）；`invalidWakeupFieldsReturnErrorWithoutReplacingConnectionOrCreatingSession` |
| 4 | 重复 `wakeup` | **JVM PASS** | `duplicateWakeupResendsReadyAndDifferentSessionIsSessionBusy`；`duplicateWakeupSameSessionResendsReadyWithoutExtraSession` |
| 5 | 会话成功建立并发送 `session.ready` | **JVM PASS** | 同上集成/管理器用例；校验 `session.ready` 与 `audio_format` 精确字段 |
| 6 | 会话建立失败 / `session.ready` 发送失败重试 | **JVM PASS** | `readySendFailureDoesNotRetireSessionAndRetryCanSucceedOrFailAgain`（首次失败、同 ID 重试再失败、再重试成功）；`readySendFailureAllowsSameSessionIdRetryOnNewConnection`；`readySendExceptionIsTreatedAsFailure`；`duplicateResendFailureCleansSession` |
| 7 | 不同 `session_id` 的隔离 | **JVM PASS** | `differentSessionIdWhileActiveIsRejectedAsSessionBusy`；`invalidWakeupDoesNotAlterExistingActiveSession`；集成 `SESSION_BUSY` 用例 |
| 8 | 旧会话延迟消息 | **JVM PASS** | `disconnectCleansSessionAndReconnectDoesNotRestoreOldSession`（旧 `wakeup`、旧 `audio.playback.done` 丢弃）；`oldSessionWakeupIsDiscardedWhileNewSessionActive` |
| 9 | 旧会话清理不能影响新会话 | **JVM PASS** | `staleCleanupDoesNotPolluteNewSessionWithSameOrDifferentConnection`；`oldCleanupForDifferentConnectionDoesNotAffectNewSession`；集成连接替换用例 |
| 10 | WebSocket 断开后的会话清理 | **JVM PASS** | `connectionCloseCleansBoundSessionAndRetiresSessionId`（已成功会话结束后旧 ID 不可复用）；集成断开用例 |
| 11 | 重连后不会恢复旧会话 | **JVM PASS** | `reconnectDoesNotRestoreOldSessionAndNewSessionWorks`；集成断连重连用例 |
| 12 | TV 服务停止后的会话清理 | **JVM PASS** | `serverStopIsIdempotentAndCleansActiveSession`；集成 `serverStopCleansSessionAndRestartDoesNotRestoreIt` |

> **真机补充（2026-12-23，T1 真机）**：上表第 1～5、7～12 项均已在 T1 真机执行并通过（逐项证据见 §10.3）；第 6 项“会话建立失败 / `session.ready` 发送失败”在真机无法稳定构造强制发送失败（TV 处理为同步发送，返回失败窗口不可控），仅由 JVM 用例覆盖，列为未真机构造项。

---

## 6. Android API 24/25 兼容性

- 新增代码仅使用 Java 8 与 API 1+ 能力：`StateFlow`、`MutableStateFlow`、`LinkedHashSet`、`Math.floor`、`System.currentTimeMillis`、`android.util.Log`、`org.json`（Android 平台内置，API 1+）。
- 未使用 API 26+ 的类/方法/常量，无需 `Build.VERSION.SDK_INT` 分支；未新增依赖或修改 `minSdk=24` / `compileSdk=34` / `targetSdk=34`。
- **真机运行已验证（2026-12-23）**：T1（Android 7.1.2 / API 25）上会话控制全链路（握手 READY、`wakeup` 接收、`session.ready` 发送、重复/错误/旧会话处理、断开与重启/停止清理）运行正常，无崩溃、无 API 24/25 缺失类异常；R1 侧为 API 22 对端（R1 代码未在本次修改）。

---

## 7. 真机测试执行结果（2026-12-23，T1 API 25 ↔ R1 API 22）

真机可用后已按任务书第六章与阶段一/二测试清单执行；**原“未执行”状态已关闭**，逐项场景、结果、证据与 PASS/FAIL 见 §10。摘要：

| 范围 | 真机结果 | 证据目录 |
|---|---|---|
| 任务书 §6.1 正常唤醒与会话建立（11 项） | **PASS**（含真实声学唤醒经 R1 原厂引擎触发；不自动启动 M3-1-D 额外录音/ASR/PCM） | `docs/evidence/m3-1-d/device/`（`03_*`、`21_*`、`40*`） |
| 任务书 §6.2 多次唤醒与会话隔离 | **PASS**（连续唤醒幂等、会话结束后再唤醒、会话建立中再次唤醒、旧 `session.ready`/旧消息到达、旧会话不污染新会话） | `22_*`、`23_*`、`24_*`、`42_*`、`43_*` |
| 任务书 §6.3 连接异常与会话清理 | **PASS**（建立中/READY 后断链、TV 重启、TV 服务停止/重启、R1 进程重启/整机重启、重连后不恢复旧会话、新唤醒建立新会话） | `12_*`、`13_*`、`20_*`、`25_*`、`26*`、`27*`、`28*`、`41*` |
| 任务书 §6.4 日志与证据 | **PASS**（两端日志均含连接身份/设备 ID/唤醒/session_id/状态迁移/session.ready 收发/失败或清理原因；`session_id` 可跨端关联；无敏感音频/令牌输出） | `docs/evidence/m3-1-d/device/` 全部日志 |
| 阶段一 TV §4.7 12 项 | **11 项真机 PASS；第 6 项“会话建立失败/`session.ready` 发送失败”真机未构造（JVM 覆盖）** | `30_*`、`31_*`、`32_*` 及双端日志 |
| 阶段二 R1 §5.6 12 项 | **11 项真机 PASS；第 3 项“`wakeup` 发送失败”分支真机未构造（R1 宿主自测覆盖，其余发送/校验均真机通过）** | `40*`、`41*`、`42_*`、`43_*` |
| 阶段二 R1 构建/Janus/APK 完整性 | 沿用阶段二通过结果（本次未改 R1 代码/APK，真机安装同一 SHA-256 `fc8d8bae...787888`） | R1 报告 §3.2 |

---

## 8. 遗留问题、实现缺口与风险

会话控制协议待确认事项已于 2026-12-23 收口并写入协议 §5.6，以下不再包含协议待确认项：

1. **已关闭（2026-12-23）**：原 TV `wakeup_word` ISO 控制字符校验缺口已补齐并通过 JVM 测试（§1.6/§4）；两端字段约束与错误码映射一致，不再属于实现差异。协议已正式冻结“R1 离线/WS 未 READY 不发送、不缓存、不补发 wakeup”与“活动会话重复唤醒复用 `session_id`、TV 幂等重发 `session.ready`”两项规则（协议 §5.6.7）。
2. **已关闭（2026-12-23，真机阶段修复）**：TV `R1AudioSessionManager` `establishing` 日志 `wakeup_timestamp` 模板缺陷已修复（§1.7），修复后真机日志输出数值时间戳；仅日志字段，不影响功能。
3. **既有 OpusCodec 问题（独立追踪，未修复/未绕过）**：R1 真机启动日志仍出现 `opus init failed`（`libr1opus.so` dlopen Permission denied / `cn.workbuddy.r1client` 未安装 → `UnsatisfiedLinkError`），与 M3-1-D 之前一致；本次真机唤醒/会话控制测试未依赖 Opus 编码（未传输 PCM，部分唤醒未触发 `pending-flush` NPE；`pending-flush` 异常仍可能在编码路径出现）。本阶段不宣称完整音频会话可用，进入依赖完整音频会话阶段前必须单独解决。
4. **R1 S5 失联观察项 + 本次新增环境观察**：M3-1-C 遗留 R1 偶发系统失联原因未确认；本次真机期间未出现 adb/网络整体失联，但观察到 R1 原厂 `WindowsService`（`onUnbind→stopSelf→onDestroy→killProcess`）导致应用进程两次自行结束（13:14:51、13:24:22）：第一次 AMS 判定 “Service crashed 2 times, stopping” 未自动拉起（后通过 R1 重启恢复），第二次 AMS 1 秒后自动拉起 `WindowsService` 并恢复 `tv link init ok`、自动发现连接 READY、会话状态从头开始（不恢复旧会话）。该逻辑属原厂安装包 smali（`uni_smali/.../WindowsService.smali`），非 M3-1-D 修改范围，未改动；原因与触发条件待观察（一次发生在 `op=restart_app` 后约 5 分钟，一次发生在声学唤醒/播放与 stub 测试后约 3 分钟），列入遗留观察项。
5. **WebConsole `op=tvws` 安全边界**：R1 调试入口发布前关闭/移除事项仍未处理（R1 侧）；本次测试通过 `adb forward` 访问 R1 回环 WebConsole（8088），未改变其无鉴权边界。
6. **T1 开机自启**：仍依赖系统应用副本部署（见 `docs/T1_DEPLOYMENT_AND_RECOVERY.md`）；本次 `adb install -r` 后保持 `SYSTEM … UPDATED_SYSTEM_APP`，T1 重启（13:12:28）后 `AssistantBootReceiver` 自启、服务与端口恢复已再次真机确认。
7. **认证/配对**：设备发现与 WebSocket 握手仍不等同于安全认证，正式认证方案待定。
8. **真机未构造项**：(a) TV `session.ready` 发送失败（同步发送，真机无法稳定注入失败，JVM 覆盖）；(b) R1 `wakeup` 发送失败（WS 已 READY 下 `sendSessionText` 返回 false/异常的真实注入未构造，R1 宿主自测覆盖）；(c) `wakeup_word`/`session_id` 真机非法字段由 PC 探针（T1）与 R1 宿主自测/桩覆盖，真实 R1 设备自身发送路径不会产生非法字段。
9. **真机时序说明**：R1 原厂唤醒不是由人工发声完成，而是由 R1 播放端播放本地唤醒词音频（`op=play_local /sdcard/xunxun.mp3`，edge-tts 生成），由原厂 USC 引擎声学识别并经 msgcenter 总线投递 `key=wakeup` 事件（old `wakeupWord` 为 `小智小智`）；该路径完整经过原厂唤醒引擎、`WakeupBridge`、`SessionController.onWakeup`、A4 `UscTap.onWakeup→enterASR` 与 `TvSessionController.onWakeupEvent`，属于真实原厂唤醒链路，但未由人工对设备发声；音频文件测试后已从 R1 删除，系统音乐流音量测试后恢复为 60。

---

## 9. 结论与下一步

- **阶段一（TV 端）**：**已完成**。代码、JVM 单元/集成测试、Debug 构建、lint、T1 真机均通过；阶段三修复日志模板缺陷后最新验证为 **145 套件 / 1998 用例通过、`:tv:assembleDebug` 成功（12,403,214 B / SHA-256 `c375b6f5...26f91c8`）、`:tv:lintDebug` 0 errors / 2 warnings**。实现范围严格限制在会话控制，未修改 M4/M5/统一输入体系/HTTP 协议。
- **阶段二（R1 端）**：**已完成**（代码/测试/文档/构建/Janus/APK 完整性 PASS）；阶段三真机安装同一 APK（`32,370,643 B` / SHA-256 `fc8d8bae...787888`）验证通过，未改 R1 代码。
- **阶段三（双端真机联调）**：**已执行并通过**（T1 192.168.1.101 API 25 ↔ R1 192.168.1.106 API 22，2026-12-23）。§6.1～§6.4 全项、TV §4.7 与 R1 §5.6 真机项除 §8.8 列出的 2 个不可稳定构造的失败注入分支外均 PASS；真实原厂唤醒（声学触发）、`wakeup`/`session.ready` 交互、`session_id` 一致与隔离、断连/重启/停启清理、重连不恢复、日志可关联均已真机验证。证据见 §10 与 `docs/evidence/m3-1-d/`。
- **M3-1-D 验收标准（任务书 §8）**：1～11 项逐项见 §10.5；除第 10 项“双端真实设备测试通过”已满足、第 11 项“两端项目文档同步完成”已在本轮同步外，**最终是否标记验收通过以项目负责人确认为准**（与既有阶段报告口径一致）。
- **未实施（不属 M3-1-D 验收范围）**：PCM 音频上行、Opus 编解码（既有 `OpusCodec` 初始化失败仍存在）、TV VAD、ASR、命令执行、TTS、音频播放及完整语音对话。
- **下一步**：由项目负责人确认 M3-1-D 验收后进入 M3-1-E 全面双端联调验收（开机连接、断网恢复、TV 重启、R1 重启、连接中断及会话清理）；进入依赖完整音频会话阶段前须单独解决 `OpusCodec` native 初始化问题；M5 冻结不变。

---

## 10. M3-1-D 阶段三双端真机联调最终报告（2026-12-23）

> 环境：T1 `q201` `192.168.1.101:5555`（Android 7.1.2 / API 25，系统应用副本 + `/data/app` 更新版本，`device_id=tv-2b6936e9-3ac1-40cf-a589-f8cafef6e03e`）；R1 `rk322x_echo` `192.168.1.106:5555`（Android 5.1.1 / API 22，`device_id=r1-df03afa1-1444-4d2f-8599-e3bff002a7e1`）；PC `192.168.1.105`（真机日志采集、TV 协议探针、R1 用 TV 桩）；安装包：TV `tv-debug.apk` 12,403,214 B SHA-256 `c375b6f57031dcb060fd8fe79d4646aed65beb3d59ec908193087925d26f91c8`；R1 `XiaoZhi_Unisound_V2.0.5.apk` 32,370,643 B SHA-256 `fc8d8baeef3531aafeb0447b67ff33e0295e51c70cd0db359c3ac77c98707888`。证据目录：`docs/evidence/m3-1-d/device/`（两端原始日志与状态 JSON）、`docs/evidence/m3-1-d/tests/`（TV 探针源码 `TvWsProbe.java`、R1 用 TV 桩源码 `r1_session_stub.py`）；同一份真机证据已复制至 R1 仓库 `r1docs/evidence/m3-1-d/device/`。

### 10.1 A. TV 端

- **修改文件清单**：阶段一/二见 §1.1～§1.6；阶段三仅修改 `tv/src/main/java/com/msd/voicecontroltvbymsd/r1/session/R1AudioSessionManager.kt`（`wakeup_timestamp` 日志模板修复，§1.7）；新增证据目录与测试辅助脚本不进入构建。未修改 M4/M5/统一输入体系/HTTP/协议字段/冻结参数。
- **`wakeup` 处理实现**：握手 READY 后由 `R1WebSocketServer.handleTextMessage` 路由至 `R1AudioSessionManager.handleWakeup`；`R1SessionControlProcessor.parseWakeup` 校验 `session_id`（1～128、非全空白、无 ISO 控制字符，非法 `INVALID_SESSION`）、`wakeup_word`（同规则，缺失/非法 `INTERNAL_ERROR`）、`timestamp`（数值整数且 >0，非法 `INTERNAL_ERROR`），未知字段忽略；无活动会话建新会话，同 `session_id` 幂等重发 `session.ready`，不同 `session_id` 返回 `SESSION_BUSY`，失效历史按旧会话丢弃。真机验证：`31_probe_invalid_fields.txt`、`32_probe_stale_after_close.txt`、`21/22/24` 双端日志。
- **`session.ready` 发送实现**：建立成功同步发送 `{"type":"session.ready","session_id":...,"audio_format":{"codec":"pcm_s16le","sample_rate":16000,"channels":1,"frame_duration_ms":60}}`；发送成功转 `READY`，失败清理且不加入失效历史（JVM 覆盖）；真机每个新会话均收到匹配 `session.ready`（`21_6_1_wakeup_establish.txt`、`40_acoustic_wake_attempt.txt` 等）。
- **`session_id` 管理**：取 R1 `wakeup` 的 `session_id` 原样关联；同一时刻单活动会话；已成功建立并结束/失败的 `session_id` 进入有界失效历史（最近 256）；真机验证旧 ID 不可复用（`32_*`）。
- **会话清理与隔离**：连接打开/替换（`connection_replaced`）、连接关闭（`connection_closed`）、服务停止（`server_stopped`）清理活动会话；旧连接迟到消息/清理按 `stale_connection`、旧 `session_id` 丢弃（`stale_session_id`）；真机验证见 `12_*`、`13_*`、`26_*`、`27_*`、`30_*`、`32_*`。
- **构建与测试结果**：§4（145 套件 / 1998 用例通过；`:tv:lintDebug` 0 errors / 2 warnings；APK 12,403,214 B / SHA-256 `c375b6f5...26f91c8`）。

### 10.2 B. R1 端

- **修改文件清单**：阶段二新增 `TvSessionProtocol.java`、`TvSessionController.java`，修改 `TvLinkWs.java`、`XzBootstrap.java`、`WebConsole.java` 注释/状态输出（见 R1 报告 §1）；阶段三未修改 R1 代码、Smali、资源或构建脚本，仅在真机安装阶段二产物（SHA-256 `fc8d8bae...787888`）。
- **`WakeupBridge` 接入方式**：`WakeupBridge` 本体未改（msgcenter `type=33554432`/`key=wakeup`）；`XzBootstrap.buildPipeline()` 中 `WakeupBridge.OnWakeup` 回调在既有 `SessionController.onWakeup(word)` 之后独立调用 `tvSession.onWakeupEvent(word)`，异常隔离。真机声学唤醒验证：`[wakeup-bus] notifyMsg ... "key":"wakeup"` → `wakeup src=bus:小智小智 state=IDLE` → `AudioCapture started`/`mic ACQUIRED` → `module=tv_session stage=session event=establishing` → `stage=wakeup event=sent`（`40*`、`40c_acoustic_sessionlog_excerpt.txt`）。
- **`wakeup` 发送实现**：仅 `TvLinkWs.State.READY` 时发送 4 字段 JSON（`type/session_id/wakeup_word/timestamp`）；`session_id=session-<UUID>`；活动会话重复唤醒复用同 `session_id` 重发；未 READY 不发送不缓存不补发（真机 `41_*`：`event=not_sent reason=link_not_ready`；重连后无补发）；发送失败分支真机未构造（宿主自测覆盖）。
- **`session.ready` 接收实现**：`TvLinkWs` 仅在 READY 后路由 `session.ready`/`error`；校验 `session_id`、连接身份、`audio_format`（`pcm_s16le/16000/1/60`），仅匹配当前 `ESTABLISHING` 会话进入 `READY`；真机桩验证错 ID 忽略（`session_id_mismatch`）、错采样率忽略（`invalid_sample_rate`）、正确进入 READY、重复忽略（`duplicate_ready`）、错 ID error 忽略、匹配 error 置 `FAILED`（`errorCode=INTERNAL_ERROR`）并可新唤醒恢复；旧会话 `session.ready` 在重连后按 `stale_session_id` 忽略、旧 error 按 `no_active_session` 忽略（`42_*`、`43_*`）。
- **原厂 A4 开麦流程验证**：真机声学唤醒 SessionLog 出现 `usc enterASR issued (delay 400ms)`（`40c_acoustic_sessionlog_excerpt.txt`），同时 `wake ack cue played (260ms)`、`AudioCapture started`、`mic ACQUIRED`、`handshake done -> LISTENING`；会话控制未调用 `enterASR()`、未启动 `AudioCapture`；重连/断链未重复触发 `enterASR`（各场景日志中 `usc enterASR` 每次真实唤醒仅 1 次）。
- **会话隔离机制**：活动会话绑定 `connectionId` 与 `session_id`；断开/替换/错误清理仅作用于绑定会话；`retiredSessionIds` 有界历史；重连 `READY` 不恢复旧会话；真机验证 `20_*`、`23_*`、`25_*`、`26_*`、`27*`、`28*`、`41*`、`43_*`。
- **R8 / DEX / Smali 合并 / Janus 验签 / APK 完整性**：沿用阶段二结果（`build_rel_V205.sh` rc=0，Janus `verify_v1` PASS，原厂 134 条目/Manifest/resources/签名逐字节一致，见 R1 报告 §3.2 与 `r1docs/evidence/m3-1-d/logs/`）；本次真机安装包 SHA-256 与阶段二产物一致。

### 10.3 C. 双端真机测试逐项结果

> 结论列均为：**PASS** / **NOT CONSTRUCTED（JVM/宿主自测覆盖）**；下表“唤醒”除注明外均指真机 `op=wakeup` 调试入口（`debugWakeup→SessionController.debugWakeup + TvSessionController.onWakeupEvent("小智小智")`）；**真实原厂声学唤醒**结果单独列于 §6.1-5/6。

#### C.1 阶段三 §6.1 正常唤醒与会话建立（11 项）

| # | 场景 | 实际结果 | 日志证据（`device/`） | 结论 |
|---|---|---|---|---|
| 1 | T1 正常开机，通信服务自动启动 | T1 13:12:28 重启 → 13:12:58 `AssistantBootReceiver BOOT_COMPLETED`/`service_start_requested` → 13:12:59 `r1_discovery server started`、`r1_ws server started port=52181`；`flags` 保持 `SYSTEM … UPDATED_SYSTEM_APP` | `01b_reinstall_tv_fixed.txt`、`26_6_3_tv_reboot.txt` | **PASS** |
| 2 | R1 正常开机，自动发现 TV | R1 重启 13:18:24 → 13:18:43 `tv_auto discover event=accepted round=1`（`tv_ip=192.168.1.101 ws_port=52181`）→ `connect event=ready`（attempt=1） | `28_6_3_r1_reboot.txt`（另 `03_after_install_connect.txt` round=1 208ms） | **PASS** |
| 3 | WebSocket 连接进入 READY | R1 `state event=READY id=1/8`；T1 `handshake event=completed connectionId=1/9` | `03_*`、`28_*`、`21_6_1_before_status.json`（`linkState=READY`） | **PASS** |
| 4 | 此时没有活动语音会话 | 连接 READY 后 R1 `tvws status`: `link state=READY`，`session: state=IDLE retiredSessionIds=0`；T1 `connection event=opened … activeSessionId=-`，无 `r1_session stage=session` 日志 | `21_6_1_before_status.json`、`03_*`、`28_*` | **PASS** |
| 5 | 通过真实唤醒方式唤醒 R1 | **真实原厂声学唤醒**：R1 播放本地“小讯小讯”音频（`op=play_local`），原厂 USC 引擎识别并投递 msgcenter `key=wakeup`（`wakeupWord=小智小智`）→ `WakeupBridge` → `SessionController.onWakeup` + `TvSessionController.onWakeupEvent`；`wakeup src=bus:小智小智 state=IDLE` | `40_acoustic_wake_attempt.txt`、`40b_acoustic_wake_r1_detail.txt`、`40c_acoustic_sessionlog_excerpt.txt` | **PASS** |
| 6 | R1 原厂唤醒流程正常触发（含 A4 原厂开麦） | `wake ack cue played (260ms)` → `AudioCapture started …` → `mic ACQUIRED (attempt=1)` → `usc enterASR issued (delay 400ms)` → `handshake done -> LISTENING`；未因会话控制改变时序/重复触发 | `40b_*`、`40c_*` | **PASS** |
| 7 | R1 发送 `wakeup` | `module=tv_session stage=session event=establishing connectionId=2 session_id=session-bf5c66d3-…`、`stage=wakeup event=sent … wakeup_word=小智小智 timestamp=1798003219497`；`R1_TV_WS stage=session event=sent id=2 len=124` | `40_acoustic_wake_attempt.txt`、`40c_*` | **PASS** |
| 8 | TV 收到 `wakeup` 并建立会话 | T1 `module=r1_session stage=session event=establishing connectionId=10 session_id=session-bf5c66d3-… wakeup_word=小智小智 wakeup_timestamp=1798003219497` → `stage=session event=ready … durationMs=9 resultCode=SESSION_READY_SENT` | `40_acoustic_wake_attempt.txt` | **PASS** |
| 9 | TV 返回匹配的 `session.ready` | R1 `stage=message event=received … text={"type":"session.ready","session_id":"session-bf5c66d3-…","audio_format":{…}}` → `stage=session_ready_received` → `stage=session event=ready … durationMs=67 audio_format=pcm_s16le/16000Hz/1ch/60ms resultCode=SESSION_READY` | `40_*`、`40c_*` | **PASS** |
| 10 | R1 与 TV 会话状态一致 | 两端 `session_id=session-bf5c66d3-b0ba-42ae-b799-fd7a369a3b16` 一致，均 `READY`；R1 `tvws status` `state=READY`、`session: state=READY`（另调试唤醒用例 `21_6_1_after_status.json` 同） | `40_acoustic_status.json`、`21_6_1_after_status.json` | **PASS** |
| 11 | 不自动启动额外录音、ASR 或 PCM 传输 | 连接 READY 后无 `AudioCapture`/`enterASR`/`wakeup`/会话（`03_*`、`21_6_1_before_status.json`）；M3-1-D 会话控制代码不启动 `AudioCapture`/`enterASR`/PCM，T1 日志无二进制帧接收；声学唤醒中的 `AudioCapture`/`enterASR` 来自原厂唤醒既有链路；R1 未向 TV 发送任何 PCM 帧 | `03_*`、`21_*`、`40*` | **PASS** |

补充：调试唤醒 `op=wakeup` 的同等端到端结果见 `21_6_1_wakeup_establish.txt`（`session-867d3282-…`，TV `durationMs=13`，R1 `durationMs=151`）。

#### C.2 阶段三 §6.2 多次唤醒与会话隔离

| # | 场景 | 实际结果 | 日志证据 | 结论 |
|---|---|---|---|---|
| 1 | 一次正常唤醒和会话建立 | 同 §6.1，`session-867d3282-…`/`session-bf5c66d3-…` 均 READY 且两端一致 | `21_*`、`40*` | **PASS** |
| 2 | 会话结束后再次唤醒 | `op=tvws disconnect` → 两端清理（R1 `link_closing wasReady=true`，T1 `connection_closed`）→ `connect` 重连 READY（`session: ENDED`、T1 `activeSessionId=-`）→ 再唤醒得到**新** `session_id`（`867d…`→`4a37…`）READY | `23_6_2_3_end_reconnect_wake.txt`、`23_*_status_*.json` | **PASS** |
| 3 | 连续两次唤醒 | 活动会话 `session-867d…` 期间 1.2s 内两次唤醒：R1 `stage=wakeup event=duplicate action=resend_wakeup … state=READY`，T1 `stage=wakeup event=duplicate … action=session_ready_resent`，R1 收到第二次 ready 记 `ignored reason=duplicate_ready`；`session_id` 不变、无第二会话 | `22_6_2_consecutive_wakeup.txt`、`22_6_2_after_status.json` | **PASS** |
| 4 | 会话尚未建立完成时再次唤醒 | T1 临时 `iptables DROP tcp 52181` 使 R1 停在 `ESTABLISHING`（`readyAt=0`）期间再次唤醒：R1 `stage=wakeup event=duplicate … state=ESTABLISHING`；解除后 T1 首条建会话（`session-4c89408f-…`）并处理重复（`action=session_ready_resent`）；R1 首条 ready 进 READY，第二条 `duplicate_ready` 忽略 | `24_6_2_wake_during_establishing.txt`、`24_6_2_after_status.json` | **PASS** |
| 5 | 旧 `session.ready` 延迟到达 | R1 侧（桩）：会话 `session-5451…` READY 后服务端断链，重连后下发旧 `session.ready` → R1 `stage=session_ready event=ignored reason=stale_session_id`；随后新会话 `session-34cb…` 正常建立；重连再下发旧 ready 同样忽略 | `43_5_6_r1_stub_stale_r1log.txt`、`43_stub_stale.log` | **PASS** |
| 6 | 会话结束后旧消息再次到达 | T1 侧（探针）：s1 会话结束后旧 `wakeup` 按 `stale_session_id` 丢弃、旧会话非 wakeup 消息（`audio.playback.done`）丢弃且连接保持；新会话 s2 正常建立后再发 s1 消息同样丢弃不污染 s2 | `32_probe_stale_after_close.txt`、`32_probe_stale_after_close_t1log.txt` | **PASS** |
| 7 | 旧会话不污染新会话 | 断开+重连/重启/替换后新会话均为新 `session_id`、旧失效 ID 不可复用（T1 `stale_session_id`）、旧错误/旧 ready 被忽略（R1 `no_active_session`/`stale_session_id`），新会话状态完整 READY | `23_*`、`28*`、`32_*`、`43_*` | **PASS** |

#### C.3 阶段三 §6.3 连接异常与会话清理

| # | 场景 | 实际结果 | 日志证据 | 结论 |
|---|---|---|---|---|
| 1 | 会话建立过程中断开 WebSocket | 阻塞 52181 使 R1 `state=ESTABLISHING readyAt=0`，`op=tvws disconnect` → R1 `cleanup event=session_ended … reason=link_closing wasReady=false`、`session: ENDED`、`connectionId=5` 废弃；恢复网络并 `connect` 重连 READY，`session: ENDED`（未恢复）；再唤醒新建 `session-073a…` READY | `25_6_3_disconnect_during_establishing.txt`、`25_status_*.json` | **PASS** |
| 2 | 会话 READY 后断开 WebSocket | `867d…` READY 时 `op=tvws disconnect`：R1 `cleanup … reason=link_closing wasReady=true`、T1 `session_ended connectionId=3 … reason=connection_closed wasReady=true`；重连 `connectionId=4/5`、`activeSessionId=-`，不恢复旧会话；大 `retiredSessionIds` 递增 | `12_6_3_disconnect_ready.txt`、`13_6_3_reconnect_no_restore.txt`、`23_*` | **PASS** |
| 3 | TV 重启 | 活动会话 `session-073a…` READY 时 T1 重启（13:12:28）：R1 13:12:51 pong 超时（`code=1006`）→ `cleanup reason=connection_closed wasReady=true` → 退避 → 13:13:02 `ready`（attempt=7，新连接）；T1 自启后 `opened connectionId=1 activeSessionId=-`；唤醒新建 `session-fab9…` READY | `26_6_3_tv_reboot.txt`、`26_*_status_*.json`、`26b_6_3_wake_after_tv_reboot.txt` | **PASS** |
| 4 | R1 进程重启 | (a) `op=restart_app`：R1 进程结束重启（新 pid），13:09:35 自动重新发现/连接 READY（`connectionId=3`、R1 `id=1`），`session: IDLE retiredSessionIds=0`，不恢复旧会话；(b) 活动会话 `session-c61e…` READY 时 R1 整机重启（13:18:24）：T1 `connectionId=8` 清理 `reason=connection_replaced wasReady=true`，新连接 9 `activeSessionId=-`；R1 新进程 13:18:44 READY、`session: IDLE`；(c) 测试期间原厂 `WindowsService` 自杀导致进程重启两次（13:14:51、13:24:22），第二次 AMS 自动拉起新 pid 1856 后 13:24:25 自动发现连接 READY、`session: IDLE`（见 §8.4） | `20_6_3_r1_process_restart.txt`、`28_6_3_r1_reboot.txt`、`28_*_status_*.json`、`49_restore_connect.txt` | **PASS** |
| 5 | R1 重新自动连接后再次唤醒 | 每次重连/重启后首次唤醒均创建新 `session_id` READY（`28b`：`session-a9672aaf-…`；`26b`：`session-fab986cf-…`；`23`：`session-4a37fe32-…`、`session-073a88b3-…`） | `28b_*`、`26b_*`、`23_*` | **PASS** |
| 6 | 旧会话全部失效、新连接不自动继承旧 `session_id` | T1 断链/替换/停止均 `retire` 旧 `session_id`；重连后探针重放旧 `wakeup` 被 `stale_session_id` 丢弃（`32_*`）；R1 重连后 `session: ENDED/IDLE`、`session_id` 不沿用 | `32_*`、`23_*`、`41b_*`、`43_*` | **PASS** |
| 7 | 不出现旧会话 READY、不重复启动原厂开麦 | 重连后 R1 `session: ENDED/IDLE`（无自动 READY）；各场景 R1 每次真实唤醒仅一次 `AudioCapture started`/`usc enterASR issued`；断链/重连/会话控制均不调用 `AudioCapture`/`enterASR` | `20_*`、`28_*`、`40c_*`、`41_*` | **PASS** |
| 8 | TV 服务停止/重启清理（阶段一 §4.7-12 补充） | T1 `su 0 runcon … am startservice -a STOP_SERVICE`：T1 `cleanup event=session_ended connectionId=1 session_id=session-fab9… reason=server_stopped wasReady=true`、`r1_ws server stopped`/`r1_discovery server stopped`；R1 `cleanup … reason=connection_closed wasReady=true`、`state=DISCONNECTED`；端口消失；`START_SERVICE` 后 6s R1 自动重连 READY，`session: ENDED`（未恢复） | `27_6_3_tv_service_stop.txt`、`27b_6_3_tv_service_restart.txt`、`27b_status_after_tv_service_restart.json` | **PASS** |

#### C.4 阶段三 §6.4 日志与证据

| 项 | 实际结果 | 证据 | 结论 |
|---|---|---|---|
| 两端可关联日志 | TV 日志含 `module=r1_ws`（connectionId/remote/device_id/handshake）、`module=r1_session`（connectionId/session_id/wakeup_word/wakeup_timestamp/durationMs/resultCode/reason/errorCode）；R1 日志含 `R1_TV_WS`（id/endpoint/device_id）、`R1_TV_AUTO`（round/attempt/linkState）、`R1_TV_SESSION`（connectionId/session_id/wakeup_word/timestamp/audio_format/resultCode/reason）、`R1CLIENT`（wakeup src、AudioCapture、usc enterASR）；`session_id` 与 `device_id` 可跨端关联（注意两端 `connectionId`/`id` 为各自本地计数，不是同一编号） | `docs/evidence/m3-1-d/device/` 全部 `*.txt`/`*.json` | **PASS** |
| 不输出敏感数据 | 日志仅含会话控制标识、固定唤醒词、状态与原因；无音频帧/PCM 内容、无 Token/Cookie/Authorization；PC 探针与桩日志仅协议消息 | 同上 | **PASS** |

#### C.5 阶段一 TV §4.7 12 项真机结果（T1 + PC 探针）

| # | 测试项 | 真机结果 | 证据 | 结论 |
|---|---|---|---|---|
| 1 | WebSocket 未 READY 时收到 `wakeup` | 探针不发送 `hello` 直接发合法 `wakeup`：TV 返回 `{"type":"error","code":"INTERNAL_ERROR","message":"Message not supported"}` 并 Close 1008 `message not supported`；T1 日志 `handshakeComplete=false`、无会话建立 | `30_probe_prehandshake.txt` | **PASS** |
| 2 | WebSocket READY 后收到合法 `wakeup` | 探针 hello→hello.ack→合法 wakeup→收到匹配 `session.ready`；双端真机同（§6.1） | `31_probe_invalid_fields.txt`、`21_*` | **PASS** |
| 3 | `wakeup` 消息字段错误 | 探针：空 `session_id`→`INVALID_SESSION(blank_session_id)`；控制字符 `session_id`→`INVALID_SESSION(session_id_control_chars)`；缺 `wakeup_word`→`INTERNAL_ERROR(invalid_wakeup_word)`；129 字符→`INTERNAL_ERROR(wakeup_word_too_long)`；控制字符→`INTERNAL_ERROR(wakeup_word_control_chars)`；`timestamp=0`/字符串→`INTERNAL_ERROR(invalid_timestamp)`；均不替换连接、不建会话 | `31_probe_invalid_fields.txt`、`31_probe_invalid_fields_t1log.txt` | **PASS** |
| 4 | 重复 `wakeup` | 探针同 `session_id` 重发 → 再次收到同一 `session.ready`；真机连续唤醒同（§6.2-3/4） | `31_probe_invalid_fields.txt`、`22_*`、`24_*` | **PASS** |
| 5 | 会话成功建立并发送 `session.ready` | 真机 + 探针均收到精确 `session.ready` 与 `audio_format`（`pcm_s16le/16000/1/60`） | `21_*`、`31_*`、`40*` | **PASS** |
| 6 | 会话建立失败 / `session.ready` 发送失败 | 真机无法稳定构造发送失败注入（同步发送成功路径）；由 JVM 用例（`readySendFailure…` 系列）覆盖 | — | **NOT CONSTRUCTED（JVM PASS）** |
| 7 | 不同 `session_id` 的隔离 | 探针在 s1 活动时用 s2 `wakeup` → `error SESSION_BUSY "Session already active"`，s1 保持活动；真机非法消息不改变活动会话 | `31_probe_invalid_fields.txt`、`32_probe_stale_after_close.txt` | **PASS** |
| 8 | 旧会话延迟消息 | 探针：s1 结束重连后旧 `wakeup s1` 丢弃（`stale_session_id`）、旧 `audio.playback.done s1` 丢弃且连接保持打开；新 s2 建立后旧 s1 非 wakeup 消息仍丢弃 | `32_probe_stale_after_close.txt`、`32_*_t1log.txt` | **PASS** |
| 9 | 旧会话清理不能影响新会话 | s1 关闭清理后新连接/新会话 s2/s3 正常；连接替换时旧连接关闭不清理新会话；stub/R1 侧同理 | `32_*`、`23_*`、`20_*` | **PASS** |
| 10 | WebSocket 断开后的会话清理 | 探针 s1 断开→T1 `session_ended reason=connection_closed wasReady=true`；真机 disconnect 同 | `32_*_t1log.txt`、`12_*`、`13_*` | **PASS** |
| 11 | 重连后不会恢复旧会话 | 重启/断连重连后 `activeSessionId=-`、`session: ENDED/IDLE`，需新 `wakeup` 才建立 | `13_*`、`26_*`、`28_*`、`49_*` | **PASS** |
| 12 | TV 服务停止后的会话清理 | `STOP_SERVICE` → `session_ended reason=server_stopped`；`START_SERVICE` 重连后不恢复 | `27_*`、`27b_*` | **PASS** |

#### C.6 阶段二 R1 §5.6 12 项真机结果（R1 真机 + 声学唤醒 / stub）

| # | 测试项 | 真机结果 | 证据 | 结论 |
|---|---|---|---|---|
| 1 | TV 未连接时发生原厂唤醒 | R1 断开/暂停状态下**真实声学唤醒**：`wakeup src=bus:小智小智`、`module=tv_session stage=wakeup event=not_sent reason=link_not_ready state=ENDED connectionId=2`；原厂流程照常（`wake ack cue played`、`AudioCapture started`、`mic ACQUIRED`）；重连后不补发（`41b` 无 wakeup/session） | `41_5_6_1_tv_not_connected_wakeup.txt`、`41b_no_replay_after_reconnect.txt` | **PASS** |
| 2 | TV 已连接 READY 时发生原厂唤醒 | 真实声学唤醒在 R1 `state=READY`、连接 `id=2` READY 时：`wakeup sent` → `session.ready` → `session ready`（durationMs=67/151） | `40*`、`21_*` | **PASS** |
| 3 | `wakeup` 消息正常发送 | 日志 `stage=wakeup event=sent connectionId=… session_id=session-<UUID> wakeup_word=小智小智 timestamp=…`，`R1_TV_WS stage=session event=sent len=124`；TV 收到并解析出同 `session_id`/`wakeup_word`/`timestamp` | `21_*`、`40*`、`22_*` | **PASS**（发送失败分支：宿主自测覆盖，真机未构造） |
| 4 | `session.ready` 正常接收 | 真机双端 `session_ready_received` → `stage=session event=ready … audio_format=pcm_s16le/16000Hz/1ch/60ms resultCode=SESSION_READY` | `21_*`、`40*` | **PASS** |
| 5 | `session_id` 匹配与不匹配 | 探针/桩：不匹配 `session.ready`（错 id）→ R1 `session_ready event=ignored reason=session_id_mismatch` 保持 `ESTABLISHING`；错 `sample_rate=8000` → `session_ready event=invalid reason=invalid_sample_rate` 保持 `ESTABLISHING`；匹配后 READY | `42_5_6_r1_stub_edges_r1log.txt`、`42_stub_edges.log` | **PASS** |
| 6 | 重复 `session.ready` | 真机连续唤醒与桩重复 ready：R1 记 `session_ready event=ignored reason=duplicate_ready`，状态不变 | `22_*`、`42_*`、`43_*` | **PASS** |
| 7 | 旧会话消息到达 | 桩 `stale_ready`：旧会话重连后下发旧 `session.ready` → `ignored reason=stale_session_id`；旧 `error` → `ignored reason=no_active_session`；新唤醒新会话正常 READY | `43_*`、`43_stub_stale.log` | **PASS** |
| 8 | 原厂 A4 开麦流程正常 | 声学唤醒 SessionLog：`usc enterASR issued (delay 400ms)`（A4 Hook），同时 `AudioCapture started`、`mic ACQUIRED`、`handshake done -> LISTENING`；A4/UscTap/SessionController/Smali 未改（diff=0） | `40b_*`、`40c_acoustic_sessionlog_excerpt.txt` | **PASS** |
| 9 | 原厂唤醒和 Java WakeupBridge 通知没有互相干扰 | 同一次声学总线事件：`WakeupBridge` `[wakeup-bus] notifyMsg … key=wakeup` → `SessionController` `wakeup src=bus:…`（原厂流程）与 `module=tv_session stage=wakeup event=sent`（TV 会话）均正常完成；双方无共享状态、互不阻断；测试中 SessionController 的 xiaozhi 云端会话与 TV 会话各自独立结束/保持 | `40*`、`40c_*`、`41_*` | **PASS** |
| 10 | WebSocket 断开后的会话失效 | `op=tvws disconnect`/T1 停止/TV 重启/stub 关闭：R1 `cleanup event=session_ended … reason=link_closing/connection_closed wasReady=true/false`，`session: ENDED`，旧 `session_id` 进失效历史 | `12_*`、`25_*`、`26_*`、`27_*`、`41_*`、`43_*` | **PASS** |
| 11 | 自动重连后不恢复旧会话 | 断连/重启/替换后重连 `state=READY` 但 `session: ENDED/IDLE`，不自动发送 `wakeup`、不恢复旧 `session_id` | `20_*`、`23_*`、`26_*`、`27b_*`、`28_*`、`41b_*` | **PASS** |
| 12 | 连续多次唤醒时会话隔离正确 | 活动会话重复唤醒复用 `session_id` 并重发；建立中重复唤醒 `state=ESTABLISHING` 重发；失败（TV error）后新唤醒新 `session_id` READY；多次跨连接唤醒产生互不相同的 `session_id`，`retiredSessionIds` 递增，旧 ID 不复用 | `22_*`、`24_*`、`42_*`、`23_*` | **PASS** |

### 10.4 D. 遗留问题

- **OpusCodec native 初始化失败（既有、未修复/未绕过）**：真机 R1 启动日志仍为 `mirror so -> /data/local/tmp failed … Permission denied`、`r1client not installed`、`opus init failed`（`UnsatisfiedLinkError: No implementation found for … nativeEncoderCreate`）；`files/r1client.log` 13:18:40 记录 `so load FAIL … couldn't map "/data/data/com.phicomm.speaker.device/files/libr1opus.so"`、`opus init FAILED`。本阶段未传输 PCM，会话控制不依赖 Opus；本次声学唤醒运行中 `pending-flush` NPE 未出现（`flush pending: empty`），但启动初始化失败仍在，属独立遗留，进入依赖完整音频会话阶段前必须单独解决。
- **R1 偶发系统失联观察项（M3-1-C 遗留）**：本次真机期间未出现 ping 通而 adb/WS 整体失联；但原厂 `WindowsService.onUnbind→stopSelf→onDestroy→killProcess` 导致应用进程两次自行结束（13:14:51 AMS 报 `Service crashed 2 times, stopping` 未自动拉起；13:24:22 AMS 1s 后自动拉起并自动重连 READY）。属原厂应用行为（`uni_smali/.../WindowsService.smali` 第 26～43 行），非 M3-1-D 修改范围，触发条件未确认，列为观察项。
- **WebConsole `op=tvws` 安全边界**：R1 调试入口发布前必须关闭/移除，未处理；本次经 `adb forward` 访问回环 8088，未改变权限模型。
- **未构造真机项**：TV `session.ready` 发送失败注入（JVM 覆盖）；R1 `wakeup` 发送失败注入（宿主自测覆盖）。
- **真机唤醒方式说明**：真实原厂唤醒由 R1 播放本地唤醒词音频触发原厂 USC 引擎声学识别完成（经过完整原厂引擎与 msgcenter 总线、`WakeupBridge`、A4），不是人工发声；若需纯人工发声复核可另行安排（不改变当前会话控制结论）。
- 其它：设备配对/认证未定；R1 Wi-Fi 关闭/恢复与路由器重启仍未执行；`wakeup` 无 TTL、无独立会话建立超时（协议 §5.6.5 既定）；R1 第一版不实现主动结束会话（协议 §5.6.6）。

### 10.5 E. 最终结论

- **M3-1-D 会话控制功能**：**通过**。TV 端阶段一（含 `wakeup_word` 校验补齐、日志模板缺陷修复）与 R1 端阶段二完成，JVM 145 套件/1998 用例、assemble/lint、R1 宿主自测 118/118 与构建/Janus/APK 完整性 PASS；双端真机 §6.1～§6.4 全部场景及各阶段真机项（除 §10.4 两项不可稳定构造的失败注入分支外）均 PASS，`session_id` 两端一致、会话严格隔离、断连/重启/停止清理与重连不恢复均经真机验证。
- **原厂唤醒流程**：**通过**。R1 真实原厂唤醒引擎（msgcenter `key=wakeup`）经 `WakeupBridge` 同时驱动原厂 `SessionController` 与 TV 会话控制，A4 `usc enterASR` 按原延迟触发，`AudioCapture`/开麦/握手流程正常；TV 未连接时唤醒不发送 `wakeup` 且不影响原厂开麦；会话控制不触发录音/开麦/ASR。
- **完整音频链路**：**尚未实施**。PCM 上行、Opus 编解码（既有 `OpusCodec` 初始化失败仍存在）、TV VAD、ASR、命令执行、`audio.play`/提示音、TTS 与音频播放均不在 M3-1-D 范围，不得以本次结论表述音频会话完整可用。M3-1 整体未完成，M3-1-E 全面联调验收待 M3-1-D 验收确认后开展；M5 冻结不变。
