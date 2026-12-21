# R1 项目 M3-0 基线检查报告

- **阶段**：M3-0（项目基线与实施准备）· R1 侧
- **检查日期**：2026-12-20
- **检查对象**：`Phicomm_R1_XiaoZhi_Client-2.0.5`
- **任务依据**：TV 项目仓库 `docs/M3_Master_Taskbook.md` §M3-0
- **协议依据**：TV 项目仓库 `docs/R1-TV_Communication_Design_V1.md` **V1.2**（2026-12-21 修订；第十六章「设备发现与自动连接」为经批准的协议扩展，内容自 V1.1 引入后未变；V1.2 经双方确认取消 TV→R1 TTS PCM 下行、改为本地提示音播放（协议第七章），WebSocket 应用协议版本仍为 V1）
- **主要输入**：`r1docs/R1_REFACTOR_SOURCE_AUDIT.md`（审查报告）、`04-build-scripts/` 实际构建源码
- **报告性质**：静态检查 + 本机环境核查。除本报告与 `.gitignore` 外，未修改、未删除、未移动任何现有项目文件。
- **修订记录**：2026-12-20 第 2 版——按协议 V1.1 统一 §3 控制消息名称（废弃误用的 `device.register`/`tts.played`，见 §3.1）；新增 §3.2 自动发现与自动连接要求（M3-1 必须实现）；更新 §4 问题清单与 §6 M3-1 计划；同步建立 `r1docs/R1_PROJECT_STATUS.md`。初版已验证事实与结论全部保留未变，详见 §7 修订记录。**第 3 版（2026-12-21）**：按协议 V1.2 将 TV→R1 反馈方案由 TTS PCM 下行调整为本地提示音播放（新增 §3.3，同步 §2.5/§3/§4）；R1→TV 上行 PCM 与全部既有会话语义不变。

---

## 1. M3-0 R1 任务逐项检查结果

| # | 任务 | 结论 | 摘要 |
|---|---|---|---|
| 1 | 阅读 R1 源码审查报告 | ✅ | A/B/C/D/E 五级分类已全读，结论与源码抽查一致 |
| 2 | 确认 `04-build-scripts/` 是唯一有效构建源码 | ✅ | 文件数、自检脚本引用、README 均已交叉核实 |
| 3 | 确认原厂唤醒、音频采集和播放调用链 | ✅ | 全链路 `文件:行号` 已复核（见 §2.3） |
| 4 | 确认需要保留的 Smali Hook 和 Java 类 | ✅ | 15 处 smali 硬调用点全部在基线中实际核实（见 §2.4） |
| 5 | 确认新增 TV 通信模块的集成位置 | ✅ | 见 §2.5 |
| 6 | 确认现有构建和签名流程可以正常复现 | ✅ | 工具链已补齐；device/player 双包构建成功、Janus 验签 PASS（见 §2.6） |

---

## 2. 检查明细

### 2.1 源码审查报告已读

`r1docs/R1_REFACTOR_SOURCE_AUDIT.md`（273 行）已全量阅读。其分类结论：

- **A 类 / DELETE**（11 个 device Java + 2 个 smali 钩子回滚）：KwsEngine、OtaClient、PlayerBridge、MusicResume、Fav、Prog 系、ProgKeeper、ProgPlay、ProgProgress、ActivationHud、UiModern。
- **B 类 / MODIFY**（4 + 2 配套）：XzBootstrap、XiaoZhiWs、SessionController、WebConsole；配套 keep_v23.pro 与 javacp/。
- **C 类 / 新增**（约 3 个新文件）：TvLinkWs、TvConfig、唤醒转发逻辑（并入 SessionController）。
- **D 类 / KEEP**（11 个 device Java + 全部 smali 钩子 + 工具链 + player 包）：见 §2.4。
- **E 类 / UNKNOWN**（7 项）：闹钟四件套与 TopKey 产品决策、libr1opus.so 内部参数、so 抠取链、UNI4MIC 可用性、MicBridge 死开关、player 包去留。

本次对其中关键断言做了源码抽查复核（VERSION、USC_KWS_ONLY、PREROLL、端口、状态机等），全部吻合，未发现报告与源码冲突项。

### 2.2 `04-build-scripts/` 是唯一有效构建源码 —— 已确认

- `04-build-scripts/device/v2src/` 31 个 Java（审查口径 31533 行）；`04-build-scripts/player/plsrc/` 15 个 Java；`04-build-scripts/device/uni_smali/` 5306 个 smali。
- `01-parasite-src/` 为过时旧副本（device 19 + player 12 = 31 个 Java，文件更少、内容更旧），**不参与构建**，仅作历史参考。实施与判断一律不得引用它。
- `build_check.sh` 引用的全部构建输入均在 `04-build-scripts/` 内：v2src、uni_smali、ui/gen_java.py + ui.html、javacp 5 个 jar、libr1opus.so、keep_v23.pro、Unisound.apk、janus_poc.py、build_rel_V205.sh（player 侧同理）。
- 版本序列已核实：源码树停在测试线 `XzBootstrap.VERSION = "1.3.329"`（XzBootstrap.java:41）；发布线 `build_rel_V205.sh` 在 javac 前临时替换版本串为 2.0.5、打包后还原，两条线不串。

### 2.3 原厂唤醒、音频采集和播放调用链 —— 已确认

**唤醒（双通道）：**

| 通道 | 链路 | 证据 |
|---|---|---|
| Java 通道（决定会话） | 原厂消息总线 `what=33554432` → `WakeupBridge`（`java.lang.reflect.Proxy` 动态代理 `MessageDispatchManager$MessageReceiver`）→ `onWakeup(word)` → `SessionController` 开会话 | WakeupBridge.java:63（TYPE_WAKEUP）、:150（Proxy）、:77（回调接口） |
| smali 通道（决定开麦） | 原厂 USC KWS → handler 链 → `DefaultANTLaunchHandler.b()`（smali A4）→ `UscTap.onWakeup(ctx)` → 延迟 400ms 反射 `enterASR()` 开四麦录音 | uni_smali DefaultANTLaunchHandler.smali:159；UscTap.java:103、:98-126（延迟原因：同步 enterASR 会被 doCancelEngine 约 23ms 秒关） |

**音频采集（搭车模式，寄生层永不开 AudioRecord）：**

- `com/unisound/common/e.smali:750` 与 `com/unisound/sdk/x.smali:315`（smali A2/A3）在原厂读到 PCM 时调 `UscTap.feed(buf,len)` → 80 块环形队列 → `AudioCapture`。
- 输出参数已核实：`FRAME_SAMPLES = 960`（60ms）、`FRAME_BYTES = 1920`（AudioCapture.java:51-53）；`PREROLL_MS = 500` 环形预缓冲（:91）；四模式开关由 XzBootstrap.java:390-408 控制（`useBridge=false` 硬编码、`useUscTap` 默认开、uni4mic/vrec 需文件旗标）。
- 关键接线：`mic.setFrameListener(session)`（XzBootstrap.java:477）——`SessionController.onFrame` 是音频唯一分发点。

**播放与会话：**

- `TtsPlayer`：AudioTrack 播放（TtsPlayer.java:65），含 TTS 写完后按实时节奏续写静音的回声抑制措施（:42 注释，v1.3.48）。
- `SessionController` 状态机 `State {IDLE, CONNECTING, LISTENING, TTS_PLAYING}`（:52）、800ms 唤醒防抖（:110）、灯效联动（:82）。麦的开关依赖原厂 enterASR/exitASR 平衡，看门狗是防卡麦最后防线——改造时必须保留 IDLE 还麦语义。

### 2.4 需要保留的 Smali Hook 与 Java 类 —— 已确认

对 `uni_smali/` 全量交叉引用扫描 `cn/workbuddy/r1client`，命中 **15 处硬调用点**，与审查报告完全一致：

| 钩子 | 位置 | 调用目标 |
|---|---|---|
| A1 启动注入 | ExampleApp.smali:238 | `XzBootstrap.init(Context)` |
| A2/A3 采集喂数 | e.smali:750、sdk/x.smali:315 | `UscTap.feed([BI)` |
| A4 唤醒触发 | DefaultANTLaunchHandler.smali:159 | `UscTap.onWakeup(Object)` |
| A5/A6/A7 语音开关 | NativeANTEngine.smali:1665、:2334；SpeechManager.smali:23 | VoicePower 三方法 |
| A8/A9 音乐记忆 | DefaultMusicHandler.smali:5570/5607/5685；PhicommExternalMusicHandler.smali:1501/1519/1618 | MusicResume ×6 |
| A10 顶部按键 | PhicommKeyEventController.smali:62/73 | TopKey ×2 |

**必须保留的 device Java（D 类，11 个）**：AudioCapture、UscTap、OpusCodec、TtsPlayer、WakeupBridge、com/unisound/jni/Uni4micHalJNI（JNI 符号绑定，包名类名签名不可改）、SessionLog、R1Lights、VoicePower、CpuGovernor、DeviceCtl。

**必须保留的 B' 系列 smali 补丁**：唤醒词硬编码（`resources.arsc` 动不得——Janus 依赖 v1 签名）、绑定/升级闸门短路、原厂 TTS 短路、原厂云 ASR/MQTT 断连、灯效三补丁、启动音短路。

**改造硬约束**：删除任何被 smali 调用的 Java 类前必须同步回滚对应钩子并用 dexdump 核对无悬空引用；`XzBootstrap` 类名与 `init` 签名不可变。

### 2.5 新增 TV 通信模块的集成位置 —— 已确认

| 集成点 | 位置 | 说明 |
|---|---|---|
| 新文件 | `cn.workbuddy.r1client` 包内新增 `TvLinkWs.java`、`TvConfig.java` | TvLinkWs 以 XiaoZhiWs 的 OkHttp 连接管理骨架为模板；对 SessionController 暴露与旧 Listener 等价的回调形状，最小化改动面 |
| 初始化 | `XzBootstrap.buildPipeline()` | 保留 so 抠取/OpusCodec/WakeupBridge/AudioCapture/SessionController/TtsPlayer/WebConsole 等初始化；删 XiaoZhiWs/OtaClient 初始化；新增 TvLinkWs 初始化与 TV 地址配置 |
| 唤醒转发 | `SessionController.onWakeup` | WakeupBridge 本体不动，在会话层把唤醒事件按协议 JSON 发 TV |
| 上行音频 | `SessionController.onFrame` 分发之后 | AudioCapture 的统一 PCM（16k/mono/S16LE/60ms/1920B）已就位，直接按协议帧封装 |
| 下行播放 | TvLinkWs 回调 → 本地提示音播放 | 协议 V1.2：TV 发送 `audio.play`（audio_id），R1 本地查找播放，不再接收 TTS PCM 流；播放能力复用与 TtsPlayer 的关系见 §3.3（实施前调查） |
| 控制台 | `WebConsole`（8088，被占顺延 8099） | 保留录音链路配置卡、状态卡；删小智业务卡；新增 TV 地址配置卡；注意 player 包 DevCtl/Proxy/Fav 反调 8088 的 API 兼容性 |

### 2.6 构建与签名流程可复现性 —— 部分确认（存在明确缺口）

**流程已核实（脚本与输入完整）：**

- 链路：javac（`-source 8 -target 8`，JDK 17）→ R8（keep_v23.pro）→ dex → smali 合并回编 → janus_poc.py（Janus CVE-2017-13156 前插 dex + v1 签名摘要校验）。只动 dex 层，不碰 `resources.arsc` / Manifest 二进制。
- 两条版本序列：测试线 `build_v205.sh`（1.3.x）/ `build_pv81.sh`（pl-1.6.x）；发布线 `build_rel_V205.sh`（2.0.5 / pl-2.0.5，由 `_gen_rel_v205.py` 生成）。
- 脚本内置静态自检（`chk` 断言 + build_check.sh 缺件清单），路径跟随脚本位置或 `R1_TOOLS`，无写死本机路径。

**本机环境核查（Windows + Git Bash）：**

| 依赖 | 要求 | 本机状态 |
|---|---|---|
| JDK 17 | javac 17.x | ✅ PATH 中 17.0.10 |
| Python 3 | 标准库即可 | ✅ 3.13.14 |
| Git Bash | 必须，cmd/PowerShell 不可用 | ✅ |
| node（可选） | JS 语法自检 | ✅ v22.23.4 |
| android.jar | API 21+ 均可 | ✅ `F:\AndroidSDK\platforms\android-34\android.jar` 已复制入 `tools/`（API 34 实测通过） |
| r8.jar | SDK build-tools 或 Maven | ✅ r8 **3.3.75**（Google Maven `com.android.tools:r8`，8.3MB）→ `tools/r8.jar`；`--pg-conf` 等脚本参数兼容，实测通过 |
| smali/baksmali 2.5.2 + 6 依赖 jar | 版本写死不可换 | ✅ 8 个 jar 已下载放入 `tools/smali/`（阿里云镜像）。⚠️ 注意：`环境说明.md` §2 的 groupId 写为 `com.android.tools.smali` 有误，实际坐标为 **`org.smali:*:2.5.2`**（该 groupId 下才有 2.5.2；Google fork 是 3.0.0 起的 `com.android.tools.smali`），jar 文件名与文档一致，实测可用 |
| tools/ 目录 | 工具链宿主 | ✅ `tools/{r8.jar, android.jar, smali/×8}` 就位 |
| JDK 17 目录形态 | 脚本要求 JDK **目录**（tools/jdk 或 JAVA_HOME，仅 PATH javac 不够） | ✅ 发现本机 `F:\Java` 为完整 JDK 17.0.10（经 `java -XshowSettings:properties` 定位），构建时以 `JAVA_HOME=F:/Java` 传入，未复制入库 |

**构建复现结果（2026-12-20，无真机参与——构建是纯主机侧流水线）：**

- `build_check.sh`：**全绿**（仅缺可选 7z）。
- **device 包**：`JAVA_HOME=F:/Java bash build_rel_V205.sh` → `XiaoZhi_Unisound_V2.0.5.apk`（32,242,483 B）。Janus 验签 **PASS**：MANIFEST 131 条目摘要全对、CERT.SF / CERT.RSA(PKCS#7) 验签 OK、前缀 DEX 形态正确（head8=`dex\n035\0`，前置区 7,306,096B）、libr1opus.so ELF 位于前缀内；全部 `chk` 行为断言 OK（含「版本 2.0.5」）；构建后源码树版本号已自动还原测试序列 1.3.x。
- **player 包**：同法 → `XiaoZhi_EchoService_V2.0.5.apk`（6,268,219 B），dex magic / file_size / adler32 / sha1 / zip 条目全部通过；版本号已还原 pl-1.6.x。
- 留档：`device/release/xiaozhi_Unisound_v2.0.5.apk` + `release/2.0.5/src.tar.gz`（均已被 .gitignore 覆盖，不入库）。
- **结论：构建与签名流程可复现性已验证通过。** R1 侧 M3-0 唯一遗留的 ⚠️ 项就此关闭；真机仅在安装与运行验证环节需要。

---

## 3. R1 侧接口及依赖清单

协议唯一依据为 TV 项目仓库 `docs/R1-TV_Communication_Design_V1.md`（**本报告采用 V1.2，2026-12-21 修订**；第十六章「设备发现与自动连接」为经批准的协议扩展；V1.2 取消 TV→R1 TTS PCM 下行，改为本地提示音播放），R1 侧不自行重新定义：

| 项 | 约定 | R1 侧职责 |
|---|---|---|
| 传输 | R1 → TV 主动连接的 WebSocket（局域网），地址 `ws://TV_IP:PORT/api/v1/r1/audio`；TV 地址经 UDP 自动发现获得 | OkHttp Client（复用 XiaoZhiWs 连接管理骨架）；发现与连接管理见 §3.2 |
| 连接握手 | `hello` / `hello.ack`（协议第三章）：携带 `protocol`/`version`（当前 `version: 1`）与 `device_id`；版本不兼容 TV 返回 `error`/`UNSUPPORTED_VERSION` | 连接成功后发送 `hello`，完成协议版本校验；版本不兼容不进入语音会话 |
| 上行音频 | 二进制帧：16 字节帧头（sequence 4B / timestamp_ms 8B / payload_length 4B，Big Endian）+ PCM S16LE、16000Hz、mono、60ms、1920B | AudioCapture 统一 PCM 直接封装；格式固定，不随 ASR 服务商调整 |
| 下行音频 | **无音频流下行（协议 V1.2）**：TV 发送 `audio.play` 控制消息（audio_id），R1 播放本地提示音文件（建议 WAV PCM S16LE/16kHz/mono，格式待真机验证） | 本地目录查找与播放（§3.3）；复用现有播放能力，实施前调查 TtsPlayer 真实输入格式 |
| 控制消息 | **`hello` / `hello.ack`**、**`wakeup`**、**`session.ready`**、**`session.state`**、**`session.sleep` / `session.sleep.ack`**、**`audio.play`**（TV→R1）、**`audio.playback.done`**（R1→TV）、**`error`**、**`ping` / `pong`**（协议 V1.2 第三章/第五章/第七章权威定义；`tts.start` / `tts.end` / `tts.playback.done` 自 V1.2 起为历史保留名称，第一版不得使用；除连接初始化外会话消息均携带 `session_id`，非会话提示音可不带） | 唤醒后发送 `wakeup`；收到 `session.ready` 才开始正式上传音频并持续录音；接收 `session.state` 与 `session.sleep`、回 `session.sleep.ack`；收到 `audio.play` 按 `audio_id` 本地查找播放，**实际播放完成后**回 `audio.playback.done`（关联原 `request_id`，fallback 需标明），无法播放回 `error`/`AUDIO_PLAYBACK_FAILED`——详见 §3.3 |
| 会话语义 | 单条语句结束 ≠ 会话结束；`session.sleep` 才是结束整个会话的指令；`session.ready` 前的音频按协议预缓冲策略处理 | 保留 PREROLL_MS=500 预缓冲；会话期间持续录音，不因单句结束停止，不因 `processing`/`speaking` 状态停止 |
| 自动发现（UDP） | 发现层消息 `r1.tv.discover` / `tv.r1.discover.ack`（协议 V1.2 第十六章，该章自 V1.1 引入后内容未变，`discover_version: 1`）；UDP **只用于寻找 TV 并获得 `tv_ip`/`ws_port`/`ws_path`/协议版本**，不替换 WebSocket 通道，不承载业务消息 | 开机自动发现、自动连接、断线重连；详见 §3.2 与 §6 M3-1 计划 |
| R1 依赖 TV 提供 | WebSocket Server 固定端口与路径（经 UDP 发现响应获得；TvConfig 仅存调试备用地址）、`hello.ack` 就绪确认、会话就绪/状态/休眠通知 | — |
| TV 依赖 R1 提供 | `wakeup` 唤醒通知、持续 PCM 上行、`audio.play` 的本地播放完成回执（`audio.playback.done`）与失败错误回执、`session.sleep.ack` | — |
| R1 不做 | VAD、ASR、中文意图解析、命令执行、TTS 合成、Opus 编解码传输、小智服务器依赖 | — |

### 3.1 控制消息名称历史错误记录（已废弃）

本报告初版（2026-12-20 首版）§3 曾将 `device.register` 与 `tts.played` 列为控制消息。经与协议文档核对，这两个名称**未经协议确认，属于错误名称**，正式消息集合中不存在对应消息：

- 「设备注册」语义由 `hello` / `hello.ack` 握手承担（协议第三章），不存在独立的 `device.register` 消息。
- 「播放完成确认」语义由 `tts.playback.done` 承担（协议 §7.4），不存在 `tts.played`。

协议 V1.1 §16.1 明确「不得引入 `device.register`、`tts.played` 等未经本协议确认的替代名称」。本次修订已将上述错误名称从接口清单中全部清除，此后不得在任何正式接口描述中继续使用。

> **V1.2 更新（2026-12-21）**：协议第七章已重写为「音频反馈播放流程」，播放完成确认语义现由 `audio.playback.done` 承担（协议 V1.2 §7.4）；`tts.start` / `tts.end` / `tts.playback.done` 自 V1.2 起为**历史保留消息名称**，第一版不得使用。本节对 `tts.playback.done` 的引用仅作历史记录保留。

### 3.2 自动发现与自动连接（M3-1 必须实现，2026-12-20 负责人正式需求）

**需求**：R1 和 TV 开机后自动发现对方并建立 WebSocket 长连接，不要求用户每次开机手动连接。

**推荐方案**：TV 固定端口 WebSocket Server + 局域网 UDP 自动发现 + R1 主动连接 WebSocket。

R1 端要求（M3-1 实施范围）：

1. 开机后自动启动 TV 连接管理模块。
2. 网络可用后自动发送 UDP 发现请求（`r1.tv.discover`）。
3. 收到 TV 响应（`tv.r1.discover.ack`）后获得当前 TV 的 WebSocket 地址。
4. 主动建立 WebSocket 连接。
5. 连接成功后完成正式 `hello` / `hello.ack` 握手和协议版本校验。
6. 发现或连接失败时自动重试。
7. 连接断开后重新发现并连接。
8. Wi-Fi 断开恢复后重新发现并连接。
9. TV IP 变化后重新发现并使用新地址。
10. 连接成功后保持待机，不启动录音。
11. 只有原厂唤醒事件才启动语音会话。
12. WebSocket 断开后清理旧语音会话，重连后不得恢复旧会话。

**重试间隔**：`1s → 2s → 4s → 8s → 最长 30s`（逐步退避，达上限后按 30s 间隔继续）；成功连接（收到 `hello.ack`）后重置重试计数；网络恢复或连接异常后允许立即触发一次重新发现，不必等待退避计时结束。

**边界与依据**：

- UDP 发现协议的消息格式、字段、超时与端口，以 TV 项目仓库 `R1-TV_Communication_Design_V1.md` **V1.2（2026-12-21）第十六章**为准（该章自 V1.1（2026-12-20）引入并批准，内容未变）；R1 项目不自行定义 UDP 协议，不自行简化消息名称、修改字段或创造等价消息。
- 协议 V1.1 已于 2026-12-20 经项目负责人批准（第十六章属「经批准的协议扩展」），消息格式已冻结，R1 侧可据此实施；但 **UDP 发现端口与 WebSocket 端口的具体数值仍待决策**（协议 §16.8：响应示例 `ws_port: 18085` 非最终决定；须避开现有 HTTP 默认端口 `18080`、T1 已占用的 `8080`，以及 `8088`/`8099`），M3-1 开工前由项目负责人确认后写入配置——此为 M3-1 的待确认前置项，不是协议格式缺失。
- 手动指定 TV 地址只作为调试备用方式（协议 §16.6，如 AP 隔离等广播不可用场景），不作为正常运行的必要步骤。
- **自动发现 ≠ 设备认证**：发现与 `hello` 握手只保证协议一致，不构成可信认证；设备配对/认证方案尚未确定（协议 §16.8 #1、任务书 §7.3），保持待决状态，不由 R1 单方面实现。

### 3.3 本地提示音播放要求（协议 V1.2 第七章＋V1.2 细节补充，M3-5 R1 侧实施范围）

**设计变更（2026-12-21，经双方确认）**：TV→R1 取消 TTS PCM 下行，改为 TV 发送固定提示音音频 ID，R1 本地查找并播放。变更原因：TV 需要反馈的只是少量固定状态短语，无需为其建设 TTS 合成与 PCM 下行链路；提示音文件放在 R1 本地，后续可经 ADB 推送扩展。R1→TV 上行 PCM（S16LE/16kHz/mono/60ms/1920B）、自动连接（§3.2）与全部既有会话语义**不变**。

**音频 ID（第一版）**：`connected`、`command_success`、`command_failed`、`unknown_command`、`processing`（可选）、`unknown_audio`（本地 fallback）。音频 ID 映射到文件名；TV 只传 `audio_id`，不接受任意文件路径；查找限制在允许的音频目录内，禁止路径穿越。

**音频目录与查找优先级**：

| 目录 | 位置 | 初始化方式 | 约束 |
|---|---|---|---|
| 核心音频目录 | R1 应用私有目录 | 首次启动从 APK assets 复制初始化，至少含 `unknown_audio.wav` | 扩展音频不得覆盖核心音频 |
| 扩展音频目录 | 建议 `/sdcard/R1Voice/audio/` | ADB 推送，新增提示音无需重建 APK | 不覆盖核心目录 |

查找顺序：**扩展目录 → 核心目录 → 核心目录 `unknown_audio.wav`（fallback）**。fallback 只执行一次、不允许递归：请求本身为 `unknown_audio` 而核心目录也找不到 `unknown_audio.wav`，或普通请求触发 fallback 而 `unknown_audio.wav` 也无法播放时，均直接通过 §5.5 统一错误消息（`AUDIO_PLAYBACK_FAILED`，关联原 `request_id`）回 TV，不得让 TV 永久等待。

**播放消息与行为（协议 V1.2 §7.3–§7.6）**：

1. TV→R1 `audio.play`：`request_id` 唯一标识**一次播放请求**，用于关联播放请求与完成回执；`session_id` 标识该请求**所属的语音会话**，两者不得混用或互相替代。会话内请求必须携带当前有效的 `session_id`（使用已结束或失效的旧会话 ID 按协议错误处理）；非会话请求（如 `connected`）可不携带，且不得为播放连接提示音人为创建语音会话；会话断开、清理或重建后，旧会话中的播放请求不得归入新会话。
2. **去重与冲突（协议 §7.9，V1.2 细节补充冻结）**：同一 `request_id` 代表同一个逻辑播放请求，R1 不得重复播放——播放中收到相同 ID：忽略重复消息且不打断当前播放；已正常完成、已 fallback 完成、已被打断或已失败：不重新播放；可重发该请求已产生的最终回执，但不得重新执行播放。同一 `request_id` 携带不同 `audio_id` 属协议冲突：不作为新请求执行，按 §5.5 协议错误处理并记录日志。去重记录至少覆盖当前播放请求与已结束的近期请求；缓存容量与保留时间由实现阶段确定，不得改变上述语义。
3. R1→TV `audio.playback.done`：回传原 `request_id`（原请求携带 `session_id` 则一并回传）。字段取值（已冻结）：`status=ok`（播放完成；fallback 播放成功仍为 `ok`，`played=fallback` 表示实际播放回退音频）或 `interrupted`（播放被新请求打断，仅用于被打断的旧请求）；`played=requested|fallback` 仅在 `status=ok` 时有意义，`interrupted` 回执中省略。TV 以 `request_id` 匹配回执与请求。
4. 播放打断（**最新请求优先**，协议 §7.6）：播放中收到新 `audio.play` 立即停止当前提示音并播放新请求，不排队、不等待旧音频播完；被打断的旧请求必须回传中断回执（示例见协议 §7.4）：

   ```json
   {
     "type": "audio.playback.done",
     "request_id": "old-request-id",
     "status": "interrupted"
   }
   ```

   中断回执只关闭对应的旧请求，不得使 TV 将新请求误判为已完成；新请求独立完成查找、fallback 与回执流程。

**播放器复用约束（协议 §7.8）**：不因取消 TTS PCM 下行删除 `TtsPlayer`、`OpusCodec` 或 `libr1opus.so`（smali 硬调用与 so 抠取链关系见 §2.4）；第一版优先复用/扩展现有本地播放能力，实施前必须先调查 TtsPlayer 的真实输入格式与播放行为，是否需要独立提示音播放组件由 M3-5 实施调查决定，不得未经调查直接重写或删除。

---

## 4. 当前尚未确定的技术问题清单

1. **★ 音频编码分歧（协议一致性，需先定夺）**：审查报告 §6 建议新 TvLinkWs 上/下行用 **Opus 帧**（复用 OpusCodec、省带宽）；但冻结协议 `R1-TV_Communication_Design_V1.md` §4 明确上/下行均为 **PCM S16LE**。按任务书 §5.1/§5.4，以协议文档为准，实施按 **PCM**；审查报告的 Opus 方案仅作历史优化备选。局域网 32 kB/s 无压力，且 R1 侧反而更简单（上行免编码、下行免解码）。若确需 Opus，必须先走跨项目协议变更流程，双方同步改文档后才能实施。**OpusCodec 与 libr1opus.so 保留不删**（so 抠取链仍依赖它），只是 TV 链路不用。**【决议关闭 2026-12-20】已确认按协议 PCM 实施，决议已补充进审查报告 §6 与 §10 阶段 4，本项不再是待确认问题。**（注：2026-12-21 协议 V1.2 已取消下行音频流，本决议现仅指上行；下行见 §3.3）
2. **~~r8.jar 与 smali 2.5.2 工具链获取~~ —— 已解决（2026-12-20）**：r8 3.3.75（Google Maven）+ smali 2.5.2 共 8 jar（阿里云，实际坐标 `org.smali:*:2.5.2`）已放入 `tools/` 并实测通过；版本已锁定，后续构建不再变动。
3. **~~android.jar 用 API 34 替代文档推荐 API 33~~ —— 已解决（2026-12-20）**：实测 javac/R8 全链路通过，无兼容问题。
4. **本地提示音格式与播放能力（协议 V1.2，M3-5 前置）**：提示音建议格式为 WAV PCM S16LE/16kHz/单声道；TtsPlayer 现播 Opus 解码后 16k PCM，WAV 解析与 AudioTrack 采样率/声道配置路径需真机验证，不得未验证宣称已支持。
5. **唤醒预缓冲行为（任务书 §7.4）**：500ms preroll 在 TV 链路的实际表现、`session.ready` 未返回时的音频处理、唤醒即说是否丢开头——M3-1/M3-2 联调验证。
6. **E 类 7 项决策（审查报告 §8）**：闹钟四件套与 TopKey 去留（涉及 smali A8/A9/A10 回滚）、libr1opus.so CBR 参数、so 抠取链在新构建下的完好性、UNI4MIC 备用模式、MicBridge 死开关、player 包整体去留。M3 前期不批量删除小智代码，统一推迟到 M3-7。
7. **WebConsole 裁剪的跨包 API 兼容**：player 的 DevCtl/Proxy/Fav 反调 device 8088；裁剪 API 前需逐条核对，否则 player 网页对应功能静默 404。
8. **版本控制基线——已完成（2026-12-20）**：`git init` 已完成，并以当前 2.0.5 源码树完成首次提交（`008878b 基线`），`.gitignore` 已入库，基线锚点就位。仓库含约 365MB 二进制基线（03-stock-rom 150MB、04-build-scripts 151MB），本地仓库无碍；若将来推送远程需评估体积或改用 LFS。
9. **~~R1 侧项目状态文档~~ —— 已建立（2026-12-20）**：`r1docs/R1_PROJECT_STATUS.md` 已创建，作为 R1 项目动态状态唯一权威记录（任务书 §9.3）；M3-0 已完成内容、实施约束与 M3-1 待办均已登记，后续每阶段完成后更新，只记录实际完成情况。
10. **自动发现协议前置依赖 —— 协议设计已更新并冻结（2026-12-20）**：`R1-TV_Communication_Design_V1.md` 已更新至 V1.1，第十六章 UDP 发现协议（`r1.tv.discover` / `tv.r1.discover.ack`）的消息格式、字段与重试策略已正式定义，R1 侧无需自行猜测消息格式。遗留待决策项仅为工程参数：WebSocket/UDP 发现端口数值（§16.8 #2/#3，M3-1 开工前确认）、开机自启实现细节（§16.8 #4，M3-1 设计期）、设备配对/认证（§16.8 #1，正式长期使用前）——均不得由 R1 单方面决定。
11. **本地提示音实施前置项（协议 V1.2，M3-5 开工前）**：①核心音频 APK assets 资产清单与首启复制实现方式；②扩展目录 `/sdcard/R1Voice/audio/` 的权限、可用性与 ADB 推送流程（API 25 真机存储权限待验证）；③提示音 WAV 格式与 TtsPlayer 播放能力真机验证（见第 4 项）；④`connected` 等非会话提示音的触发时机（协议允许不带 `session_id`，具体由 TV 侧决定）。注：`status`/`played` 取值、中断回执形态、去重与冲突处理、fallback 防递归、`session_id` 携带与校验规则已随 **V1.2 细节补充（2026-12-21）** 冻结（见 §3.3、协议 §7.2–§7.9），不再是待确认协议问题。

---

## 5. M3-0 验收门槛核对

| 验收项 | 状态 |
|---|---|
| 项目能独立正常构建 | ✅ 2026-12-20 双包构建成功并 Janus 验签 PASS（device 32.2MB / player 6.3MB）；工具链已锁定 `tools/`（r8 3.3.75 + smali 2.5.2 ×8 + android.jar API 34），JDK 17.0.10 经 `JAVA_HOME=F:/Java` 传入。连同 TV 侧同日验证（`:tv` assembleDebug + 1889 用例单测），**M3-0 验收门槛「两个项目均能独立正常构建」达成** |
| 已明确各自改动边界 | ✅ A/B/C/D/E 分类 + 15 处 smali 调用点 + 集成位置 + 「M3 前期不删小智代码、不动 arsc/签名、不改 XzBootstrap 签名」约束均已明确 |

---

## 6. 建议的下一步

1. ~~补齐工具链并跑通一次完整构建~~ —— 已完成（2026-12-20，见 §2.6 构建复现结果）。后续每次改动重复 `build_check.sh` + `build_rel_V205.sh` 即可。
2. ~~`git init` + 首次提交（基线锚点）~~ —— 已完成（2026-12-20，提交 `008878b 基线`）。
3. ~~与 TV 侧同步确认 §4.1 的 PCM 编码定论~~ —— 已定夺（2026-12-20，按协议 PCM 实施，决议已补充进审查报告 §6/§10）。

### 6.1 M3-1 R1 侧实施目标（2026-12-20 修订，取代初版「TvLinkWs 最小单向版」描述）

**范围界定：M3-1 只完成控制链路；不提前实施 PCM 音频传输（PCM 传输属 M3-2）。**

1. 新增 `TvLinkWs.java`：独立 TV 协议连接模块（以 XiaoZhiWs 的 OkHttp 连接管理骨架为模板），**不把 XiaoZhiWs 改造成双协议模块**。
2. 新增或完善 `TvConfig.java`：保存必要的连接配置与调试备用 TV 地址（日常以自动发现为准，协议 §16.6）。
3. 实现 UDP 自动发现客户端（`r1.tv.discover` / `tv.r1.discover.ack`，协议 V1.2 第十六章；端口数值待项目负责人在 M3-1 开工前确认）。
4. 实现自动连接、`hello` / `hello.ack` 握手与协议版本校验（`version: 1`）。
5. 实现断线重连与网络恢复处理：退避 `1s → 2s → 4s → 8s → 最长 30s`，成功连接后重置重试计数；TV IP 变化后重新发现并使用新地址。
6. `SessionController` 唤醒事件向 TV 发送 `wakeup`（WakeupBridge 本体不动，转发点在会话层）。
7. 接收 TV 会话控制消息（`session.ready` / `session.state` / `session.sleep`，并回 `session.sleep.ack`）。
8. 连接成功后保持待机，不启动录音；只有原厂唤醒事件才启动语音会话。
9. WebSocket 断开后清理旧语音会话，重连后不得恢复旧会话（协议 §11.1 / §16.2）。
10. 维持原厂 KWS 和原有音频采集生命周期不动。

**M3-1 验收**：真实 R1 被唤醒后，TV 能收到 `wakeup` 并正确返回 `session.ready`（任务书 M3-1 验收门槛）；同时必须通过任务书 §11.5 / 协议 §16.9 的 11 项自动连接验收（T15～T25）。真机验收待音箱到位，代码与 Mock 联调可先行。

---

## 7. 修订记录

| 版本 | 日期 | 修订内容 |
|---|---|---|
| 首版 | 2026-12-20 | M3-0 基线检查：六项任务全部核查通过；工具链补齐并实测可用；device/player 双包构建成功、Janus 验签 PASS；Git 基线提交 `008878b 基线` 完成；PCM 编码决议关闭（§4.1）。M3-0 验收门槛达成 |
| 第 2 版 | 2026-12-20 | ①§3 控制消息清单按协议 **V1.1（2026-12-20）** 统一：废弃初版误用的 `device.register` / `tts.played`（见 §3.1 历史错误记录），正式消息为 `hello` / `hello.ack`、`wakeup`、`session.ready`、`session.state`、`session.sleep` / `session.sleep.ack`、`tts.start` / `tts.end` / `tts.playback.done`、`error`、`ping` / `pong`；②新增 §3.2 自动发现与自动连接要求（负责人正式需求，M3-1 必须实现，协议 V1.1 第十六章）；③§4 更新状态文档条目、新增自动发现前置依赖状态（协议已冻结，端口数值待决策）；④§6.1 M3-1 计划由「最小单向版」扩展为完整 R1 侧目标（含自动发现/自动连接/会话控制消息/验收标准）；⑤同步建立 `r1docs/R1_PROJECT_STATUS.md`。初版已验证事实与结论全部保留未变 |
| 第 3 版 | 2026-12-21 | 按协议 **V1.2（2026-12-21，经双方确认）**：TV→R1 取消 TTS PCM 下行，改为本地提示音播放——§3 下行音频/控制消息/TV 依赖行更新（`audio.play` / `audio.playback.done` / `error`/`AUDIO_PLAYBACK_FAILED`；`tts.*` 为历史保留名称）；新增 §3.3 本地提示音播放要求（音频 ID、核心/扩展目录与查找优先级、fallback、打断、去重、TtsPlayer 复用约束）；§2.5 下行播放集成位置同步；§3.1 追加 V1.2 注记；§4 第 4 项改写为提示音格式验证并新增第 11 项实施前置项。R1→TV 上行 PCM、自动连接（§3.2）与全部既有会话语义不变；初版与第 2 版已验证事实全部保留 |
| 第 4 版 | 2026-12-21 | 同步协议 **V1.2 细节补充（2026-12-21，经双方确认）**：§3.3 播放消息与行为由三条重写为四条冻结规则——①`audio.play` 的 `session_id` 携带与校验及 `request_id`/`session_id` 职责区分（协议 §7.3）；②重复 `request_id` 去重与同 ID 不同 `audio_id` 协议冲突处理（协议 §7.9）；③回执字段冻结：`status=ok|interrupted`、`played=requested|fallback`（仅 `ok` 有意义，`interrupted` 省略）与中断回执 JSON 示例（协议 §7.4）；④播放打断最新请求优先、中断回执只关闭旧请求（协议 §7.6）；§3.3 查找规则补充 fallback 防递归（协议 §7.2）；§4 第 11 项移除「回执字段待双方确认」并注明已冻结。仅同步协议细节，第 3 版与更早版本已验证事实不变 |
