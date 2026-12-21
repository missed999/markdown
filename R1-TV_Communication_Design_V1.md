# R1-TV 音频通信协议设计文档

- **协议名称**：R1-TV Audio Protocol
- **协议版本**：V1.2（WebSocket 应用协议版本仍为 V1，消息 `version: 1`）
- **适用项目**：Android TV 语音管家 + Phicomm R1 音箱
- **通信方式**：WebSocket
- **设计目标**：实现一次唤醒、连续多轮语音指令交互
- **文档修订**：
  - V1.2（2026-12-21，经双方确认的协议变更）：TV→R1 音频反馈方案变更——取消第一版 TTS PCM 下行（`tts.start` / `tts.end` / `tts.playback.done` 及 TTS 二进制音频帧第一版不再使用），改为 TV 发送 `audio.play`（固定提示音音频 ID），R1 从本地音频目录查找并播放，完成后回传 `audio.playback.done`；第七章重写，新增音频 ID 定义、本地音频目录与查找/fallback 规则、播放打断（最新请求优先）规则。R1→TV PCM 上行格式、二进制帧结构、VAD 与会话语义不变；自动发现与自动连接（第十六章）不变。变更原因见第七章修订说明。
  - V1.2 细节补充（2026-12-21，经双方确认）：只冻结音频反馈四项协议细节，不改变 V1.2 已确认内容，WebSocket 应用协议版本仍为 V1——①被打断请求以 `audio.playback.done` `status=interrupted`（关联原 `request_id`）回执（§7.4/§7.6）；②重复 `request_id` 去重与协议冲突处理（§7.9）；③fallback 只执行一次、`unknown_audio.wav` 自身缺失或无法播放时直接报错（§7.2/§7.5）；④`audio.play` 的 `session_id` 携带与校验规则、`request_id` 与 `session_id` 职责区分（§7.3）。
  - V1.1（2026-12-20，经项目负责人批准）：新增第十六章「设备发现与自动连接」，属**经批准的协议扩展**；当时第一～十五章冻结内容（含第七章 TTS 播放完成语义）保持不变，WebSocket 应用协议版本仍为 V1（消息 `version: 1`）。

---

# 一、设计目标

本协议用于建立 Phicomm R1 音箱与 Android TV 语音管家之间的音频通信通道。

整体采用轻量化架构：

- R1 负责原厂唤醒词监听、录音采集、PCM 音频上传、接收提示音播放指令并播放本地提示音（V1.2）。
- TV 负责语音会话管理、VAD 语音端点检测、ASR 语音识别、M4 意图解析、M5 命令执行及提示音反馈下发（V1.2 起不含 TTS 合成）。
- R1 不参与 ASR、意图解析和命令执行，也不依赖任何大语言模型或小智服务端。
- TV 根据实际 ASR 服务商的要求，负责音频格式转换和编码，包括 Opus 编码等。

核心目标是：

**R1 被唤醒后进入持续录音状态，允许用户连续下达多条语音指令。每条指令处理完成并播报后，自动恢复监听，不需要再次唤醒。只有 TV 判断整个会话结束时，才通知 R1 停止录音并恢复原厂唤醒监听。**

# 二、总体架构

## 2.1 设备职责

### R1 音箱

R1 负责：

1. 保留原厂唤醒词监听功能。
2. 监听原厂唤醒事件。
3. 被唤醒后通知 TV。
4. 根据 TV 的确认开始录音。
5. 持续采集并发送 PCM 音频。
6. 接收 TV 下发的提示音播放指令（audio.play，V1.2）。
7. 按音频 ID 查找本地音频文件并播放（含 unknown_audio 回退）。
8. 向 TV 回传播放完成回执（audio.playback.done）。
9. 接收 TV 的休眠通知。
10. 停止录音、释放录音资源并恢复原厂唤醒监听。

R1 不负责：

- VAD 语音端点检测。
- ASR 语音识别。
- 中文意图解析。
- TV 命令执行。
- TTS 合成。
- ASR 服务商音频格式适配。

### TV 语音管家

TV 负责：

1. 接收 R1 唤醒通知。
2. 创建和管理语音会话。
3. 接收 R1 持续发送的 PCM 音频。
4. 使用本地 VAD 检测语句结束。
5. 缓存当前语音片段。
6. 将语音转换成 ASR 服务商要求的格式。
7. 上传 ASR 并接收识别结果。
8. 将识别文本交给现有 M4 意图解析模块。
9. 将解析结果交给现有 M5 命令执行模块。
10. 根据命令执行结果映射提示音音频 ID（V1.2）。
11. 向 R1 发送提示音播放指令（audio.play）。
12. 等待 R1 回传播放完成回执（audio.playback.done）。
13. 恢复监听下一条语音指令。
14. 判断整个会话是否结束，并通知 R1 休眠。

## 2.2 通信结构

R1 主动连接 TV 的 WebSocket 服务。

建议 WebSocket 地址：

`ws://TV_IP:PORT/api/v1/r1/audio`

通信使用一个 WebSocket 长连接，同时承载两个逻辑通道：

| 通道 | 数据格式 | 用途 |
|---|---|---|
| 控制通道 | JSON 文本消息 | 唤醒、会话状态、播放控制、休眠等 |
| 音频通道 | 二进制消息 | R1 上传 PCM（V1.2 起 TV→R1 无音频下行，见 §4.2 与第七章） |

不使用 Base64 将音频嵌入 JSON，避免额外的数据膨胀和内存开销。

TV 端 WebSocket 服务必须由独立的后台服务或会话管理组件承载，不依赖 MainActivity 的生命周期。

# 三、连接与初始化

## 3.1 建立 WebSocket 连接

R1 主动连接 TV。

第一版采用局域网内 WebSocket 通信。

连接成功后，双方通过 JSON 消息交换设备信息和协议版本。

## 3.2 设备注册消息

R1 → TV：

```json
{
  "type": "hello",
  "protocol": "r1-tv-audio",
  "version": 1,
  "device_id": "r1-001",
  "device_name": "R1 Speaker"
}
```

TV → R1：

```json
{
  "type": "hello.ack",
  "version": 1,
  "status": "ok",
  "device_id": "tv-001"
}
```

如果协议版本不兼容，TV 返回：

```json
{
  "type": "error",
  "code": "UNSUPPORTED_VERSION",
  "message": "Protocol version not supported"
}
```

协议版本不兼容时，R1 不应进入音频会话。

# 四、音频格式约定

## 4.1 R1 上传音频格式

第一版固定 R1 上传 PCM 格式，不由 R1 根据 ASR 服务商调整。

| 参数 | 固定值 |
|---|---|
| 编码 | PCM |
| 采样率 | 16000 Hz |
| 声道 | 单声道 |
| 位深 | 16 bit |
| 字节序 | Little Endian |
| 帧时长 | 60 ms |
| 每帧大小 | 1920 bytes |

计算：

`16000 × 0.06 × 1 × 2 = 1920 bytes`

优先复用 R1 现有 AudioCapture 的统一 PCM 输出，不直接传输未经统一处理的 HAL 多声道原始数据。

## 4.2 TV→R1 音频反馈（V1.2 变更）

V1.0/V1.1 原定义「TV 下发 TTS 统一 PCM 音频」（PCM S16LE、16kHz、单声道）。

自 V1.2 起**取消 TV→R1 的 TTS PCM 音频下行**。

TV→R1 的音频反馈改为：TV 发送 `audio.play` 控制消息（携带固定提示音音频 ID），R1 从本地音频目录查找对应文件并播放（见第七章）。WebSocket 二进制音频帧在第一版仅用于 R1→TV 上行。

R1 本地提示音文件建议统一为：WAV 封装、PCM S16LE、16000 Hz、单声道。若 R1 现有播放器能力或硬件限制与此不符，须在实施前真机验证并在文档中记录，不得未经验证宣称已支持。

## 4.3 ASR 音频格式适配

R1 上传固定 PCM。

TV 根据当前 ASR 服务商的要求完成音频转换。

例如：

- PCM 原始音频。
- WAV 封装。
- Opus 编码。
- 其他服务商要求的音频格式。

音频适配属于 TV 内部功能，不属于 R1 与 TV 的通信协议职责。

后续可以通过配置切换 ASR 服务商对应的音频格式和编码参数，不要求修改 R1 固件或通信协议。

# 五、控制消息定义

所有控制消息采用 JSON 文本消息，使用 `type` 字段标识消息类型。

除连接初始化消息外，所有会话相关消息都必须携带 `session_id`。

## 5.1 唤醒通知 wakeup

R1 检测到原厂唤醒词后，向 TV 发送：

R1 → TV：

```json
{
  "type": "wakeup",
  "session_id": "session-20261216-0001",
  "wakeup_word": "小智小智",
  "timestamp": 1797418800000
}
```

TV 收到后：

1. 检查当前是否已经存在活动会话。
2. 创建新的语音会话。
3. 初始化 VAD 和音频缓存。
4. 准备接收 PCM。
5. 向 R1 返回 `session.ready`。

第一版不支持多个并发语音会话。

## 5.2 会话就绪 session.ready

TV → R1：

```json
{
  "type": "session.ready",
  "session_id": "session-20261216-0001",
  "audio_format": {
    "codec": "pcm_s16le",
    "sample_rate": 16000,
    "channels": 1,
    "frame_duration_ms": 60
  }
}
```

R1 收到 `session.ready` 后：

1. 启动录音采集。
2. 持续向 TV 发送 PCM 二进制音频帧。
3. 进入持续录音状态。

R1 只有收到 `session.ready` 才开始正式上传音频。

## 5.3 会话状态 session.state

TV 可以向 R1 发送状态通知：

```json
{
  "type": "session.state",
  "session_id": "session-20261216-0001",
  "state": "listening"
}
```

状态定义：

| 状态 | 含义 |
|---|---|
| `listening` | TV 正在监听用户语音 |
| `processing` | TV 正在处理当前语音指令 |
| `speaking` | TV 播报阶段：已发送 audio.play，等待 R1 播放完成（V1.2） |
| `sleeping` | TV 正在结束会话 |

R1 不负责判断语音是否结束，也不根据自身 VAD 决定停止录音。

## 5.4 结束会话 session.sleep

当 TV 判断整个会话结束时，向 R1 发送：

TV → R1：

```json
{
  "type": "session.sleep",
  "session_id": "session-20261216-0001",
  "reason": "idle_timeout"
}
```

R1 收到后：

1. 停止 PCM 采集。
2. 停止音频发送。
3. 释放录音资源。
4. 清理本地音频缓冲区。
5. 恢复原厂唤醒词监听。
6. 返回待机状态。

R1 → TV：

```json
{
  "type": "session.sleep.ack",
  "session_id": "session-20261216-0001",
  "status": "ok"
}
```

`reason` 第一版定义：

| 值 | 含义 |
|---|---|
| `idle_timeout` | 会话空闲超时 |
| `max_session_duration` | 超过最大会话时长 |
| `user_cancelled` | 用户主动取消 |
| `tv_shutdown` | TV 服务准备关闭 |

`session.sleep` 是真正停止录音并结束整个会话的指令。

它不能与单条语音结束混为一谈。

## 5.5 错误消息 error

出现协议或会话错误时，可以使用统一错误消息：

```json
{
  "type": "error",
  "session_id": "session-20261216-0001",
  "code": "INVALID_SESSION",
  "message": "Session not found"
}
```

第一版建议至少定义：

| 错误码 | 含义 |
|---|---|
| `UNSUPPORTED_VERSION` | 协议版本不支持 |
| `INVALID_SESSION` | 会话不存在或已失效 |
| `INVALID_AUDIO_FRAME` | 音频帧格式错误 |
| `AUDIO_FORMAT_MISMATCH` | 音频格式不匹配 |
| `TTS_PLAYBACK_FAILED` | R1 播放失败（历史 TTS 流程保留；V1.2 起提示音播放失败使用下一行） |
| `AUDIO_PLAYBACK_FAILED` | R1 提示音播放失败（含 unknown_audio 回退也无法播放；V1.2 新增） |
| `SESSION_BUSY` | 已存在活动会话 |
| `INTERNAL_ERROR` | 内部错误 |

# 六、二进制音频帧格式

> **V1.2 注**：TV→R1 的 TTS PCM 下行已取消（见第七章）；第一版二进制音频帧仅用于 R1→TV 上行。本章帧结构、帧头、序号、时间戳定义保持不变，「两个方向共用帧头」及 TTS 相关表述保留用于未来扩展，本章其余内容不因 V1.2 修改。

## 6.1 设计原则

R1 上传 PCM 和 TV 下发 TTS 均使用 WebSocket 二进制消息。

两个方向共用同一种帧头结构。

音频格式由连接初始化或 TTS 开始消息声明，二进制帧中不重复携带采样率、声道等信息。

## 6.2 帧结构

每个二进制消息采用以下结构：

| 字段 | 长度 | 类型 | 说明 |
|---|---:|---|---|
| sequence | 4 bytes | uint32 | 音频帧序号 |
| timestamp_ms | 8 bytes | uint64 | 单调时钟时间戳 |
| payload_length | 4 bytes | uint32 | PCM 数据长度 |
| payload | 可变 | bytes | PCM 音频数据 |

帧头总长度：16 bytes。

多字节帧头字段统一使用 Big Endian。

PCM Payload 使用 Little Endian 的 PCM S16LE 格式。

## 6.3 帧序号

- 每个音频发送方向独立维护序号。
- 从 0 开始递增。
- 同一音频流内每发送一帧增加 1。
- 新的会话或新的 TTS 音频流重新从 0 开始。
- 序号用于检测丢帧、重复帧和异常，不要求因为单帧异常就中断整个会话。

## 6.4 时间戳

`timestamp_ms` 使用发送设备的单调时钟，单位为毫秒。

不使用系统日历时间作为音频帧时间戳，避免系统时间调整造成时间倒退。

时间戳主要用于：

- 检查音频帧间隔。
- 诊断传输延迟。
- 定位音频丢帧和积压问题。

R1 与 TV 的单调时钟不要求同步。

## 6.5 数据长度

`payload_length` 表示后续 PCM 数据的实际字节数。

R1 上传时：

- 正常 60ms 音频帧为 1920 bytes。
- 最后一帧或特殊情况下允许使用较短的有效数据帧。
- 长度必须符合 PCM 样本对齐要求，即为 2 的整数倍。

TV 下发 TTS 时也采用相同帧头结构。

最后一帧可以小于 1920 bytes。

接收方必须校验帧头和数据长度，拒绝不符合协议的帧。

## 6.6 session_id 与二进制帧的关系

二进制帧不重复携带 `session_id`。

原因是一个 WebSocket 连接第一版只允许存在一个活动语音会话。

TV 根据当前活动会话解释 R1 上传的音频。

对于 TTS 音频，TV 在 `tts.start` 消息中声明 `tts_id`，随后发送的二进制帧归属于该 TTS 音频流，直到 `tts.end`。

收到旧会话或旧 TTS 的控制消息时，接收方必须丢弃，不得错误应用到当前会话。

# 七、音频反馈播放流程（V1.2 重写）

> **修订说明（V1.2，2026-12-21，经双方确认的协议变更）**：本章在 V1.0/V1.1 中为「TTS 播放流程」（`tts.start` / TTS 二进制 PCM 帧 / `tts.end` / `tts.playback.done`）。自 V1.2 起 TV→R1 **取消 TTS PCM 下行**，改为**本地提示音播放**：TV 只发送固定提示音音频 ID，R1 从本地音频目录查找并播放。`tts.start` / `tts.end` / `tts.playback.done` 自 V1.2 起为历史保留消息名称，第一版不得使用；原「以播放完成确认恢复监听」的语义由 `audio.playback.done` 继承。
>
> **变更原因**：当前语音管家不负责观察目标应用的实际业务执行结果；TV 需要反馈的是少量固定状态短语（已连接、已执行、执行错误等），没有必要为这些固定短语建设 TTS 合成与 PCM 下行链路。提示音音频文件放在 R1 本地，后续可通过 ADB 推送扩展。如未来需要动态语音应答，须按任务书 §5.4 变更控制重新提出跨项目变更建议。

## 7.1 提示音音频 ID（第一版）

| audio_id | 含义 | 备注 |
|---|---|---|
| `connected` | 已连接 | |
| `command_success` | 指令执行流程完成 | 仅表示语音管家完成了本次指令执行流程，**不代表已验证目标应用的实际业务状态发生变化** |
| `command_failed` | 指令执行流程失败 | |
| `unknown_command` | 无法识别或处理的指令 | |
| `processing` | 正在处理 | 可选提示 |
| `unknown_audio` | 未知音频回退提示 | 仅作为本地保底音频 |

注意：调度层 `Accepted` 只表示指令进入处理队列，不能直接作为执行成功的依据；`command_success` 以命令任务终态观察为准（任务书 M3-5）。

## 7.2 本地音频存储目录与查找规则

R1 本地音频分两类目录：

| 目录 | 位置 | 初始化方式 | 用途 |
|---|---|---|---|
| 核心音频目录 | R1 应用私有目录 | 首次启动时从 APK assets 复制初始化 | APK 内置必要提示音，至少包含 `unknown_audio.wav` |
| 扩展音频目录 | 外部存储目录，建议 `/sdcard/R1Voice/audio/` | 通过 ADB 推送文件 | 后续增加提示音，无需重新构建 APK |

查找与播放规则：

1. TV 只传递 `audio_id`，不得传递任意文件路径。
2. R1 根据 `audio_id` 先查找扩展音频目录；没有对应文件时再查找核心音频目录。
3. 普通音频 ID 在两个目录都没有对应文件时，播放核心目录中的 `unknown_audio.wav`（fallback）。
4. 扩展音频不得覆盖核心音频；核心目录优先级保证扩展文件不能覆盖核心保底音频（`unknown_audio`）。
5. 文件查找必须限制在允许的音频目录内，禁止路径穿越（`audio_id` 不得包含路径分隔符等）。
6. fallback 只执行一次，不允许递归：fallback 音频不会再触发「扩展 → 核心 → unknown_audio」的二次查找。如果请求本身为 `unknown_audio` 而核心目录中也找不到 `unknown_audio.wav`，直接返回错误；如果普通请求触发 fallback 而 `unknown_audio.wav` 也无法播放，同样返回错误。
7. 上述错误必须通过 §5.5 统一错误消息（`AUDIO_PLAYBACK_FAILED`，关联原 `request_id`）反馈给 TV，不得让 TV 永久等待播放完成。

## 7.3 播放请求 audio.play（TV → R1）

```json
{
  "type": "audio.play",
  "session_id": "session-20261216-0001",
  "request_id": "audio-0001",
  "audio_id": "command_success"
}
```

- `request_id` 与 `session_id` 作用不同：`request_id` 唯一标识一次播放请求，用于关联播放请求与完成回执；`session_id` 标识该请求所属的语音会话。两者不得混用或互相替代。
- 同一 `request_id` 不得因重复消息而被重复播放（去重与冲突处理规则见 §7.9）。
- `session_id` 携带与校验规则：

  1. 会话内的提示音请求必须携带当前有效的 `session_id`。
  2. 非会话提示音请求允许不携带 `session_id`（如设备刚建立连接时的 `connected`）。
  3. 不得为了播放 `connected` 等连接状态提示音而人为创建语音会话。
  4. 携带 `session_id` 的请求必须属于当前有效会话，不得使用已经结束或已失效的旧会话 ID；校验失败时按 §5.5 协议错误处理。
  5. 会话断开、清理或重建后，不得将旧会话中的播放请求错误地归入新会话（与 §11.3 旧会话消息规则一致）。

## 7.4 播放完成回执 audio.playback.done（R1 → TV）

```json
{
  "type": "audio.playback.done",
  "session_id": "session-20261216-0001",
  "request_id": "audio-0001",
  "audio_id": "command_success",
  "status": "ok",
  "played": "requested"
}
```

- 回执携带原 `request_id`，与播放请求一一对应。
- `status=ok` 表示播放完成；使用 `unknown_audio` 回退时 `status` 仍为 `ok`，`played=fallback` 表示实际播放的是回退音频。播放被打断时不得回报 `status=ok`（见 §7.6）。
- fallback 播放成功也应正常回传完成回执。
- TV 收到并确认该回执后：结束当前播报阶段、切换 `listening`、恢复 VAD（第九章不变）。
- **TV 必须以 `audio.playback.done` 作为 R1 已完成播放反馈的确认，不得仅凭发送 `audio.play` 就认为播放完成。**
- 字段取值（V1.2 细节补充冻结）：
  - `status`：`ok`（播放正常完成；fallback 播放成功时仍为 `ok`，配合 `played=fallback`）或 `interrupted`（播放被新请求打断，仅用于被打断的旧请求，见 §7.6）。
  - `played`：`requested`（实际播放请求的音频）或 `fallback`（实际播放回退音频）；仅在 `status=ok` 时有意义，`interrupted` 回执中省略。

中断回执示例：

```json
{
  "type": "audio.playback.done",
  "request_id": "old-request-id",
  "status": "interrupted"
}
```

- 中断回执携带原 `request_id`（如原请求携带 `session_id` 则一并回传）；TV 以 `request_id` 匹配回执与请求，中断回执只关闭对应的旧请求，不得使 TV 将新请求误判为已完成。
- 不得引入与本章或 §5.5 冲突的字段。

## 7.5 播放失败与错误回执

无法播放时（文件缺失且 `unknown_audio` 也不可播放、播放器错误等），R1 使用 §5.5 统一错误消息反馈：

```json
{
  "type": "error",
  "session_id": "session-20261216-0001",
  "request_id": "audio-0001",
  "code": "AUDIO_PLAYBACK_FAILED",
  "message": "..."
}
```

- 错误消息必须关联原 `request_id`；fallback 也无法播放时必须回传错误，不得永久卡住 TV 端状态。
- TV 收到错误回执后按播放失败处理，结束播报阶段并恢复监听（会话语义不变）。

## 7.6 播放打断规则（最新请求优先）

1. R1 正在播放提示音时收到新的 `audio.play`：立即停止当前提示音，随即开始播放新请求指定的提示音。
2. 不排队，不等待当前音频自然播放完毕。
3. 被打断的旧请求不得回报为正常播放完成（`status=ok`）：R1 通过 `audio.playback.done` 回传中断回执，携带原 `request_id` 与 `status=interrupted`（字段定义与示例见 §7.4）；TV 以 `request_id` 匹配，中断回执不得错误地触发 TV 将新请求判定为已完成。
4. 新请求仍按 §7.2 完成音频查找、fallback 和播放回执。

## 7.7 与语音会话的衔接（会话语义不变）

保持既有连续语音会话设计（第五、八、九章不变）：

1. R1 被唤醒后进入录音/会话状态，持续上传 PCM。
2. TV 完成 ASR、M4、M5 处理后发送 `audio.play`。
3. R1 播放本地提示音并回传 `audio.playback.done`（或错误回执）。
4. TV 按现有会话设计恢复 VAD/接收流程，用户可继续说话。
5. 只有收到 `session.sleep` 等既有休眠控制，R1 才结束录音并恢复唤醒等待；`session.sleep` / `session.sleep.ack` 语义不变，`session.sleep` 不关闭 WebSocket（§16.2）。

## 7.8 R1 播放组件的保留与复用

不因取消 TTS PCM 下行而删除 R1 侧 `TtsPlayer` 或相关旧代码：它可能仍存在原厂调用、Smali Hook、跨包依赖或历史兼容关系。第一版优先复用或扩展 R1 已有本地播放能力；是否需要独立的提示音播放组件由实施调查决定（任务书 M3-5）。

## 7.9 重复 request_id 去重与冲突处理（V1.2 细节补充）

同一 `request_id` 代表同一个逻辑播放请求，R1 不得重复播放：

1. 请求正在播放时收到相同 `request_id`：忽略重复消息，不打断当前播放。
2. 请求已正常完成（`ok`）、已 fallback 完成、已被打断（`interrupted`）或已失败时收到相同 `request_id`：不重新播放。
3. 对重复请求，R1 可以重发该请求已产生的最终回执（`audio.playback.done` 或错误回执），但不得重新执行播放。
4. 同一 `request_id` 携带不同 `audio_id` 属于协议冲突：不作为新请求执行，按 §5.5 协议错误处理并记录日志。
5. 去重记录至少覆盖当前播放请求与已结束的近期请求；缓存容量与保留时间由实现阶段确定，不得改变上述语义。

# 八、持续录音与音频处理规则

这是本协议最重要的行为约定。

## 8.1 R1 持续发送规则

R1 收到 `session.ready` 后：

- 持续录音。
- 持续发送 PCM。
- 不根据每条语音的结束而停止录音。
- 不根据 TV 的 `processing` 或 `speaking` 状态停止录音。
- 只有收到 `session.sleep` 或发生连接异常等终止情况，才停止录音。

## 8.2 TV 音频接收规则

TV 必须持续读取 WebSocket 音频数据。

根据当前状态采取不同处理方式：

| TV 状态 | PCM 接收后的处理 |
|---|---|
| `listening` | 送入 VAD，并缓存当前语音 |
| `processing` | 继续接收，但丢弃音频，不送 ASR |
| `speaking` | 继续接收，但丢弃音频，不触发新指令 |

这里的“忽视音频”是指不参与当前语音识别和命令处理，并不是停止读取 WebSocket 数据。

必须持续排空音频数据，避免网络缓冲区积压旧音频。

## 8.3 播报期间不支持打断

第一版明确不支持用户打断提示音播报。

当 TV 处于 `speaking` 状态：

- R1 继续录音并上传 PCM。
- TV 持续读取并丢弃这些 PCM。
- TV 不对这些音频触发新的 VAD 语音事件。
- R1 正常播放本地提示音。
- 播放完成后 TV 恢复 `listening`。

这样可以避免 R1 麦克风将自身扬声器播放的提示音当作用户指令。

本节所指「不支持打断」是用户语音打断/插话（barge-in）；TV 新的 `audio.play` 请求对当前提示音的打断规则见 §7.6（最新请求优先），两者不是同一件事。

后续如果需要支持打断，再单独设计 AEC、回声抑制及打断机制，不纳入第一版。

# 九、TV 端语音会话状态机

TV 端建议独立实现 `R1AudioSessionManager`，负责 WebSocket 音频会话生命周期。

不能将会话状态直接依附于 MainActivity。

## 9.1 状态定义

| 状态 | 含义 | 主要动作 |
|---|---|---|
| `IDLE` | 待机 | 等待 R1 唤醒 |
| `LISTENING` | 持续监听 | 接收 PCM、VAD 检测、缓存语音 |
| `PROCESSING` | 指令处理 | 固定当前语音片段，执行 ASR、M4、M5 |
| `SPEAKING` | 应答播报 | 发送 audio.play，等待 R1 播放回执（V1.2） |

## 9.2 状态转换

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> LISTENING: wakeup / session.ready
    LISTENING --> PROCESSING: VAD语句结束
    PROCESSING --> SPEAKING: audio.play 发送
    SPEAKING --> LISTENING: audio.playback.done
    LISTENING --> IDLE: idle timeout / session.sleep
    PROCESSING --> IDLE: 会话取消或异常
    SPEAKING --> IDLE: 会话取消或异常
```

## 9.3 状态转换动作

### IDLE → LISTENING

收到 R1 的 `wakeup` 后：

- 创建 session。
- 初始化音频缓存。
- 初始化 VAD。
- 返回 `session.ready`。
- 开始接收 PCM。

### LISTENING → PROCESSING

VAD 判断当前语句结束后：

- 固定当前语音片段。
- 保留必要的前置语音数据。
- 停止向当前语句追加音频。
- 继续读取 R1 PCM，但丢弃后续数据。
- 执行 ASR、M4、M5。

### PROCESSING → SPEAKING

命令任务到达终态后（V1.2）：

- 将命令结果映射为提示音 `audio_id`（§7.1）。
- 发送 `audio.play`（携带唯一 `request_id`）。
- 等待 `audio.playback.done` 或播放失败错误回执（§7.4/§7.5）。

### SPEAKING → LISTENING

收到匹配 `request_id` 的 `audio.playback.done`（或播放失败错误回执，§7.4/§7.5）后：

- 清理当前提示音播放状态。
- 重新启用 VAD。
- 恢复用户语音检测。
- 开始等待下一条指令。

### LISTENING → IDLE

满足整个会话结束条件后：

- 发送 `session.sleep`。
- 等待 `session.sleep.ack`。
- 清理当前会话资源。
- 返回 IDLE。

如果等待确认超时，TV 应清理会话并记录异常；R1 端也应具备本地安全超时机制，避免长期卡在录音状态。

# 十、VAD 与会话结束判定

必须区分两个不同的静音时间。

## 10.1 单条语句结束

参数：

`utterance_end_silence_ms`

含义：

用户说完一条指令后，持续静音达到该时间，TV 判断当前语句结束。

建议初始调试值：

`800 ms`

该参数可以根据实际使用情况调整。

VAD 判断结束后，TV 进入 `PROCESSING`，执行当前指令。

## 10.2 整个会话结束

参数：

`session_idle_timeout_ms`

含义：

一条指令播报完成，TV 恢复 `LISTENING` 后，持续没有检测到用户语音，超过该时间则结束整个会话。

建议初始调试值：

`15000～20000 ms`

超时后 TV 发送 `session.sleep`。

## 10.3 最大会话时长

建议预留：

`max_session_duration_ms`

用于防止长时间背景声音或异常情况导致会话一直不结束。

第一版可以先采用合理的默认上限，具体数值在真机测试后确定。

最大会话时长到达后，TV 发送：

```json
{
  "type": "session.sleep",
  "session_id": "session-20261216-0001",
  "reason": "max_session_duration"
}
```

# 十一、异常处理与连接保活

## 11.1 WebSocket 断开

如果连接断开：

R1：

- 停止 PCM 发送。
- 停止当前录音。
- 清理当前播放和录音状态。
- 尝试恢复原厂唤醒监听。
- 根据后续连接策略重新连接 TV。

TV：

- 清理当前会话。
- 停止 ASR、提示音反馈等当前会话任务。
- 释放音频缓存。
- 返回 IDLE。

连接断开后不自动恢复之前未完成的语音指令。

## 11.2 音频帧异常

遇到以下情况：

- 帧头长度不足。
- Payload 长度不正确。
- PCM 数据不符合样本对齐要求。
- 音频序号异常。

接收方记录错误并丢弃无效帧。

单帧异常不应直接导致整个 WebSocket 服务崩溃。

## 11.3 旧会话消息

如果收到的 `session_id` 与当前活动会话不一致：

- 丢弃该消息。
- 不执行旧会话的控制操作。
- 不播放旧会话的提示音。

如果 `request_id` 与当前等待回执的播放请求不一致，也必须丢弃对应的旧播放回执。

## 11.4 心跳

建议增加应用层心跳。

R1 → TV：

```json
{
  "type": "ping",
  "timestamp": 1797418800000
}
```

TV → R1：

```json
{
  "type": "pong",
  "timestamp": 1797418800000
}
```

建议初始间隔为 10～15 秒。

WebSocket 原生 Ping/Pong 也可以用于连接保活，应用层心跳主要用于设备状态监控。

如果一段时间没有收到对端消息，应判断连接是否异常，并执行断开清理流程。

# 十二、完整交互示例

以用户连续下达三条指令为例：

1. 用户说：“小智小智，打开哔哩哔哩。”
2. 用户说：“搜索西游记。”
3. 用户说：“播放第六集。”

交互流程：

### 第一步：唤醒

R1 → TV：

`wakeup`

TV → R1：

`session.ready`

R1 开始持续采集并上传 PCM。

### 第二步：第一条指令

R1 持续上传 PCM。

TV 处于 `LISTENING`，通过 VAD 检测到语句结束。

TV 切换到 `PROCESSING`：

- 截取当前语音。
- ASR 识别。
- M4 解析。
- M5 执行打开哔哩哔哩。

TV 切换到 `SPEAKING`：

- 将命令结果映射为 `audio_id`（如 `command_success`）。
- 发送 `audio.play`（携带 `request_id`）。

R1 播放本地提示音完毕后发送：

`audio.playback.done`

TV 恢复 `LISTENING`。

### 第三步：第二条指令

R1 没有停止录音，也没有重新唤醒。

用户说：“搜索西游记。”

TV 检测语句结束，重复 ASR、M4、M5 和提示音反馈流程。

播报完成后再次恢复 `LISTENING`。

### 第四步：第三条指令

用户说：“播放第六集。”

重复相同流程。

R1 仍然没有重新唤醒。

### 第五步：会话结束

最后一次提示音播放完成，TV 恢复 `LISTENING`。

持续检测不到用户语音，达到 `session_idle_timeout_ms`。

TV → R1：

`session.sleep`

R1 停止录音，释放资源，恢复原厂唤醒监听。

本次语音会话结束。

# 十三、第一版实施范围与非目标

## 13.1 第一版必须实现

- R1 主动连接 TV WebSocket。
- 双方设备信息和协议版本交换。
- R1 唤醒事件通知。
- TV 创建会话并确认就绪。
- R1 持续上传 16kHz 单声道 16bit PCM。
- TV 接收 PCM 并运行 VAD。
- TV 根据 VAD 语句结束事件处理单条指令。
- TV 在处理和播报期间继续接收并丢弃 PCM。
- TV 调用现有 ASR、M4、M5 流程。
- TV 将命令结果映射为提示音 audio_id 并下发 audio.play（V1.2）。
- R1 查找并播放本地提示音（含 unknown_audio 回退）。
- R1 回传 audio.playback.done 确认完成（含 `interrupted` 中断回执）。
- R1 按 §7.3 校验 `session_id`、按 §7.9 对重复 `request_id` 去重并处理协议冲突。
- TV 恢复监听下一条指令。
- TV 判断会话空闲超时并通知 R1 休眠。
- R1 停止录音并恢复原厂唤醒监听。
- WebSocket 断开及异常清理。

## 13.2 第一版明确不实现

- 播报期间用户打断。
- AEC 和复杂回声消除改造。
- 多个 R1 设备同时建立独立语音会话。
- R1 本地 VAD。
- R1 本地 ASR。
- R1 端 Opus 编码。
- R1 端 TTS 合成。
- TV 端 TTS 合成与 TV→R1 TTS PCM 下行（V1.2 起取消，改为本地提示音反馈；如未来需要动态语音应答再单独设计）。
- R1 与小智云端服务的业务依赖。
- 复杂音频重传和断点续传。
- 跨公网连接及复杂安全认证。

以上功能不属于第一版必要范围，后续根据真机测试和实际需求单独扩展。

# 十四、实施约束与设计原则

1. **R1 尽量复用原有音频能力。** 保留现有音频采集、Opus JNI 等可复用模块，但第一版上传 PCM，不要求 R1 编码 Opus。
2. **TV 不重写现有 M4/M5。** 音频识别结果应进入现有统一输入和命令分发体系。
3. **TV 会话管理独立于 Activity。** WebSocket 服务和会话生命周期不能因为界面退出而终止。
4. **R1 不理解业务命令。** R1 只执行音频采集、传输、播放和休眠控制。
5. **一次唤醒支持多条指令。** 单条语句结束不等于整个会话结束。
6. **音频通道持续排空。** TV 处理或播报期间不能停止读取 PCM。
7. **提示音播放必须确认（V1.2）。** 以 R1 的 `audio.playback.done` 作为恢复监听的依据。
8. **第一版不支持打断。** 先确保连续多轮交互稳定。
9. **协议与 ASR 服务商解耦。** R1 上传固定 PCM，TV 负责适配不同 ASR 音频格式。
10. **先完成最小闭环，再扩展功能。** 不提前引入复杂的并发、重传和音频控制机制。

---

# 十五、验收标准

第一版至少通过以下测试：

| 编号 | 测试内容 | 预期结果 |
|---|---|---|
| T1 | R1 与 TV 建立 WebSocket | 正常连接并完成版本交换 |
| T2 | R1 被唤醒 | TV 收到 wakeup 并返回 session.ready |
| T3 | R1 上传 PCM | TV 正确接收并解析音频帧 |
| T4 | 用户说完一条指令 | VAD 正确检测语句结束 |
| T5 | TV 处理指令期间 | R1 继续发送，TV 持续接收并丢弃 PCM |
| T6 | TV 发送 audio.play | R1 按 audio_id 查找并播放本地提示音 |
| T7 | 提示音播放完成 | R1 回传 audio.playback.done（携带原 request_id） |
| T8 | 播报完成后再次说话 | 无需重新唤醒即可识别第二条指令 |
| T9 | 连续下达三条指令 | 三条指令均能正常处理和提示音反馈 |
| T10 | 最终长时间无语音 | TV 发送 session.sleep |
| T11 | R1 收到休眠通知 | 停止录音并恢复原厂唤醒监听 |
| T12 | WebSocket 异常断开 | 双方正确清理会话，不残留录音状态 |
| T13 | 旧会话消息到达 | 不影响当前会话 |
| T14 | TV 端 ASR 格式切换 | 不需要修改 R1 上传协议 |
| T26 | 扩展目录无对应文件（V1.2） | R1 回退播放核心目录 unknown_audio.wav，回执 played=fallback |
| T27 | 播放中收到新 audio.play（V1.2） | 旧请求立即停止并回 `status=interrupted`（原 request_id）；新请求独立完成播放与回执，TV 不误判 |
| T28 | unknown_audio 缺失或无法播放（V1.2 细节补充） | 含请求本身为 unknown_audio：fallback 不递归，R1 回传 AUDIO_PLAYBACK_FAILED（关联 request_id），TV 不永久等待 |
| T29 | 相同 request_id 重复消息（V1.2 细节补充） | 不重复播放：播放中不打断，已结束请求不重播（可重发原最终回执） |
| T30 | 相同 request_id 不同 audio_id（V1.2 细节补充） | 视为协议冲突，按 error 处理并记录，不执行播放 |
| T31 | 携带旧/失效 session_id 的 audio.play（V1.2 细节补充） | 按协议错误处理，不归入当前会话，不影响新会话 |

**最终验收目标：**

用户只需要唤醒一次 R1，就能连续向电视下达多条语音指令。每条指令由电视独立完成语音识别、命令执行和语音应答。全部交互结束后，电视自动通知 R1 休眠，R1 恢复原厂唤醒监听。

协议第一版以此闭环为最终目标。

---

# 十六、设备发现与自动连接（Device Discovery and Auto Connection）

> **修订记录**：本章为 2026-12-20 经项目负责人批准的**协议扩展**（文档 V1.1）。UDP 只用于寻找 TV 和获得 WebSocket 连接参数，**不替换、不修改**任何已冻结的 WebSocket 语音通信协议内容：PCM 音频格式（第四章）、二进制帧结构（第六章）、语音会话语义（第五、八、九章）、TTS 播放完成语义（第七章）均保持不变。如实施中发现本章与原冻结协议冲突，必须先报告并经跨项目确认，不得单方面覆盖原协议。
>
> **V1.2 注（2026-12-21）**：第七章已重写为本地提示音播放流程（`audio.play` / `audio.playback.done`）；本章发现与自动连接机制不受该变更影响。

## 16.1 定位与边界

- UDP **只用于寻找 TV 和获得 WebSocket 连接参数**。
- WebSocket 仍然是双方控制消息和 PCM 音频的唯一通信通道（§2.2 不变）。
- R1 仍是 WebSocket Client，TV 仍是 WebSocket Server。
- 本章发现消息（`r1.tv.discover` / `tv.r1.discover.ack`）属于 **UDP 发现层**，不属于第五章 WebSocket 控制消息集合；第五章现有消息名称与字段保持权威：`hello` / `hello.ack`、`wakeup`、`session.ready`、`session.state`、`session.sleep` / `session.sleep.ack`、`audio.play` / `audio.playback.done`（V1.2，见第七章）、`error`、`ping` / `pong`；`tts.start` / `tts.end` / `tts.playback.done` 自 V1.2 起为历史保留名称，第一版不得使用。不得引入 `device.register`、`tts.played` 等未经本协议确认的替代名称。
- **设备发现不等于设备认证**：自动发现之后仍必须通过 WebSocket 握手、`hello` / `hello.ack` 协议版本校验及后续确定的设备配对/认证机制建立可信连接。配对认证方案尚未确定（待决策，见 §16.8 与任务书 §7.3），本章不得视为认证已完成。

## 16.2 设备连接状态机与语音会话状态机分离

| 维度 | 状态 | 归属 |
|---|---|---|
| 设备连接状态机 | `DISCONNECTED` → `DISCOVERING` → `CONNECTING` → `CONNECTED`（断线 → 重连） | R1 连接管理模块 / TV WebSocket Server |
| 语音会话状态机 | `IDLE` / `LISTENING` / `PROCESSING` / `SPEAKING`（第九章不变） | TV `R1AudioSessionManager` |

规则：

1. 连接成功（`CONNECTED` 且 `hello.ack` 完成）只表示通信通道建立，**不等于语音会话开始**。
2. TV 开机、R1 开机、网络恢复或断线重连都不得自动启动录音；只有 R1 原厂唤醒事件（`wakeup`）触发语音会话。
3. WebSocket 长连接可以在没有语音会话的情况下长期保持。
4. `session.sleep` 结束语音会话并让 R1 恢复原厂唤醒监听，但**不关闭 WebSocket 长连接**。
5. 连接断开时双方清理当前语音会话（§11.1）；重新连接后不得恢复旧会话，旧会话消息按 §11.3 丢弃。

## 16.3 UDP 发现协议（发现层消息 V1）

第一版采用 **UDP 广播**请求 + **单播**响应。消息为单条 UDP 数据报，UTF-8 编码 JSON。发现层使用独立的 `discover_version` 字段，与 WebSocket 应用协议版本（`version: 1`）分开演进。

### 16.3.1 发现请求（R1 → TV，子网广播）

```json
{
  "type": "r1.tv.discover",
  "discover_version": 1,
  "device_id": "r1-001",
  "device_name": "R1 Speaker",
  "timestamp": 1797418800000
}
```

### 16.3.2 发现响应（TV → R1，单播回请求源地址）

```json
{
  "type": "tv.r1.discover.ack",
  "discover_version": 1,
  "device_id": "tv-001",
  "device_name": "Android TV Voice Assistant",
  "tv_ip": "192.168.1.23",
  "ws_port": 18085,
  "ws_path": "/api/v1/r1/audio",
  "ws_protocol": "r1-tv-audio",
  "ws_protocol_version": 1,
  "timestamp": 1797418800000
}
```

字段说明：

| 字段 | 必填 | 说明 |
|---|---|---|
| `type` | 是 | 请求固定 `r1.tv.discover`，响应固定 `tv.r1.discover.ack` |
| `discover_version` | 是 | 发现协议版本，当前为 `1`；版本不匹配的发现消息直接丢弃 |
| `device_id` | 是 | 设备标识；响应中为 TV 自身标识 |
| `device_name` | 否 | 设备显示名 |
| `timestamp` | 是 | 发送时刻毫秒时间戳；接收方丢弃重复或明显异常的旧消息 |
| `tv_ip` | 是（响应） | TV 当前可连接 IP；R1 以响应包内容为准，不假设请求来源地址即 TV 长期地址 |
| `ws_port` | 是（响应） | WebSocket Server 固定端口（具体数值待决策，见 §16.8；示例值 `18085` 非最终决定） |
| `ws_path` | 是（响应） | WebSocket 路径，当前为 `/api/v1/r1/audio`（§2.2 不变） |
| `ws_protocol` / `ws_protocol_version` | 是（响应） | WebSocket 应用协议名与版本，对应第三章 `hello` 的 `protocol` / `version` |

TV 必须校验请求合法性（消息类型、`discover_version`、JSON 可解析）；非法请求不响应、不记为发现失败。

### 16.3.3 超时、重试与重复请求处理

- R1 每轮发现请求等待响应超时建议 `2000 ms`；超时后按 §16.4 节奏重试。
- TV 对重复发现请求应重复应答（单播 UDP 响应可能丢失）；R1 对同一 TV 在短时间窗口（建议 `1000 ms`）内的重复响应去重，只触发一次连接流程。
- 发现失败（超时、无合法响应）与 WebSocket 连接失败共用 §16.4 重试策略。

### 16.3.4 多台 TV 同时响应的处理原则

第一版原则：**取第一个合法响应建立连接**（先到先得），其余响应忽略；同一时间只维护一条 WebSocket 连接。R1 连接后以 `hello` / `hello.ack` 交换的 `device_id` 确认所连 TV。如需固定目标 TV，通过 §16.6 调试配置指定 `device_id` 或地址，不作为日常使用前提。

### 16.3.5 TV 网络地址变化

- TV：网络接口变化、Wi-Fi 断开恢复后，重新监听 UDP 发现请求并更新响应中的 `tv_ip`；WebSocket Server 监听保持或按需重启，与发现服务独立生命周期（§16.7）。
- R1：连接异常断开、网络恢复或按缓存地址连接失败时，重新发起发现获得最新地址；缓存地址可用于加速首连，但连接失败必须回退到重新发现，不得把过期 IP 当作唯一地址。

## 16.4 自动重连策略

- 初始重试间隔：`1s → 2s → 4s → 8s → 最长 30s`；逐步退避，达到上限后按 30s 间隔继续重试。
- 成功连接（收到 `hello.ack`）后重置重试计数。
- 网络恢复或连接异常后，允许立即触发一次重新发现，不必始终等待退避计时结束。
- 实现必须避免重复创建连接、重复注册监听器和资源泄漏：同一时刻至多一个发现流程与一条连接尝试，状态机跳变由单一模块驱动。

## 16.5 自动发现与自动连接时序

### 16.5.1 正常启动与发现

```mermaid
sequenceDiagram
    participant R1 as R1 音箱
    participant TV as TV 语音管家
    TV->>TV: 开机，启动语音服务（前台服务宿主）
    TV->>TV: 启动 UDP 发现监听 + WebSocket Server（独立生命周期）
    R1->>R1: 开机，启动 TV 连接管理模块
    R1->>TV: UDP 广播 r1.tv.discover
    TV-->>R1: UDP 单播 tv.r1.discover.ack（tv_ip / ws_port / ws_path / 版本）
    R1->>TV: WebSocket 连接 ws://tv_ip:ws_port/ws_path
    R1->>TV: hello（protocol / version / device_id）
    TV-->>R1: hello.ack（status=ok）
    Note over R1,TV: 设备连接建立（CONNECTED）；双方待机，不启动录音、无语音会话
```

### 16.5.2 断线重连

```mermaid
sequenceDiagram
    participant R1 as R1 音箱
    participant TV as TV 语音管家
    Note over R1,TV: 连接断开（TV 重启 / Wi-Fi 断开 / IP 变化 / 服务异常）
    R1->>R1: 停止录音、清理当前会话（§11.1，不恢复旧会话）
    TV->>TV: 清理当前会话，返回 IDLE（§11.1）
    R1->>R1: 连接状态回 DISCONNECTED，按 §16.4 退避或立即重新发现
    R1->>TV: UDP 广播 r1.tv.discover
    TV-->>R1: tv.r1.discover.ack（最新 tv_ip / ws_port）
    R1->>TV: WebSocket 重连 + hello / hello.ack
    Note over R1,TV: 重新进入 CONNECTED 待机；不恢复旧语音会话，等待下一次原厂唤醒
```

## 16.6 手动指定 TV 地址的调试备用方式

若当前网络环境无法使用 UDP 广播（如 AP 隔离、交换机禁广播），R1 应保留手动指定 TV 地址（IP + 端口）的调试备用方式。手动输入 IP 仅用于调试，**不得作为日常使用前提**；日常使用以自动发现为准。

## 16.7 服务生命周期与端口约束

- TV 的 UDP 发现服务与 WebSocket Server 均由语音服务宿主（现有 `AssistantForegroundService`，不以 MainActivity 为前提）承载，两者**独立生命周期**：某一服务异常不得导致另一服务不可用，也不得影响现有 HTTP 服务（默认端口 `18080`）。
- 端口约束（以本项目现有端口占用核查为准，2026-12-20）：不得与现有 HTTP 默认端口 `18080` 冲突；T1 上 `8080` 已被系统应用 `com.phicomm.box.tvremoter` 占用；`8088`、`8099` 一并避开。WebSocket 端口与 UDP 发现端口的具体数值**待决策**（见 §16.8），M3-1 开工前由项目负责人确认后写入配置；本文档示例值不构成最终决定。

## 16.8 尚未决定的事项（待决策）

| # | 事项 | 说明 | 决策时点 |
|---|---|---|---|
| 1 | 设备配对/认证机制 | 发现 ≠ 认证；WebSocket 握手与版本校验只保证协议一致，不构成可信认证。正式方案待定，不得由任一项目单方面设计实现 | 正式长期使用前（任务书 §7.3） |
| 2 | WebSocket Server 端口 | 候选须满足 §16.7 约束；当前未定 | M3-1 开工前 |
| 3 | UDP 发现端口 | 同上；第一版建议固定端口 + 可配置覆盖 | M3-1 开工前 |
| 4 | 开机自启实现细节 | API 25 开机广播接收器与现有 Manifest / 服务机制的接入方式；不得破坏现有 HTTP 服务启动路径 | M3-1 设计期 |
| 5 | 广播不可用时的自动降级 | §16.6 手动调试方式之外的自动降级（如定向单播轮询）暂不设计 | 真机联调发现问题时 |

## 16.9 发现与自动连接验收补充

与任务书 §11.5 的 11 项验收一一对应：

| 编号 | 测试内容 | 预期结果 |
|---|---|---|
| T15 | TV 单独开机 | 自动启动 UDP 发现服务与 WebSocket Server，原 HTTP 18080 正常 |
| T16 | R1 单独开机 | 自动发送发现请求并搜索 TV |
| T17 | TV、R1 同时开机 | 最终自动建立 WebSocket 连接并完成 `hello` 交换 |
| T18 | R1 先开机、TV 后开机 | 最终自动连接 |
| T19 | TV 先开机、R1 后开机 | 最终自动连接 |
| T20 | TV 或 R1 重启 | 自动恢复连接 |
| T21 | Wi-Fi 断开并恢复 | 自动重新发现并重连 |
| T22 | TV IP 变化 | R1 通过重新发现获得新地址并连接 |
| T23 | 连接成功后静置 | 不自动录音、无语音会话 |
| T24 | 断线重连后 | 不恢复旧语音会话；旧会话消息被丢弃 |
| T25 | 自动连接运行期间 | TV 原有 HTTP 服务（手机伴侣）不受影响 |