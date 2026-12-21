# M3-0 TV 项目基线检查报告

- **阶段**：M3-0 项目基线与实施准备（TV 项目侧）
- **依据**：`M3_Master_Taskbook.md` M3-0 节、`AGENTS.md`、`docs/PROJECT_STATUS.md`
- **范围**：仅 TV 项目（`VoiceControlTVbyMSD`）。R1 项目基线检查不在本报告范围内。
- **日期**：2026-12-20
- **修订**：V1.2 细节补充（2026-12-21）：冻结中断回执（`status=interrupted`）、重复 `request_id` 去重与协议冲突、fallback 防递归、`session_id` 携带/校验四项协议细节（协议 §7.3/§7.4/§7.6/§7.9），§1.3、§7 同步。V1.2（2026-12-21）：记录 M3 音频反馈方案设计变更（TV→R1 取消 TTS PCM 下行，改为固定提示音 ID 本地播放；见 §1.3），同步 §1、§5、§6、§7、§8 规划性内容；V1.0 基线检查内容与数字不变。V1.1（2026-12-20）：新增 §1.1 M3-0 验收结论与 §1.2 M3 实施例外决议（项目负责人批准）；V1.0 基线检查内容与数字不变。
- **性质**：只读检查 + 构建/单测复验；未修改任何运行时代码。

---

## 1. 结论

TV 项目具备开始 M3 集成开发的条件：

- `:tv` 模块可独立正常构建（`assembleDebug` 通过）并通过全部单元测试（134 套件 / 1889 用例，0 失败 0 错误）。
- 统一输入入口、任务状态观察、前台服务生命周期、HTTP 服务隔离边界均已确认，R1 集成不需要改动 M4/M5 内部实现。
- 改动边界明确：M3 新增能力全部以新增模块/适配器方式接入，经既有统一输入契约进入 M4/M5。
- 未确定事项集中在 §7（ASR 服务商、WebSocket 端口与库选型等；TTS 服务商事项已随 2026-12-21 音频反馈方案变更取消，见 §1.3），均为 M3-1/M3-4/M3-5 开工前决策项，不阻塞基线确认。

### 1.1 M3-0 验收结论（2026-12-20，正式记录）

- TV 侧 M3-0 基线检查**通过**：`:tv:assembleDebug` 构建成功；单元测试 134 个测试套件 / 1889 个测试用例全部通过（0 失败 0 错误，2026-12-20 基线 UP-TO-DATE 复用，证据见 §9）。
- 已确认 M3 接入**不需要修改 M4/M5 已有内部实现**（依据 §2～§6、§8）。
- 依据 §1.2 的实施例外决议，**M3-1 可以在批准的实施例外范围内启动**。
- 本节仅补充验收结论，不改变 V1.0 基线检查的事实与数字。

### 1.2 M5 冻结与 M3 实施例外（负责人决议，2026-12-20）

**决议：批准 M3 作为独立跨设备集成项目的实施例外，但不解冻 M5。** M5 研发冻结（见 `M5_Freeze_Report.md`）继续有效，本例外不构成 M5 整体解冻。

例外允许的工作范围（仅限以下新增能力）：

1. 新增 WebSocket Server 及其连接管理能力。
2. 新增 UDP 自动发现服务。
3. 新增 R1 设备连接状态管理。
4. 新增 R1 音频会话管理所需的独立组件。
5. 将 R1 ASR 识别结果接入现有 `InputEventProcessor`。
6. 新增命令执行状态观察及 TTS 反馈所需的独立组件。
7. 为上述能力增加必要的配置、测试和依赖装配。

严格限制：

1. 不修改 M4 意图解析器的既有内部实现。
2. 不修改 M5 已完成辅助器的内部实现和既有设计。
3. 不以 M3 为理由重构、清理或重新设计 M5。
4. 如发现必须修改 M4/M5 内部实现才能完成 M3，应先提交原因、影响范围和替代方案，等待项目负责人单独批准。
5. M5 原有冻结规则（`M5_Freeze_Report.md`）继续有效；M3 例外不得用于向 M5 交付物扩展能力或变更冻结契约。

### 1.3 V1.2 设计变更：TV→R1 音频反馈改为本地提示音（2026-12-21）

经双方确认（2026-12-21），M3 第一版 TV→R1 音频反馈方案变更（协议文档 `R1-TV_Communication_Design_V1.md` V1.2 第七章、任务书 V1.2）：

1. 取消 TV 端 TTS 合成与 TTS PCM 下行（原 `tts.start` / `tts.end` / `tts.playback.done` 流程第一版不再使用）。
2. 改为 TV 发送 `audio.play`（固定提示音音频 ID），R1 从本地音频目录查找并播放，完成后回传 `audio.playback.done`；播放失败使用统一错误消息（`AUDIO_PLAYBACK_FAILED`）并关联 `request_id`。
3. 音频 ID 第一版：`connected` / `command_success` / `command_failed` / `unknown_command` / `processing`（可选）/ `unknown_audio`（保底）。`command_success` 只表示指令执行流程完成，不代表已验证目标应用业务状态；`Accepted` 只表示进入处理队列。
4. 本地音频分核心目录（R1 应用私有目录，首次启动从 APK assets 初始化，至少含 `unknown_audio.wav`）与扩展目录（建议 `/sdcard/R1Voice/audio/`，ADB 推送）；查找顺序扩展 → 核心 → `unknown_audio` 回退；扩展音频不得覆盖核心保底音频；文件查找禁止路径穿越。
5. 播放打断采用最新请求优先；被打断的旧请求不得回报为正常完成。
6. 上行 PCM 格式、二进制帧结构、VAD 与会话语义不变；自动发现与自动连接设计（协议第十六章、任务书第十一章）不变；M5 冻结不变。

V1.2 细节补充（2026-12-21，经双方确认）：在上述变更基础上冻结四项协议细节，不扩大变更范围、WebSocket 应用协议版本仍为 V1——①被打断请求以 `audio.playback.done` `status=interrupted`（关联原 `request_id`）回执，不得使 TV 误判新请求完成；②重复 `request_id` 去重：不重复播放，相同 `request_id` 不同 `audio_id` 视为协议冲突；③fallback 只执行一次，`unknown_audio.wav` 自身缺失或无法播放时直接回 `AUDIO_PLAYBACK_FAILED`；④`audio.play` 的 `session_id` 携带与校验规则（`request_id` 标识播放请求、`session_id` 标识所属语音会话）。详见协议 §7.3/§7.4/§7.6/§7.9。

变更原因：当前语音管家不负责观察目标应用的实际业务执行结果；TV 需要反馈的是少量固定状态短语，没有必要为其建设 TTS 与 PCM 下行链路；音频文件放 R1 本地，后续可通过 ADB 推送扩展。

对 §1.2 例外范围的说明：例外第 6 项「新增命令执行状态观察及 TTS 反馈所需的独立组件」中的反馈形态随本变更调整为「本地提示音反馈」（命令结果 → audio_id 映射与 `audio.play` 下发组件）；该调整不扩大例外范围，仍属反馈所需独立组件，不修改 M4/M5 内部实现，§1.2 决议原文保持不变。

---

## 2. 统一输入体系检查

### 2.1 InputEventProcessor 接入方式（已确认）

位置：`tv/src/main/java/com/msd/voicecontroltvbymsd/input/InputEventProcessor.kt`

- 接入调用：`suspend fun process(event: UnifiedInputEvent): InputProcessResult`。
- 内部链路：补 `receivedAtMs` → 语音来源且 `isFinal` 时触发 `onFinalVoiceEvent` 回调 → `InputEventValidator.validate` → `IntentParser.parse` → 构造 `CommandRequest` → `CommandDispatcher.submit`。
- 返回 `InputProcessResult` 四态：
  - `Accepted(eventId, taskId, state, requiresConfirmation)` —— **taskId 即 M3-5 观察任务终态的凭据**；
  - `Duplicate(eventId, taskId, state)`；
  - `Rejected(eventId?, errorCode, message, ...)`；
  - `QueueFull(eventId, message)`。
- 另暴露只读代理：`task(taskId)`、`confirm(taskId, approved)`、`queueStatus()`。
- 事件契约：`UnifiedInputEvent(eventId, sourceType, sourceId, text, timestampMs, receivedAtMs, isFinal, protocolVersion=1, metadata)`。`text` 必须是**来源侧已完成的最终识别文本**——R1 语音链路中即 ASR 输出文本，TV 侧不需要为 R1 修改该契约。
- 生产装配点：`AppContainer.init` 中 `InputEventProcessor(parser=intentParser, dispatcher=dispatcher, onFinalVoiceEvent=...)`。

### 2.2 R1 接入的已知缺口（M3-4 实施）

- `InputSourceType` 枚举现为 `MANUAL / MOBILE_TEXT / MOBILE_ASR / TV_MIC_ASR / EXTERNAL_ASR / MINA`，**无 `R1_AUDIO`**。
- `InputEventProcessor.isVoiceSource` 语音来源白名单**不含** R1_AUDIO；新增后 `onFinalVoiceEvent`（当前为频道采集停止回调）才会对 R1 生效。
- 按 `AGENTS.md` §6.1 约束：新增 R1 输入来源时必须检查**所有**输入来源判断逻辑（枚举、`isVoiceSource`、HTTP 协议 `sourceType` 校验、去重维度、诊断展示）。属 M3-4 任务，本阶段不动。

---

## 3. CommandDispatcher 任务状态观察方式（已确认）

位置：`tv/src/main/java/com/msd/voicecontroltvbymsd/dispatcher/CommandDispatcher.kt`

- 唯一任务历史观察面：`val tasks: StateFlow<List<CommandTask>>`（只读快照列表）；单任务查询 `task(taskId)`。
- 任务状态机 `CommandTaskState`：`RECEIVED / QUEUED / PARSING / WAITING_FOR_CONFIRMATION / EXECUTING / DONE / FAILED / CANCELLED`。
- 辅助操作：`confirm(taskId, approved)`、`cancel(taskId)`、`queueStatus()`、`close()`。
- M3-5 结果观察方案（建议，不改变调度语义）：
  1. 以 `InputProcessResult.Accepted.taskId` 为凭据；
  2. collect `dispatcher.tasks` 按 `taskId` 过滤，或对 `task(taskId)` 轮询，取终态 `DONE / FAILED / CANCELLED`；
  3. `WAITING_FOR_CONFIRMATION` 时经 `confirm()` 走确认（高风险动作）。
- 观察保持只读，不新建命令执行体系（任务书 §6.1 约束 5）。
- 关联债务：DEBT-33（`cancel()` 不能取消 EXECUTING）——语音「取消」场景在 M3-5 设计时须考虑。

---

## 4. AssistantForegroundService 生命周期管理方式（已确认）

位置：`input/service/AssistantForegroundService.kt`、`input/service/AssistantServiceController.kt`、`app/AssistantApplication.kt`

- 服务职责：仅承载 HTTP Server 前台化。API 24/25 `startService`、API 26+ `startForegroundService`；**先 `startForeground` 再异步启动服务器**；`START_NOT_STICKY`；`onDestroy` 请求停止；通知含停止动作。
- 状态机：`AssistantServiceController` 由 `AssistantApplication` 以进程级 lazy 持有（服务销毁不重建）；`state: StateFlow<AssistantServiceState>`（STOPPED/STARTING/RUNNING/STOPPING/FAILED + port）；start/stop 幂等，`Mutex` 串行化。
- M3 WebSocket Server 承载方式（建议，M3-1 细化）：由 `AssistantServiceController` 同级新增**独立**的 WebSocket 生命周期组件（独立状态 StateFlow、独立 start/stop 互斥），不并入 `HttpServerLifecycle`/`AssistantServiceState`，满足「WebSocket Server 与现有 HTTP 服务的启动、停止和异常状态应独立管理」（AGENTS.md §6.1）。前台服务作为共同宿主，仍不绑定 MainActivity。

---

## 5. WebSocket Server 与 TvHttpServer 隔离方案（已确认）

- 现状：`TvHttpServer` 为 NanoHTTPD（`org.nanohttpd:nanohttpd:2.3.1` 核心，**无 websocket 子模块**）；默认端口 `18080`（`HttpServerConfig.DEFAULT_PORT`，SharedPreferences `assistant_http` 可覆盖）；由 `AppContainer` 实现 `HttpServerLifecycle` 并装配。
- 隔离方案（M3-1 按此实施）：
  1. **独立进程内组件**：新增 R1 WebSocket Server 类（协议路径 `ws://TV_IP:PORT/api/v1/r1/audio`，见 `R1-TV_Communication_Design_V1.md` §2.2），不修改 `TvHttpServer` 与 `MOBILE_TV_HTTP_PROTOCOL.md` 覆盖的任何接口。
  2. **独立端口**：WebSocket 端口与 18080 不同（具体值见 §7 待确认 1）。
  3. **独立生命周期与状态**：启动失败、断连、清理互不影响 HTTP 服务（任务书 §6.1 约束 8：不得因 R1 通信异常导致手机伴侣现有服务停止）。
  4. **同一装配点**：仍由 `AppContainer` 构造注入，保持「唯一依赖装配点」原则；不复用 HTTP 的 Token 鉴权（M3 第一版可信局域网，见 §7 待确认 5）。
  5. **会话/音频处理独立**：`R1AudioSessionManager`、帧解析、VAD、ASR/提示音反馈组件均不进入 `input/http/` 包。

---

## 6. ASR / TTS 抽象接口现状与所需抽象（已确认）

- 现状：TV 代码中**不存在**任何 ASR 服务接入、TTS 服务接入、VAD 实现。`parser/normalize/AsrCorrectionDictionary.kt` 是 M4 文本纠错词典，不是 ASR 接入。
- M3 需新增的抽象（接口先行，实现可 Fake 起步）：

| 抽象 | 阶段 | 最小契约方向 |
|---|---|---|
| `VadDetector`（VAD 接口） | M3-3 | 输入 PCM 片段 → 语句结束判定；具体形态按协议文档 §1.2/§VAD 章节实施 |
| `AsrProvider` | M3-4 | 语句音频（可适配格式）→ 识别文本；失败/超时/空结果显式建模；输出文本封装为 `UnifiedInputEvent(sourceType=R1_AUDIO)` |
| 提示音反馈（V1.2，替代原 `TtsProvider`/应答文本生成） | M3-5 | 命令终态（§3 观察）→ audio_id 映射 → `audio.play` 下发；`audio.playback.done`/错误回执与超时处理；不反向调用 Parser/Dispatcher 内部实现 |

- 约束：正式 ASR 服务商未定前用 Fake 实现 M3-3 开发（任务书 §7.1）；M3-5 提示音反馈不依赖 TTS 服务商（V1.2，任务书 §7.2 已取消该项）；正式 ASR 接入由 TV 项目负责。

---

## 7. 当前尚未确定的技术问题清单

| # | 问题 | 影响 | 决策时点 |
|---|---|---|---|
| 1 | WebSocket 服务端口与认证（协议文档仅给路径 `/api/v1/r1/audio`，PORT 未定；第一版可信局域网） | M3-1 | M3-1 开工前（跨项目共同确认） |
| 2 | WebSocket 库选型：`nanohttpd-websocket 2.3.1`（与现有同源、改动最小）vs 独立库；须按 AGENTS.md §3 核对 API 24/25、传递依赖、APK 体积 | M3-1 | M3-1 开工前 |
| 3 | ASR 服务商、接口与认证（正式接入前用 Fake ASR） | M3-4 | M3-4 开工前 |
| 4 | TTS 服务商与输出格式：**已取消**（V1.2，2026-12-21，反馈改为本地提示音；未来需要动态语音应答时再按任务书 §5.4 立项） | —— | 已关闭 |
| 5 | `R1_AUDIO` 加入 `InputSourceType` 的影响面清单（枚举、`isVoiceSource`、HTTP 协议校验、去重、诊断） | M3-4 | M3-4 设计期 |
| 6 | WebSocket 生命周期组件与 `AssistantServiceController` 的宿主集成形态（§4 建议） | M3-1 | M3-1 设计期 |
| 7 | 语音「执行中取消」依赖 DEBT-33（EXECUTING 不可取消） | M3-5 | M3-5 设计期评估，不擅自改 Dispatcher 语义 |
| 8 | 唤醒预缓冲、异常恢复等联调验证项（任务书 §7.4/§7.5） | M3-1/M3-2 联调 | 联调时 |
| 9 | M5 冻结期与 M3 实施的关系：M3-1 起是否解冻或批准例外 | 全部后续阶段 | **已决议（2026-12-20，项目负责人）：批准 M3 实施例外、不解冻 M5，见 §1.2** |
| 10 | R1 提示音音频资产与播放能力（建议 WAV PCM S16LE 16kHz 单声道，待 R1 真机验证）；核心/扩展音频目录与 ADB 推送流程 | M3-5 | M3-5 开工前（R1 项目确认） |
| 11 | `audio.playback.done` 状态定义与中断回执：**已冻结（2026-12-21 细节补充）**——`status=ok/interrupted`、`played=requested/fallback`，中断回执为 `status=interrupted`；重复 `request_id` 去重、fallback 防递归、`session_id` 规则同时冻结（协议 §7.4/§7.6/§7.9） | —— | 已关闭 |

---

## 8. 接口及依赖清单（TV 侧）

### 8.1 TV 复用的既有接口（不修改）

| 接口/类 | 位置 | M3 用途 |
|---|---|---|
| `UnifiedInputEvent` + `InputSourceType` | `input/model/` | R1 识别文本入口载体；M3-4 增加 `R1_AUDIO` |
| `InputEventProcessor.process/task/confirm/queueStatus` | `input/InputEventProcessor.kt` | 统一输入入口与确认 |
| `InputProcessResult.Accepted.taskId` | 同上 | M3-5 任务终态观察凭据 |
| `CommandDispatcher.tasks/task` | `dispatcher/` | 只读任务状态观察 |
| `AssistantServiceController.state` | `input/service/` | 前台服务状态参考 |
| `AppContainer` | `app/` | 新组件装配点 |

### 8.2 M3 新增模块（规划，按阶段落地）

| 模块 | 阶段 | 依赖的既有组件 |
|---|---|---|
| R1 WebSocket Server + 协议消息处理 | M3-1 | 前台服务宿主、AppContainer |
| 音频帧解析/有界缓冲 | M3-2 | M3-1 连接层 |
| `R1AudioSessionManager` + VAD 接口 | M3-3 | M3-2；`InputEventProcessor` |
| `AsrProvider` + 格式适配 + `R1_AUDIO` 来源 | M3-4 | M3-3；`InputEventProcessor` |
| 结果观察 + audio_id 映射 + `audio.play` 下发（V1.2） | M3-5 | M3-1/M3-3/M3-4；`CommandDispatcher` |

### 8.3 新增第三方依赖（待批准）

- WebSocket 服务端库（候选见 §7 待确认 2）。当前依赖：NanoHTTPD 2.3.1、Kotlinx Coroutines 1.7.3、ZXing 3.5.4、AndroidX 系列；无 WebSocket/音频编解码依赖。

---

## 9. 构建与验证结果

| 验证 | 命令 | 结果 |
|---|---|---|
| 构建 | `.\gradlew.bat :tv:assembleDebug --no-daemon --console=plain` | **BUILD SUCCESSFUL**（32 tasks up-to-date，基线代码无变更） |
| 单元测试 | `.\gradlew.bat :tv:testDebugUnitTest --no-daemon --console=plain` | **BUILD SUCCESSFUL**；`tv/build/test-results` 实测 134 套件 / 1889 用例，0 失败 0 错误（与 2026-12-20 基线一致，UP-TO-DATE 复用） |
| 真机验证 | —— | 未验证（M3-0 为基线检查，无运行时改动，不需要真机） |

验收门槛核对（任务书 M3-0）：TV 项目能独立正常构建 ✅；TV 侧改动边界已明确（§5、§8）✅。R1 项目侧基线检查由 R1 项目单独执行，不在本项目范围。
