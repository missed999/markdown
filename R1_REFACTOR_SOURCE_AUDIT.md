# R1 音箱注入项目 · 改造前源码审查报告

> 审查对象：`Phicomm_R1_XiaoZhi_Client-2.0.5`（device 寄生 Pandora + player 寄生 EchoService + Janus 重打包工具链）
> 审查性质：**只读静态分析**。除本报告与 `R1_REFACTOR_FILE_INVENTORY.csv` 外，未修改、未删除、未移动任何现有项目文件。
> 构建基线以 `04-build-scripts/` 为准（2.0.5 实际构建输入）；`01-parasite-src/` 为过时的旧副本（文件更少、内容更旧，见 §8）。

---

## 1. 项目总体结构

```
Phicomm_R1_XiaoZhi_Client-2.0.5/
├── 01-parasite-src/          # 旧版注入源码副本（device 19 文件 + player 12 文件）——已过时
├── 02-reverse-smali/         # 逆向存档：device-patches(7 个补丁脚本母本) + device-uni_smali + player-patches
├── 03-stock-rom/             # 原厂基线 APK（EchoService、Unisound、Pandora、r1-client-v1.3.64）
├── 04-build-scripts/         # ★ 2.0.5 实际构建输入（本报告审查主体）
│   ├── device/               #   device 包：v2src(31 个 Java) + uni_smali(5306 个 smali 基线) + 构建脚本
│   │   │                     #     Unisound.apk 基线、libr1opus.so(300KB)、keep_v23.pro、javacp/*.jar、ui/
│   └── player/               #   player 包：plsrc(15 个 Java) + smali_echo/smali_exo + patch_*.py ×13 + ui/
├── 05-reverse-docs/          # 逆向结论文档（VERDICT-*、DIAG-*、AEC-solution、DEPLOY 等）
├── README.md / 安装使用说明_通用版.md / mission01.md
```

**无 Gradle 工程**：本项目的"构建"是脚本流水线——Java 源码用 javac + javacp/*.jar 编译为 classes.dex，前插进回编的 Unisound.apk（Janus CVE-2017-13156 顶替，依赖原厂 v1 签名不被破坏），再由 SoHost 包（`XiaoZhi_SoHost_V2.0.1.apk`，hasCode=false 的纯 so 宿主）解出 `libr1opus.so` 供运行时抠取。

**三个装机包分工**：

| 包 | 寄生宿主 | 进程 | 职责 |
|---|---|---|---|
| device（XzBootstrap.VERSION=2.0.5） | 原厂 Unisound/Pandora `com.phicomm.speaker.device` | 主进程 | 语音链路全部：唤醒桥接、音频劫持、Opus 编解码、小智 WS、Web 控制台(8088) |
| player（Boot.VER=pl-2.0.5） | 原厂 EchoService `com.phicomm.speaker.player` | 独立进程 | Web 播放控制台(8080)：点歌/有声书/蓝牙/闹钟界面，经 HTTP 反调 device 8088 |
| SoHost（V2.0.1） | 独立包（无 dex，hasCode=false） | — | 只做 `libr1opus.so` 载体，device 运行时从它抠 so |

---

## 2. 当前程序运行流程

**已从源码确认**（行号可查证）：

1. **注入启动**：原厂 `ExampleApp.onCreate()`（smali A1 钩子，`ExampleApp.smali:238`）在主进程守卫 `processName=="com.phicomm.speaker.device"` 下调用 `XzBootstrap.init(Context)`，随后照常执行原厂 `init()` 与 `startWindowsService()`。
2. **XzBootstrap.init**（XzBootstrap.java:73，幂等 AtomicBoolean）：后台线程内 `selfHostLibr1opus()` 从已装 SoHost 包抠出 `libr1opus.so`（312804 字节）落盘 files/ 并镜像到可执行目录 → `buildPipeline()`。
3. **buildPipeline**（XzBootstrap.java:266-542）：SessionLog.init → `new OpusCodec()`（静态块按候选路径 System.load）→ `new WakeupBridge(app, callback)`（反射挂 ROM 私有消息总线）→ `new XiaoZhiWs(listener)` → `new OtaClient(callback)` → 读 files/ 文件开关配置（`useUscTap` 默认开、`useBridge` 硬编码 false、`useUni4mic`/`useVoiceRec` 需旗标、ALC/增益/AEC）→ `VoicePower.boot()` → `new AudioCapture()`（**创建不启动**）→ `new SessionController(app, mic, opus, ttsPlayer, null, ws)` → **`mic.setFrameListener(session)`（关键接线，onFrame 是唯一分发点）** → `USC_KWS_ONLY=true`（自建 sherpa KWS 不启动）→ PlayerBridge/Fav/Prog/ProgProgress/Alarm.init → WebConsole.init(8088)。
4. **唤醒双通道**：
   - **smali 通道（决定开麦）**：原厂 USC KWS（四麦私有通道，不经标准 AudioRecord）唤醒 → handler 链 → `DefaultANTLaunchHandler.b()`（smali A4 钩子，替代原 playWakeupTips）→ `UscTap.onWakeup(ctx)` → 延迟 400ms 反射 `ctx.engine().enterASR()` → 原厂 `doEnterASR()` 开四麦录音。
   - **Java 通道（决定会话）**：`WakeupBridge` 用 `java.lang.reflect.Proxy` 动态代理 `android.os.MessageDispatchManager$MessageReceiver`，监听 bus 事件 `what=33554432`，解析唤醒词 → `callback.onWakeup(word)` → `SessionController` 开新会话（IDLE→CONNECTING）。
5. **音频采集（搭车模式，默认）**：原厂 `com/unisound/common/e.readData([BI)I`（smali A2，:750）与 `com/unisound/sdk/x.smali`（smali A3，:315）在原厂读到 PCM 时调 `UscTap.feed(buf,len)` 复制一份进 80 块环形队列。**寄生层永不开 AudioRecord**——IDLE 期麦完全归原厂。输出参数：16kHz / 原始 2ch（HAL）→ downmix mono / 16bit / 960 样点（60ms）帧 / 1920 字节；500ms preroll 环形预缓冲；搭车模式下自动挂一条常驻静音 AudioTrack 播放流作 AEC 参考（AudioCapture.java:825-855）。
6. **编码与上行**：`SessionController.onFrame` → `OpusCodec.encode()`（JNI libr1opus.so，16k mono 60ms 帧 → 24kbps opus 包）→ `XiaoZhiWs` 二进制帧发 `wss://api.tenclass.net/xiaozhi/v1/`（OTA 可覆盖 URL）。连接参数来自 `OtaClient`（8003 端口 OTA → token/wss URL/device-id）。
7. **下行与播放**：服务器 hello 握手（helloDone）→ 文本帧（tts start/stop、stt 文本）→ 二进制帧=裸 opus 包 → `SessionController.onTtsAudio` → `OpusCodec.decode` → `TtsPlayer`（AudioTrack 播 PCM，状态联动灯效）。状态机 `IDLE→CONNECTING→LISTENING→TTS_PLAYING→IDLE`，含 800ms 唤醒防抖、8s 无 TTS 看门狗、告别语即关会话。
8. **小智 MCP 业务（改造后将删）**：小智服务器下发工具调用 → `PlayerBridge`（10541 行）反射控制原厂播放器 + 访问 NAS MediaServer(8100)/lxserver(9527) 点歌、有声书、收藏；闹钟响铃借 PlayerBridge 播歌。

**推测（待真机验证）**：AEC 参考流对回声的实际抑制效果；UNI4MIC 直采模式（`src_uni4mic` 旗标）在当前固件上的可用性（05-reverse-docs/DIAG-v1.3.24 记录过验证）；libr1opus.so 的 CBR 确切参数。

---

## 3. 核心模块依赖关系

```mermaid
flowchart LR
    subgraph 原厂["原厂 Unisound/Pandora（smali 基线）"]
        EXAMPLEAPP[ExampleApp.onCreate]
        USC[USC KWS 四麦引擎<br/>NativeANTEngine]
        HANDLER[DefaultANTLaunchHandler.b]
        READDATA[e.readData / sdk.x.readData]
        ENTERASR[enterASR→四麦 HAL 开麦]
        SYNS[SpeechSynthesizer<br/>已被短路]
    end

    subgraph 底层["★ 底层硬件适配层（必须保留）"]
        XZ[XzBootstrap 启动编排]
        WB[WakeupBridge 总线反射]
        TAP[UscTap 音频劫持]
        AC[AudioCapture 四模式采集]
        U4M[Uni4micHalJNI 门面]
        OPUS[OpusCodec JNI]
        TTS[TtsPlayer 播放]
        LIGHTS[R1Lights 灯效]
        VP[VoicePower 语音开关]
        SL[SessionLog]
    end

    subgraph 会话["会话层（改造对象）"]
        SC[SessionController 状态机]
        WS[XiaoZhiWs 小智协议]
        OTA[OtaClient OTA/token]
    end

    subgraph 业务["小智专属业务（删除对象）"]
        PB[PlayerBridge MCP 10541行]
        WC[WebConsole 8088]
        FAV[Fav/Prog/ProgKeeper/<br/>ProgPlay/ProgProgress]
        MUSIC[MusicResume]
        HUD[ActivationHud/UiModern]
        KWS[KwsEngine 已停用]
        ALARM[Alarm/AlarmCache/<br/>AlarmVol/RingPlayer/TopKey]
    end

    EXAMPLEAPP -->|smali A1| XZ
    XZ --> WB & TAP & AC & OPUS & TTS & SC & WS & OTA & PB & WC
    USC -->|唤醒| HANDLER -->|smali A4| TAP
    TAP -->|400ms 反射| ENTERASR
    ENTERASR --> READDATA
    READDATA -->|smali A2/A3 feed| TAP
    TAP --> AC
    AC -->|onFrame| SC
    SC -->|encode| OPUS --> WS
    WS -->|onTtsAudio| SC --> OPUS --> TTS
    WB -->|onWakeup| SC
    SC --> LIGHTS
    NativeANTEngine -.->|smali A5/A6| VP
    SpeechManager -.->|smali A7| VP
    DefaultMusicHandler -.->|smali A8| MUSIC
    PhicommExternalMusicHandler -.->|smali A9| MUSIC
    PhicommKeyEventController -.->|smali A10| ALARM
    AC --> U4M
    KWS -.->|USC_KWS_ONLY=true 未启动| SC
```

**分层结论**：底层硬件适配层（唤醒桥/劫持/采集/JNI 编解码/播放/灯效/开关）与小智服务器**零耦合**，全部可保留；会话层把"音频管线"接到"小智服务器"，是改造手术区；业务层全部服务于小智 MCP。

---

## 4. 可删除文件清单（A 类 / DELETE，11 个 device Java + 2 个 smali 钩子回滚）

| # | 路径（device/v2src/cn/workbuddy/r1client/） | 功能 | 删除理由 | 依赖关系 | 删除风险 |
|---|---|---|---|---|---|
| A1 | `KwsEngine.java`（766 行） | 自建 sherpa KWS | `USC_KWS_ONLY=true` 已停用（XzBootstrap.java:60,491-498），纯死代码 | 无运行时调用者 | 同步清 `javacp/sherpa-onnx-classes.jar` 与 keep_v23.pro；无 smali 依赖，安全 |
| A2 | `OtaClient.java`（642 行） | 小智 OTA：token/wss URL/激活码校验 | 纯小智服务器业务，新架构直连 TV | XzBootstrap:352 持有；WebConsole 读 token | 删后需同步改 XzBootstrap/WebConsole 引用；无 smali 依赖 |
| A3 | `PlayerBridge.java`（10541 行） | 小智 MCP 音乐工具集：NAS 点歌/有声书/电台/收藏 + 反射控原厂播放器 | MCP 工具表上报小智服务器，全部属小智业务 | Alarm 响铃经它播歌；MusicResume 恢复播歌；ProgKeeper 是伴生 | **闹钟保留则需替代播放通道**；无 smali 直接调用（反射只向外） |
| A4 | `MusicResume.java`（679 行） | 唤醒暂停音乐/说完恢复 | 依赖 PlayerBridge 播歌；属小智体验补丁 | **smali A8/A9 六处调用**（DefaultMusicHandler:5570/5607/5685、PhicommExternalMusicHandler:1501/1519/1618） | ★删除必须同步回滚 smali A8/A9，否则原厂 NoSuchMethodError 崩溃 |
| A5 | `Fav.java`（1304 行） | NAS 点歌收藏 | 小智曲库业务 | WebConsole /api/fav；PlayerBridge | 无 smali 依赖 |
| A6 | `Prog.java`（431 行） | NAS 有声书收藏 | 小智曲库业务 | ProgPlay/ProgProgress/WebConsole | 无 smali 依赖 |
| A7 | `ProgKeeper.java`（101 行） | PlayerBridge 节目源保持 | PlayerBridge 伴生 | XzBootstrap:504 | 无 |
| A8 | `ProgPlay.java`（329 行） | 有声书播放执行 | 同上 | Prog | 无 |
| A9 | `ProgProgress.java`（115 行） | 听书进度记忆 | 同上 | XzBootstrap:518 启动 | 无 |
| A10 | `ActivationHud.java`（223 行） | 激活码悬浮窗 | 小智服务端绑定 UI | XzBootstrap:334（hud_on 旗标） | 无 smali 依赖 |
| A11 | `UiModern.java`（38 行） | ActivationHud 附属 UI | 同上 | ActivationHud | 无 |

**smali 侧可回滚**（02-reverse-smali/device-patches 母本，回滚=恢复原厂行为）：
- A8/A9 钩子回滚：`DefaultMusicHandler.smali`、`PhicommExternalMusicHandler.smali` 中 6 处 `invoke-static MusicResume`（删除 A4 时**必须**同步）。

---

## 5. 需要修改文件清单（B 类 / MODIFY，4 个 + 2 个配套）

| # | 路径 | 当前功能 | 存在的问题 | 具体修改方向 | 依赖它的文件 | 修改风险 |
|---|---|---|---|---|---|---|
| B1 | `XzBootstrap.java`（936 行） | 全模块初始化编排 + so 抠取 + 文件开关 | 串联了 ws/ota/PlayerBridge/Fav/Prog/Alarm 等待删模块 | 保留：so 抠取、OpusCodec/WakeupBridge/AudioCapture/SessionController/TtsPlayer/WebConsole(裁剪版)/VoicePower/R1Lights/CpuGovernor/DeviceCtl 初始化；删：ws/ota/PlayerBridge 系初始化；新增：TvLinkWs 初始化 + TV 地址配置 | smali A1 调 `XzBootstrap.init()`（ExampleApp.smali:238）——**类名方法签名不能变** | init 链路顺序错动会破坏 so 加载；`fillStatus` 供 WebConsole 的 JSON 字段被 player 反调 |
| B2 | `XiaoZhiWs.java`（845 行） | OkHttp WebSocket 客户端：hello 握手/重连/心跳/二进制帧 | 协议是小智专属（wss://api.tenclass.net、token/activation、MCP 工具上报、告别语） | **改造为 TvLinkWs 的骨架来源**：保留连接管理/重连/二进制帧收发；协议改 R1↔TV 简单 JSON+Opus；删 token/OTA/MCP | XzBootstrap、SessionController（Listener 8 回调） | Listener 接口形状（onTtsAudio/onStt 等）被 SessionController 依赖，改接口需同步 |
| B3 | `SessionController.java`（2992 行） | 会话状态机 IDLE/CONNECTING/LISTENING/TTS_PLAYING；onFrame 分发（KWS 喂帧+上行编码）；preroll 补发；看门狗；灯效联动 | hello 握手、STT 文本处理、告别语、MCP 依赖、VAD 打断遗留 | 保留：状态机骨架、onFrame 分发、上行增益/ALC、preroll、看门狗、麦的按需获取/释放；改：CONNECTING 触发源换成"TV 链路就绪"；删：小智协议消息处理/告别语逻辑；新增：唤醒事件→TV 的 JSON 通知、下行音频入口直接对接 TvLinkWs | XzBootstrap 关键接线 `mic.setFrameListener(session)`；R1Lights 联动；WebConsole 状态展示 | **状态机管着"谁开麦谁关麦"**：改坏会导致麦卡死（依赖原厂 enterASR/exitASR 平衡）或上行丢失；800ms 防抖与看门狗参数是实测结晶，勿动 |
| B4 | `WebConsole.java`（2328 行） | 8088 网页控制台：录音配置(AEC/ALC/增益/采集源)、状态卡、激活/服务器配置、收藏/闹钟/节目管理 | 大量卡片服务于小智/NAS 业务 | 保留：录音链路配置卡（**新架构调试刚需**）、会话状态卡、设备控制卡；删：激活码/OTA/服务器地址/曲库/收藏/闹钟/节目卡；新增：TV 地址配置卡；player 包 DevCtl/Proxy/Fav 反调的 /api 兼容或同步删 | XzBootstrap.fillStatus；player 的 DevCtl/Proxy/Fav 经 HTTP 调它 | player 控制台功能联动，改 API 要跨包同步 |
| B5（配套） | `keep_v23.pro` | R8/ProGuard keep 规则 | 随类删除失效 | 更新 keep 清单（KwsEngine 等移除，新增 TvLinkWs） | 构建脚本引用 | keep 漏项 → 类被裁 → smali 反射找不到 |
| B6（配套） | `javacp/`（okhttp/okio/orgjson/kotlin-stdlib/sherpa-onnx-classes.jar） | 编译 classpath | sherpa jar 只服务 KwsEngine | sherpa jar 可移除；okhttp/okio 保留（新 WS 继续用 OkHttp） | build 脚本 | 无 |

---

## 6. 需要重写或新增的模块（C 类 / REWRITE + 新增）

**重写的旧文件**：无必须整文件重写者。SessionController/XiaoZhiWs 均按 B 类"骨架保留、协议替换"处理更稳（重写风险在于这两类是全链路实测调优的载体，2770 行注释里记录了 20+ 个真机踩坑，重写=丢经验）。

**新增模块**（预计 3 个新文件，均在 `cn.workbuddy.r1client` 包内）：

| 新模块 | 职责 | 与现有模块关系 |
|---|---|---|
| ① `TvLinkWs.java` | R1↔TV 局域网 WebSocket 双向通道：上行 Opus 二进制帧（60ms/帧）+ 唤醒/开始/结束 JSON 控制帧；下行 TTS Opus 帧；断线重连 | 以 XiaoZhiWs 的连接管理骨架为模板改写（OkHttp）；对 SessionController 暴露与旧 Listener 等价的回调形状，最小化 B3 改动面 |
| ② `TvConfig.java`（可并入 WebConsole） | TV 端地址发现与配置（files/tv_host 或 mDNS/UDP 广播发现） | 替代 OtaClient 的"服务器地址"角色；WebConsole 加一张配置卡 |
| ③ 唤醒转发逻辑（并入 B3） | WakeupBridge.onWakeup → `{"type":"wakeup","word":...}` 发 TV；AudioCapture 帧开始/持续/结束的会话控制 | WakeupBridge 本体不动，转发点加在 SessionController.onWakeup |

**不新增**：音频采集（AudioCapture 保留）、编解码（OpusCodec 保留）、播放（TtsPlayer 保留）、灯效（R1Lights 保留）、语音开关（VoicePower 保留）——底层能力全部直接复用。

> **★ 补充决议（2026-12-20 · M3-0 已定夺）：音频编码按协议实施 PCM。**
> 经 M3-0 跨项目基线确认，R1↔TV 音频通道**不采用**本报告原建议的 Opus 帧方案（含 §10 阶段 4），
> 统一按冻结协议 `R1-TV_Communication_Design_V1.md` §4 实施：上/下行均为
> **PCM S16LE / 16000Hz / mono / 60ms 帧 / 1920 字节**（上行帧头按协议 §音频帧结构封装）。
> 理由：局域网带宽充裕（32 kB/s 量级）；R1 侧更简单（上行免编码、下行免解码）；格式固定不随 ASR 服务商变化。
> **OpusCodec 与 libr1opus.so 保留不删**（so 抠取链仍依赖），但 TV 链路不使用。
> 详见 `r1docs/R1_M3_0_BASELINE_REPORT.md` §4.1。后续若确需 Opus，须先走跨项目协议变更流程。

> **★ 补充决议（2026-12-21 · 协议 V1.2）：TV→R1 下行取消 PCM/TTS 音频流。**
> 协议 `R1-TV_Communication_Design_V1.md` V1.2（2026-12-21，经双方确认）取消 TV→R1 TTS PCM 下行：
> TV 发送 `audio.play`（audio_id），R1 本地查找播放提示音并回 `audio.playback.done`（fallback 与错误回执详见 M3-0 报告 §3.3）。
> 本报告原「下行 TTS Opus 帧 / 下行 PCM」描述（§6 ①、§10 阶段 4/6）相应作废；**上行 PCM 不变**。
> **`TtsPlayer`、`OpusCodec`、`libr1opus.so` 保留不删**，本地提示音优先复用现有播放能力（实施前调查，见 M3-0 报告 §3.3）。
> **★ 细节补充（2026-12-21 · 协议 V1.2 细节补充）**：中断回执（`status=interrupted`，关联原 `request_id`）、重复 `request_id` 去重与同 ID 不同 `audio_id` 冲突处理、fallback 防递归（只执行一次，`unknown_audio.wav` 缺失直接报错）、`session_id` 携带与校验四项规则已冻结——详见 M3-0 报告 §3.3 与协议 §7.2–§7.9；播放器实施约束（TtsPlayer 保留、实施前调查）不变。

---

## 7. 必须保留的文件清单（D 类 / KEEP，11 个 device Java + 全部 smali 钩子 + 工具链 + player 包）

### 7.1 device 注入源码（11 个）

| 文件 | 行数 | 不能删的原因 |
|---|---|---|
| `AudioCapture.java` | 1398 | 采集核心：四模式（usc_tap 默认/uni4mic/bridge/vrec）统一封装、downmix、preroll、AEC 参考流、增益/ALC。新架构的"原厂 PCM 获取"唯一来源 |
| `UscTap.java` | 157 | 音频劫持核心 + 唤醒→enterASR 触发器。**smali A2/A3/A4 三处调用它**，删除=原厂崩溃且采集归零 |
| `OpusCodec.java` | 158 | 编解码 JNI 封装（libr1opus.so）。上下行编解码复用，加载路径逻辑是 SELinux 实测结晶 |
| `TtsPlayer.java` | 476 | **音频播放器（非 TTS 模块）**：AudioTrack 播 Opus 解码后 PCM、播放停止/释放/让路。新架构播 TV 应答音频就靠它（★ 2026-12-21 协议 V1.2：TV 不再下发音频流，本地提示音播放是否复用 TtsPlayer 待实施前调查；本体保留不删） |
| `WakeupBridge.java` | 670 | 原厂唤醒监听底层实现（反射 Proxy ROM 总线 MessageDispatchManager）。新架构"唤醒事件转发"的数据源 |
| `com/unisound/jni/Uni4micHalJNI.java` | 107 | 复刻原厂 JNI 签名借载 /system/lib 四麦 HAL。备用采集模式门面；**包名类名签名不可改**（JNI 符号绑定） |
| `SessionLog.java` | 267 | 持久日志基础设施，全模块依赖（logcat 会被冲掉，rc.log 事后可查） |
| `R1Lights.java` | 1735 | 唤醒拾音灯/播报灯驱动（反射原厂灯控）。新架构唤醒/播报仍要点灯 |
| `VoicePower.java` | 329 | 语音软开关（省电模式）。**smali A5/A6/A7 三处调用**，删除=原厂崩溃 |
| `CpuGovernor.java` | 447 | CPU 调频，纯底层，与业务无关 |
| `DeviceCtl.java` | 232 | 设备控制（重启/音量等），WebConsole 依赖 |

### 7.2 smali 注入补丁（全部保留——它们是"寄生"本身）

| 补丁 | smali 文件:位置 | 调用/行为 | 保留理由 |
|---|---|---|---|
| A1 启动注入 | `com/phicomm/speaker/device/ExampleApp.smali:238` | → `XzBootstrap.init(Context)` | 新架构同样从这启动 |
| A2 采集喂数 | `com/unisound/common/e.smali:750` | → `UscTap.feed([BI)` | 原厂 PCM → 寄生层的唯一主通路 |
| A3 采集喂数 | `com/unisound/sdk/x.smali:315` | → `UscTap.feed([BI)` | 第二条 readData 路径 |
| A4 唤醒触发 | `com/unisound/vui/handler/launch/DefaultANTLaunchHandler.smali:159`（b() 整方法替换） | → `UscTap.onWakeup(Object)` | 不短路 playWakeupTips 就永远不进 ASR、不开麦、tap 零帧 |
| A5-A7 语音开关 | `NativeANTEngine.smali:1665,2334`、`SpeechManager.smali:23` | → VoicePower 三方法 | VoicePower 保留则钩子必须保留 |
| B' 唤醒词硬编码 | `UserPerferenceUtil.smali` getDefaultWakeupWord/getMainWakeupWord → 恒"小智小智" | 词源覆盖全部调用点 | 新架构唤醒词在 smali 层改（resources.arsc 动不得——Janus 依赖 v1 签名） |
| B' 绑定/升级闸门 | `UserPerferenceUtil.getDeviceBindState`→true、`getNeedInstallUpdate`→false、`PhicommInterceptHandler.onWakeupResult` 两分支短路 | 拆原厂三道唤醒闸门 | 原厂云已死，不拆则唤醒被"未绑定"掐断 |
| B' 原厂 TTS 短路 | `SpeechSynthesizer` playBuffer/playSynWav/playText/synthesizeText | 断原厂 TTS 出口 | 新架构同样不用原厂 TTS（播 TV 音频），保留可防双声道打架 |
| B' ASR 断连 | `ANTConfigPreference`/`aq.smali` ASR host→127.0.0.1、`MqttTransportChannel` stub | 原厂云端 ASR/MQTT 指向空转 | 防原厂连死云产生超时抖动 |
| B' 灯效三补丁 | `PhicommLightController.turnOnLoadingLight`(v1.3.84)、`PhicommLightListener.onRecognizeStart` 删灭灯(v1.3.148) | 呼吸灯短路、拾音灯定格 | 灯效归属 R1Lights 管理 |
| B' 启动音短路 | `PhicommInitializeHandler` playBeepSound×2 | 关启动音乐/无网提示音 | 新架构同样不需要 |

### 7.3 工具链与资源

- `04-build-scripts/device/build_v205.sh` / `build_rel_V205.sh` / `_gen_rel_v205.py` / `build_check.sh` / `janus_poc.py`（Janus 拼包+v1 签名校验核心）
- `04-build-scripts/device/libr1opus.so`（Opus JNI 库，300KB，armeabi-v7a）
- `04-build-scripts/device/Unisound.apk`（回编基线）、`04-build-scripts/device/uni_smali/`（5306 个 smali 基线，含全部钩子）
- `02-reverse-smali/device-patches/`（7 个补丁母本脚本）、`player-patches/`
- `04-build-scripts/player/` 全部（player 包 15 个 Java、patch_*.py ×13、smali_echo/smali_exo、EchoService_system.apk、janus_poc.py）——**player 包与语音链路正交，改造不触碰**
- `03-stock-rom/`（原厂基线对照）、`05-reverse-docs/`（踩坑记录，改造期间的"防雷手册"）
- `keep_v23.pro`、`javacp/`（见 B5/B6 微调）

---

## 8. 暂时无法确定的文件（E 类 / UNKNOWN，7 项）

| 文件/事项 | 缺什么证据 | 如何确认 |
|---|---|---|
| `Alarm.java`/`AlarmCache.java`/`AlarmVol.java`/`RingPlayer.java` | 本地闹钟不依赖小智服务器，但响铃走 PlayerBridge 播歌。新架构是否保留闹钟=产品决策 | 产品决策后：保留→需为其新增本地播放通道（或保留 PlayerBridge 最小播放面）；删除→同步删 WebConsole 闹钟卡与 TopKey 单击停闹钟逻辑 |
| `TopKey.java`（110 行） | smali A10 两处调用（单击/双击）。单击停闹钟+暂停音乐依赖业务层，双击切省电依赖 VoicePower | 决策同上；若删需回滚 `PhicommKeyEventController.smali:62,73` |
| `libr1opus.so` 内部实现 | 二进制无源码（ELF armeabi-v7a，300KB）。编码是否严格 CBR 24kbps、帧长处理细节 | 真机 SessionLog 已有编码统计；必要时 ndk 工具反汇编确认导出符号 |
| `XzBootstrap.selfHostLibr1opus` 的 so 抠取源 | 代码从"已装的 cn.workbuddy.r1client 包"抠 so（依赖 SoHost 先装）；构建脚本侧的打包路径未逐行核对 | 核对 build_rel_V205.sh 中 so 的嵌入位置与 312804 字节偏移逻辑（XzBootstrap.java:208） |
| UNI4MIC 备用模式当前可用性 | `src_uni4mic` 旗标模式（AudioCapture:513-651）在 2.0.5 无人实测记录；05-reverse-docs/DIAG-v1.3.24 记录过 v1.3.24 时点验证 | 真机 touch src_uni4mic 验证 openAudioIn(2) 句柄与数据 |
| MicBridge（TCP 5013 bridge 模式） | mission 清单中的"MicBridge"**没有独立 Java 文件**——它内嵌在 AudioCapture（BRIDGE_PORT=5013，AudioCapture:220-391），且 XzBootstrap:404 硬编码 `useBridge=false` 已禁用 | 确认为实验遗留代码；保留不动（死开关）或后续裁剪 |
| player 包 15 文件整包去留 | 与语音链路正交；改造后 NAS 点歌业务失去小智触发方，仅剩网页手动入口 | 产品决策：整体保留（网页仍可用）或下线；`DevCtl/Proxy/Fav` 反调 device WebConsole API，B4 改造时需跨包核对 |

**附注**：`01-parasite-src/` 为过时旧副本（比 04-build-scripts 少 12 个文件且内容更旧，diff 确认）。**不参与构建**，建议保留作历史参考但绝不以它为准做任何判断。

---

## 9. 改造风险

1. **删 Java 类 → smali 调用不存在的方法 → 原厂进程崩溃（最高风险）**。已核实的直接调用点共 15 处：UscTap×3（A2/A3/A4）、VoicePower×3（A5/A6/A7）、MusicResume×6（A8/A9）、TopKey×2（A10）、XzBootstrap×1（A1）。删除任何被调类必须同步回滚对应 smali，且要在回编后用 dexdump 核对无悬空引用。
2. **删除初始化模块导致原厂崩溃**：XzBootstrap.init 是唯一入口（ExampleApp.smali:238 硬编码调用）。类名/方法签名不能变；init 内部删减只影响注入侧，不影响原厂（init 异常已被 try-catch 包裹的部分除外——注意 buildPipeline 主体不在 try 内，任何初始化抛错会沿 onCreate 传播）。
3. **原厂 Unisound 唤醒能力**：依赖三个补丁的"三位一体"——patch_wakeword（唤醒词）、patch_bindgate（拆绑定/无网闸门）、patch_enter_asr（直接 enterASR）。任何一个回滚都会导致"唤醒后无声"。原厂 KWS 走四麦私有通道，与寄生层 AudioRecord 无冲突——只要维持 `USC_KWS_ONLY`（寄生层不常驻开麦）。
4. **音频劫持失效**：A4（开麦触发）+ A2/A3（喂数）+ SpeechSynthesizer 短路（防 TTS 争麦）四件套是一个整体。尤其是 400ms 延迟 enterASR（UscTap:130）——提前会被 doCancelEngine 秒关（23ms 实测），这是最难排查的隐性时序。
5. **麦克风资源释放**：麦的开关由原厂 enterASR/exitASR 平衡；SessionController 看门狗（CONNECTING/LISTENING 超时收会话还麦）是防卡死的最后防线。改造会话层时必须保留看门狗与 IDLE 还麦语义，否则"麦克风无法释放→原厂 KWS 永远罢工"。
6. **Opus so 丢失**：三条链都可能断——SoHost 包没装（抠取源缺失）、构建脚本未嵌入 so、SELinux 拒绝 execute。改构建配置后必须真机验证 `so load OK` 日志路径。
7. **Android 版本兼容**：整套机制锁死在 R1 固件 3448（原厂 Android 7 + Janus 适用窗口）。任何"升级构建/换 SDK"操作都可能破坏 Janus 重打包（v1 签名校验、前插 dex 布局）。**不要动 resources.arsc**（patch_wakeword 注释明确：改一字节即 INSTALL_FAILED）。
8. **APK 重打包/签名/Janus 流程**：build_rel_V205.sh + janus_poc.py 是唯一通路；回编 smali 后必须跑 v1 签名摘要校验（脚本已内置）。改造期间只动 dex 层（Java+smali），不碰 arsc/Manifest 二进制（SoHost 的 hasCode=false 补丁除外，那是独立小包）。
9. **原厂 APK 资源与 assets**：`uni_smali` 基线内的原厂 res/assets 仍被原厂 UI/服务引用——一律不动。player 包 assets（网页）独立于 device。
10. **跨包 API 耦合**：player 的 DevCtl/Proxy/Fav 反调 device WebConsole(8088) API；WebConsole 裁剪时若删接口，player 网页对应功能会静默 404（不崩溃但报错）。

---

## 10. 推荐实施顺序（仅规划，本阶段不执行）

1. **阶段 0（不动代码）**：真机基线留档——装 2.0.5 采集 logcat/rc.log/SessionLog、验证唤醒→上行→播报全链路，作为改造对照。
2. **阶段 1（保底层）**：构建最小化——只删 A 类纯业务（Fav/Prog 系/ActivationHud/UiModern/KwsEngine/OtaClient），同步 keep_v23.pro；先不动 VoicePower/MusicResume/TopKey（smali 依赖），真机回归"唤醒→tap 有帧→WS 连接"。
3. **阶段 2（解耦会话）**：B3 SessionController 剥离小智协议依赖（删 hello/告别语/MCP/STT 文本处理，保留状态机+onFrame 分发+看门狗），XzBootstrap 同步删 ws/ota 初始化；此阶段允许"能编译、能采集、不上行"的中间态。
4. **阶段 3（唤醒通知）**：新增 TvLinkWs（先只做单向 JSON：wakeup 事件）+ TvConfig；WakeupBridge.onWakeup 转发 TV。真机验证：TV 能收到唤醒。
5. **阶段 4（上行音频）**：TvLinkWs 扩展二进制通道（★ 2026-12-20 决议：上行按协议统一 PCM，不做 Opus 编解码，见 §6 补充；★ 2026-12-21 协议 V1.2：下行已无 PCM/TTS 音频流，改为 `audio.play` 本地提示音）；SessionController 上行改投 TvLinkWs。真机验证回环。
6. **阶段 5（TV 端 ASR+业务）**：电视端接 ASR/命令解析与提示音反馈（★ 2026-12-21 协议 V1.2：TV 端不再做 TTS 下行；本项目范围外）。
7. **阶段 6（提示音播放联调）**：TV `audio.play` → R1 本地提示音查找播放与完成回执全链路联调（★ 2026-12-21 协议 V1.2，原「TV 应答音频解码播放」作废；验收含中断回执、去重与冲突、fallback 防递归、`session_id` 校验，见协议 §7.2–§7.9 / 验收 T26–T31）；灯效/打断等体验对齐。
8. **阶段 7（收尾清理）**：MusicResume+smali A8/A9 回滚、TopKey/闹钟产品决策、WebConsole 最终裁剪、player 包去留、文档更新。

---

## 11. 审查结论

- **项目是否适合直接改造：适合，且条件比预期好。** 架构上"底层硬件适配层"与"小智业务层"分界清晰：UscTap 搭车采集、WakeupBridge 总线监听、OpusCodec/TtsPlayer/Uni4micHalJNI 全部与小智服务器零耦合，`mission02` 要求的每一条底层能力（原厂唤醒保留、USC Tap 音频劫持、PCM→Opus、AudioTrack 播放、会话控制）都已存在且经过 2 年真机调优。
- **已存在的核心能力**：原厂四麦唤醒（KWS 私有通道+总线事件双通道）、搭车式音频劫持（不占麦、吃原厂波束成形流）、Opus 16k/mono/60ms/24kbps 编解码（自持 so）、AudioTrack 播放与释放、AEC 参考流、语音软开关、灯效联动、持久日志、完整 Janus 重打包工具链。
- **必须重写的部分**：严格来说只有"小智协议"这层皮——XiaoZhiWs 的 wss/token/MCP 协议（~300 行）与 SessionController 的小智消息处理（~1000 行）。建议改造而非重写这两个文件，保住 2770 行注释里的真机踩坑经验。
- **最大技术风险**：① Java↔Smali 的 15 处硬调用点（删类不同步回滚=原厂崩溃）；② 麦克风开/关的平衡链（enterASR/exitASR/看门狗）被改坏=永久卡麦；③ Janus 约束（不可碰 arsc、不可重签、锁死固件 3448）。
- **必须在真机验证的问题**：AEC 参考流实际效果、UNI4MIC 备用模式可用性、libr1opus.so 抠取链在新构建下完好、唤醒→400ms→enterASR→readData 时序在改造后不变、WebConsole 裁剪后 player 反调 API 的兼容性。
- **下一阶段最适合先开发**：**阶段 1（A 类纯业务删除）+ 阶段 3（TvLinkWs 最小单向版：唤醒事件 JSON 上报 TV）**。前者零风险验证构建链，后者以最小改动（新增 1 个类 + WakeupBridge 一处转发）跑通"R1→TV"第一帧消息，为后续音频双通道铺路。

---

*审查方法：全量阅读 device 31 个 Java（31533 行）+ player 15 个 Java（9407 行）关键文件、7 个 device 补丁脚本、13 个 player patch 脚本头部、构建脚本关键段；对 uni_smali（5306 smali）做全量交叉引用扫描（`cn/workbuddy/r1client` 命中 15 处）；对照 05-reverse-docs 逆向结论与 03-stock-rom 基线。文件级明细见 `R1_REFACTOR_FILE_INVENTORY.csv`。*
