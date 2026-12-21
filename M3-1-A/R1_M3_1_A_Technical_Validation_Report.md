# M3-1-A（R1 端）WebSocket Client 技术验证实施报告

- **阶段**：M3-1-A（R1 端，Java-WebSocket 1.6.0 依赖集成与真机运行技术验证；非正式通信功能开发）
- **日期**：2026-12-21
- **依据**：`M3_Master_Taskbook.md`（V1.3）、`R1-TV_Communication_Design_V1.md`（V1.2）、`r1docs/R1_PROJECT_STATUS.md`、`r1docs/R1_M3_0_BASELINE_REPORT.md`、`r1docs/R1_REFACTOR_SOURCE_AUDIT.md`
- **结论摘要**：Java-WebSocket 1.6.0 + SLF4J API 2.0.13（NOP provider）已进入 `04-build-scripts/` 正式构建链；javac、R8、dex、Smali 合并回编、Janus v1 验签全部通过；最终 APK 在 **R1 真机（Android 5.1.1 / API 22）** 上成功运行 `WebSocketClient`，经局域网连接测试 Server（路径 `/api/v1/r1/audio`、子协议 `r1-tv-audio`），完成 `M3-1-A PING` / `M3-1-A PONG`、主动关闭、重复连接/断开与连接失败恢复。**A1～A9 PASS（A7 R1 平台兼容 Android 5.1.1 / API 22 PASS）；A10 NOT TESTED（受既有 OpusCodec 基线问题阻断完整唤醒会话，非本阶段改动引入）**。详见 §7、§12。

---

## 1. 修改文件清单

### 1.1 正式纳入工程的改动

| 文件 | 改动 | 说明 |
|---|---|---|
| `04-build-scripts/device/javacp/Java-WebSocket-1.6.0.jar` | 新增 | Maven Central 原版 jar（140,686 B，SHA-1 `52d7f6dc...`） |
| `04-build-scripts/device/javacp/slf4j-api-2.0.13.jar` | 新增 | SLF4J API（68,605 B，SHA-1 `80229737...`） |
| `04-build-scripts/device/javacp/slf4j-nop-2.0.13.jar` | 新增 | SLF4J NOP provider（4,940 B，SHA-1 `f46230af...`）；R8 按可达性裁剪，不整包保留 |
| `04-build-scripts/device/keep_v23.pro` | 修改 | 仅新增最小 keep 规则 `-keep class org.slf4j.nop.NOPServiceProvider { *; }`（供 `slf4j.provider` 反射加载） |
| `04-build-scripts/device/build_rel_V205.sh` | 修改 | R8 程序输入列表追加 3 个 jar（`v22client.jar` 之后；非 `--lib`，确保打包进 dex） |
| `04-build-scripts/device/build_v205.sh` | 修改 | 同上，保持测试线脚本与发布线脚本一致（本阶段实际构建只执行 `build_rel_V205.sh`） |
| `04-build-scripts/device/v2src/cn/workbuddy/r1client/m3validation/M3ValidationWsClient.java` | 新增 | **临时技术验证组件**（独立包，标注 TEMP/M3-1-A，非正式协议实现） |
| `04-build-scripts/device/v2src/cn/workbuddy/r1client/WebConsole.java` | 修改（临时） | 在 `doAct` 末尾新增临时入口 `op=m3ws`（`v=start|stop|send|status`），明确标注 M3-1-B 前删除；其余行为未动 |
| `r1docs/R1_M3_1_A_Technical_Validation_Report.md` | 新增 | 本报告 |
| `r1docs/R1_PROJECT_STATUS.md` | 更新 | 登记 M3-1-A 实际结果、发现项与下一步 |
| `r1docs/R1_REFACTOR_SOURCE_AUDIT.md` | 追加 | §6 追加 M3-1-A 技术验证记录块（不改写既有调查事实） |
| `r1docs/evidence/m3-1-a/*` | 新增 | 构建日志、依赖信息、dex/APK 完整性核对、测试 Server 源码与运行日志、R1 关键日志与状态摘要 |

### 1.2 明确未修改（保持基线）

未修改 `01-parasite-src/`、`04-build-scripts/device/uni_smali/`（全部 Smali Hook A1～A10）、`Unisound.apk`、`resources.arsc`、Manifest、原厂签名文件、`libr1opus.so`、`SessionController.java`、`TtsPlayer.java`、`OpusCodec.java`、`AudioCapture.java`、`WakeupBridge.java`、`XzBootstrap.java`、`VoicePower.java`、`R1Lights.java`、`keep_v23.pro` 既有规则；未实现任何正式协议消息（无 `hello/hello.ack`、无 `wakeup/session.ready`、无 UDP `52180` 发现、无自动重连、无 PCM、无音频播放）。

> 构建脚本的临时版本注入会在构建前临时改写 `XzBootstrap.java` 的 `VERSION` 串并在结束时自动还原；构建后 `git status` 确认 `XzBootstrap.java` 无差异（测试序列 `1.3.329` 保持）。

---

## 2. 依赖来源与版本（A1/A2）

| 项 | 值 |
|---|---|
| Java-WebSocket | `org.java-websocket:Java-WebSocket:1.6.0`，来源 `https://repo1.maven.org/maven2/org/java-websocket/Java-WebSocket/1.6.0/Java-WebSocket-1.6.0.jar` |
| Java-WebSocket jar | 140,686 B；SHA-1 `52d7f6dc1b06607d4d12e438c840c25f1a0bb854`；SHA-256 `eae29213e4f16515639c28957200f011b3967fffcada1962cf0255d24919c22f` |
| Java-WebSocket POM 传递依赖 | 仅 `org.slf4j:slf4j-api:2.0.13`（`slf4j.version` 属性），无其他 compile 依赖 |
| SLF4J API | `org.slf4j:slf4j-api:2.0.13`，来源 Maven Central；68,605 B；SHA-1 `80229737f704b121a318bba5d5deacbcf395bc77`；SHA-256 `e7c2a48e8515ba1f49fa637d57b4e2f590b3f5bd97407ac699c3aa5efb1204a9` |
| SLF4J NOP | `org.slf4j:slf4j-nop:2.0.13`，来源 Maven Central；4,940 B；SHA-1 `f46230afff57b938ff9e7ac315270a83fdf21e87`；SHA-256 `8962a107b4a8bdf80b6c17e470cd3614ad3329643833ff5cf0c60c7dce9deaac` |
| 字节码版本 | Java-WebSocket 1.6.0 主类 major 51（Java 7）+ `META-INF/versions/9/module-info.class`；SLF4J API 2.0.13 major 52（Java 8）+ module-info；R8 `--min-api 22` 正常处理 |

证据：`evidence/m3-1-a/dependency_info.txt`。

### 2.1 SLF4J 2.x Provider 加载机制实测与选定方案（重点）

1. **发现**：SLF4J 2.0.13 `LoggerFactory.bind()` 默认经 `ServiceLoader.load(SLF4JServiceProvider.class)` 读取 `META-INF/services/org.slf4j.spi.SLF4JServiceProvider`；若找不到 provider，会打印 `No SLF4J providers were found.` 并回退内部 `NOP_FallbackServiceProvider`（仍可运行，但产生警告且并非显式绑定）。
2. **R1 构建链路的限制**：Janus 打包只向原厂 APK 前置 `[dex][libr1opus.so]`，**不新增 / 不修改 APK 内的资源条目**（否则破坏 v1 签名摘要与 Janus 流程，任务明确禁止）。原厂 `Unisound.apk` 无 SLF4J service 描述文件，因此 ServiceLoader 在 R1 上无法发现 `slf4j-nop` 的 provider。
3. **选定方案**：`slf4j-api 2.0.13 + slf4j-nop 2.0.13`，在测试组件类加载时（首次调用 SLF4J 之前）设置 `System.setProperty("slf4j.provider", "org.slf4j.nop.NOPServiceProvider")`。SLF4J 2.0.13 `LoggerFactory.loadExplicitlySpecified()` 支持该属性，经反射加载 provider；`keep_v23.pro` 仅保留 `NOPServiceProvider` 类全部成员（jar 仅 4.9 KB，无大型日志框架）。
4. **真机证据**（`evidence/m3-1-a/r1_ws_test_logcat.txt`）：
   - `W/System.err: SLF4J(I): Attempting to load provider "org.slf4j.nop.NOPServiceProvider" specified via "slf4j.provider" system property`
   - `M3_1A_WS: slf4j_provider_prop=org.slf4j.nop.NOPServiceProvider factory=org.slf4j.helpers.NOPMDCAdapter logger=org.slf4j.helpers.NOPLogger`
   - 未出现 `No SLF4J providers were found`、`NoClassDefFoundError` 或 SLF4J 初始化异常；Java-WebSocket 内部日志经 NOP 正常抑制，验证组件关键日志走 `android.util.Log`（tag `M3_1A_WS`）。
   - 说明：R8 对无操作辅助类做了合并/裁剪（`NOPLoggerFactory` 被合并进 `NOPMDCAdapter` 形态，`-dontobfuscate` 下类名仍可见），不影响 NOP 行为与接口实现。

### 2.2 API 24+ 引用核查（Java 8 API 风险）

- SLF4J 2.0.13 的 fluent API 类（`LoggingEventBuilder` / `DefaultLoggingEventBuilder` / `NOPLoggingEventBuilder`）引用 `java.util.function`（Android API 24+ 才有；R1 实际为 API 22）。
- 当前 Java-WebSocket 只使用经典 `Logger` 方法；R8 `--release` 裁剪后，对 R8 输出 smali 全量检索 `java/util/function` 与 `java/lang/invoke` 引用均为 **0**（`evidence/m3-1-a` 实测），最终 dex 中不存在对 API 24+ 类库的引用。
- 风险提示：若后续正式代码使用 SLF4J 2.x fluent API（`atDebug()` 等）或保留相关接口方法，R1（API 22）可能因 `java.util.function` 缺失受影响；正式实施应继续只用经典日志方法，或在真机验证后再开放。

---

## 3. javac classpath 修改说明（A3）

- 现有脚本：`-cp "$ACKP/*"`（`ACKP="$HERE/javacp"`），因此把 3 个 jar 放入 `04-build-scripts/device/javacp/` 后自动进入 javac classpath，**无需改 javac 命令行**。
- `build_rel_V205.sh` 的 javac 实际结果：`javac rc=0`、`classes: 146`、`0 error`（仅有既有 deprecation / unchecked 提示）；关键 class（`XzBootstrap`、`SessionController`、`TtsPlayer`、`AudioCapture`、`WakeupBridge`、`OpusCodec` 等）齐备断言通过。
- 证据：`evidence/m3-1-a/javac_v166.txt`、`evidence/m3-1-a/build_rel_V205_console.txt` 第 18～21 行。

---

## 4. R8 与 keep 规则修改说明（A4）

- **必须用 program inputs，而不是 `--lib`**：`--lib` 表示由原厂 APK dex 提供、不打包；原厂 APK 不含 Java-WebSocket/SLF4J，因此将 3 个 jar 追加到 R8 输入列表（`v22client.jar`、`sherpa-onnx-classes.jar`、`kotlin-stdlib.jar` 之后），R8 按可达性裁剪并把所需类写入 `v22out/classes.dex`。
- `keep_v23.pro` 仅新增：
  ```text
  -keep class org.slf4j.nop.NOPServiceProvider { *; }
  ```
  未使用 `-keep class org.java_websocket.** { *; }` 或 `-keep class org.slf4j.** { *; }` 等整包规则；`cn.workbuddy.r1client.**` 既有规则覆盖临时验证包。
- **R8 结果**：`R8 rc=0`；stand-alone dex `classes.dex` 1,013,648 B；stand-alone `method_ids = 4376`。
- **R8 日志警告**：仅既有 `org.jetbrains.annotations` 缺失提示（sherpa 相关）与多 jar `META-INF/MANIFEST.MF` / `module-info.class` 资源重名提示；R8 输出仅使用 `classes.dex`，`--ignorewarnings` 既有配置生效，R8 返回码 0，无类缺失错误。
- 证据：`evidence/m3-1-a/r8_v166.txt`、`evidence/m3-1-a/build_rel_V205_console.txt` 第 22～33 行。

---

## 5. dex 依赖完整性与类冲突检查（A5）

| 指标 | 结果 |
|---|---|
| 最终合并 dex `v22_merged.dex` | 7,062,080 B（基线约 6,993,292 B，新增约 68,788 B） |
| `method_ids` | 45,755 / 65,536（余量 19,781；`PARASITE + SHERPA + MusicResume PRESENT: OK`） |
| `class_defs_size` | 5,659（`evidence/m3-1-a/merged_classes.txt`） |
| 重复类描述符 | `uniq -d` 无输出（0 个重复） |
| `uni_smali/` 与新增包冲突 | 0（`org/slf4j`、`org/java_websocket`、`m3validation` 在原厂 smali 中均不存在） |
| 新增依赖/验证类 | 72 个：`org/java_websocket/*` 42 个、`org/slf4j/*` 26 个、`cn/workbuddy/r1client/m3validation/*` 4 个（明细 `evidence/m3-1-a/added_dependency_classes.txt`） |
| 最终 APK 前置 dex 关键类 | `WebSocketClient`、`Draft_6455`、`Protocol`、`slf4j.LoggerFactory`、`slf4j.Logger`、`NOPServiceProvider`、`NOPLogger`、`M3ValidationWsClient` 各命中 1；既有 `XzBootstrap/SessionController/TtsPlayer/AudioCapture/WakeupBridge` 仍各命中 1 |

- 最终 APK：`XiaoZhi_Unisound_V2.0.5.apk`，**32,311,271 B**（基线 `release/xiaozhi_Unisound_v2.0.5.apk` 32,242,483 B，增量 68,788 B，与 dex 增量一致）。
- 证据：`evidence/m3-1-a/apk_integrity_check.txt`、`merged_classes.txt`、`added_dependency_classes.txt`。

---

## 6. Janus 构建与验签结果（A6）

- `janus_poc.build_janus()` + `verify_v1()` 结果：**PASS**。
  - `size=32,311,271`；`head8=dex\n035\0`；`ZIP 首次 PK@7,374,884`；`prefix=7,374,884 B`；`ELF in prefix: 1 @[7,062,080]`（即 `[dex 7,062,080][libr1opus.so 312,804][原厂 ZIP]`）。
  - `MANIFEST 条目摘要: ok=131 bad=0`、`CERT.SF sha-256-digest-manifest: OK`、`CERT.RSA(PKCS#7) 验签: OK`、签名盲区 `0..7,374,884` 正确。
- 原厂内容未变化核对（基线 APK vs 新 APK）：
  - Zip 条目数 134 vs 134，顺序一致；**全部 134 条目的 CRC / 压缩后大小 / 原始大小 / 解压内容均一致**（`entry_metadata_diff_count=0`、`entry_content_mismatch=0`）。
  - `AndroidManifest.xml`、`resources.arsc`、`META-INF/MANIFEST.MF`、`META-INF/CERT.SF`、`META-INF/CERT.RSA` 逐字节一致（SHA-256 记录在 `evidence/m3-1-a/apk_integrity_check.txt`）。
  - 原厂壳 `Unisound.apk` SHA-256 仍为 `a0548242...bd7`（与构建前一致）。
- 证据：`evidence/m3-1-a/build_rel_V205_console.txt` 末尾 §[6/6]、`evidence/m3-1-a/apk_integrity_check.txt`。

---

## 7. R1 真机测试环境、测试步骤与验收结果（A7/A8/A9/A10）

### 7.1 真机环境

| 项 | 值（实测） |
|---|---|
| 设备 | `rk322x-box` / `phicomm` / `rk322x_echo`，序列号 `CBEAU1096K01226` |
| **Android 版本** | **5.1.1 / API 22**，`LMY49F release-keys`，构建日期 2018-06-26 |
| 设备 IP | `192.168.1.106`（wlan0，`adb connect 192.168.1.106:5555`） |
| 测试 PC | Windows，`192.168.1.105`，JDK 17.0.10 |
| 应用包 | `com.phicomm.speaker.device`，`versionName=V3.2.5.2-`，`versionCode=2`，`targetSdk=21` |
| 安装方式 | 将 `XiaoZhi_Unisound_V2.0.5.apk` 推送到 `/data/local/tmp/` 后：`adb shell "sh -c 'pm install -r /data/local/tmp/XiaoZhi_Unisound_V2.0.5.apk'"` → **Success**（18 s） |
| 安装前本机状态 | 原 `/data/app/.../base.apk` 为 31,254,519 B（2025-03-20），不含 `cn/workbuddy/r1client`（纯原厂/旧包）；安装后为 32,311,271 B（本次产物），路径 `/data/app/com.phicomm.speaker.device-2/base.apk` |

> **设备平台基线**：R1 真机为 **Android 5.1.1 / API 22**（`ro.build.version.release=5.1.1`、`ro.build.version.sdk=22`）；TV 端 T1 为 Android 7.1.2 / API 25。R8 `--min-api 22` 与 R1 平台一致；本报告按 R1 实际平台（API 22）完成验证。

> **环境怪癖（非本阶段代码问题）**：该 ROM 的 `/sbin/adbd` 对直接经 `adb shell` 执行 `pm ...` 会以 `create_subproc_thread: create_subproc not support <...>` 拒绝，导致 `adb install` 循环重试挂起；用 `sh -c` 包裹 `pm install` 可正常安装。后续自动化需知悉。

### 7.2 测试 Server 与临时配置

- **T1 测试机状态**：`192.168.1.101` ping 超时不可达，无法复用 TV M3-1-A 的 debug Server。
- **替代方案（已明确记录）**：在 PC（`192.168.1.105`）运行 `evidence/m3-1-a/server/M3TestWebSocketServer.java`（使用**同一冻结库 Java-WebSocket 1.6.0 `WebSocketServer`**，`0.0.0.0:52181`，`setReuseAddr(true)`，强制路径 `/api/v1/r1/audio`、子协议 `r1-tv-audio`，收到 `M3-1-A PING` 回 `M3-1-A PONG`；不实现任何正式协议消息）。R1 经真实 Wi-Fi 局域网直连（服务端日志显示 `remote=/192.168.1.106:<port>`），未使用 adb reverse。
- **R1 临时配置**：`/data/data/com.phicomm.speaker.device/files/m3_1_a_test.conf`：
  ```text
  host=192.168.1.105
  port=52181
  ```
  由 `run-as` 写入；测试组件每次 `start` 读取 `host/port`，路径与子协议固定为冻结值 `/api/v1/r1/audio`、`r1-tv-audio`。
- **R1 控制入口**：`adb forward tcp:18088 tcp:8088` → `GET http://127.0.0.1:18088/api/act?op=m3ws&v=start|stop|send|status`（WebConsole 仅绑 127.0.0.1:8088）。
- **App 启动**：`am start -n com.phicomm.speaker.device/.ui.MainActivity`；启动日志确认 `xz pipeline ready (USC-KWS-ONLY...)`、`bus wakeup register=true`、`tts init ok=true`、`web console on http://127.0.0.1:8088/`、`/api/status` 返回 `ver=2.0.5`、`session.state=IDLE`。

### 7.3 验收结果（A1～A10）

| 编号 | 验收项目 | 结果 | 依据/说明 |
|---|---|---|---|
| A1 | Java-WebSocket | **PASS** | 1.6.0 进入 `javacp/` 与 R8 程序输入，最终 APK dex 含 42 个 `org/java_websocket/*` 类 |
| A2 | SLF4J | **PASS** | API 2.0.13 唯一版本，无冲突；NOP provider 通过 `slf4j.provider` 属性实际加载，真机日志 `SLF4J(I): Attempting to load provider ...`，无 provider 警告/异常 |
| A3 | javac | **PASS** | `javac rc=0`，146 classes，0 error；关键 class 齐备 |
| A4 | R8 | **PASS** | `R8 rc=0`，classes.dex 1,013,648 B，method_ids 4376；无类缺失错误（仅既有注解/资源重名警告） |
| A5 | dex | **PASS** | 合并 dex 7,062,080 B，method_ids 45,755 < 65,536；5659 classes；0 重复类；新增 72 类完整；关键类均在最终 APK 前置 dex 中 |
| A6 | Janus | **PASS** | `verify_v1` PASS（131 条 MANIFEST 摘要全对、CERT.SF/RSA OK、盲区正确、ELF 在 prefix 内）；原厂 134 zip 条目/Manifest/resources/签名文件逐字节不变 |
| A7 | R1 平台兼容（Android 5.1.1 / API 22） | **PASS** | R1 真机实测 `release=5.1.1`、`sdk=22`；Client 初始化/连接/PING-PONG/断开清理/失败恢复均正常（同 §7.4） |
| A8 | 通信 | **PASS** | 路径 `/api/v1/r1/audio`、子协议 `r1-tv-audio`，HTTP 101，`M3-1-A PING` → `M3-1-A PONG` 完成（自动首发 + 手动重发均成功）；对照 Server 为 PC 侧 Java-WebSocket 1.6.0 Server（真实 T1 应用联调待 M3-1-B） |
| A9 | 断开清理 | **PASS** | 主动 `close(1000)`：客户端 `client_closed code=1000 reason=M3-1-A test stop remote=false`、`stop_result closed=true`；WS 线程数由 2 降至 0；连续 4 次连接/断开 + 恢复连接均正常，进程 PID 2608 稳定、无 FATAL |
| A10 | 原厂链路 | **NOT TESTED** | 静态：构建自检全过、A1～A10 Smali Hook/原厂类未改；运行：`WakeupBridge register=true`、`tts init ok=true`、debug 唤醒触发 `wake ack cue played (260ms)`（TtsPlayer 播放链正常）、AudioCapture 工作。**但**完整唤醒会话被既有 OpusCodec 初始化失败（`libr1opus.so` 无法从 app data 映射，SELinux Permission denied / 未装 `cn.workbuddy.r1client`）阻断：`SessionController.pacedFlushLoop` 调 `OpusCodec.encode` 抛 NPE（非本阶段引入，未改该类）。因此不能判为 PASS |

### 7.4 真机通信与清理关键结果

- 首次连接：`OK started id=1 readyState=OPEN`；日志 `client_open id=1 httpStatus=101 subprotocol=r1-tv-audio uri=ws://192.168.1.105:52181/api/v1/r1/audio`；`ping_sent ... M3-1-A PING`；`message_received ... M3-1-A PONG`；`pong_received ... index=1`；手动 `send` 得到 `pong_received index=2`。
- 线程释放：`status` 在 OPEN 时 `ws_threads=count=2 names=[WebSocketConnectReadThread-220,WebSocketWriteThread-221]`；`stop` 后 `stop_result id=1 closed=true readyState=CLOSED ws_threads=count=0 names=[]`；服务端记录 `CLIENT_CLOSE ... code=1000 reason=M3-1-A test stop remote=true`。
- 重复连接/断开：4 次连续 start/send/stop（本次洁净窗口 id=1..4）均 `OPEN`→`PONG`→`CLOSED`，每次 `stop_result ... ws_threads=count=0`，进程未重启（PID 2608），无 FATAL；最终 `openCount=4 closeCount=4 pingSent=5 pongRecv=5`。
- 连接失败处理：配置改 `port=52199`（无监听）后 `start`，约 5.1 s 后返回 `ERR connect failed/timeout id=5`；日志 `client_error id=5 type=java.net.SocketException message=Socket closed`、`connect_result id=5 ok=false readyState=CLOSED`；`status` 显示 `ws_threads=count=0`、进程存活；恢复 `port=52181` 后 `start` 成功（id=6）并再次 PONG，随后正常 stop。
- 无异常残留：测试窗口 logcat 无 `FATAL EXCEPTION`；进程 `com.phicomm.speaker.device` 存活；最终已重启 App 回到 `IDLE`（PID 2896），WebConsole `/api/status` `ver=2.0.5, session.state=IDLE`。

### 7.5 完整关键日志（摘录）

R1 客户端日志（洁净窗口，`evidence/m3-1-a/r1_ws_test_logcat.txt`）：

```text
I/M3_1A_WS( 2608): control action=start
W/System.err( 2608): SLF4J(I): Attempting to load provider "org.slf4j.nop.NOPServiceProvider" specified via "slf4j.provider" system property
I/M3_1A_WS( 2608): slf4j_provider_prop=org.slf4j.nop.NOPServiceProvider factory=org.slf4j.helpers.NOPMDCAdapter logger=org.slf4j.helpers.NOPLogger
I/M3_1A_WS( 2608): config_loaded host=192.168.1.105 port=52181 path=/api/v1/r1/audio subprotocol=r1-tv-audio
I/M3_1A_WS( 2608): connect_begin id=1 uri=ws://192.168.1.105:52181/api/v1/r1/audio subprotocol=r1-tv-audio timeoutMs=5000 ws_threads=count=0 names=[]
I/M3_1A_WS( 2608): client_open id=1 httpStatus=101 subprotocol=r1-tv-audio uri=ws://192.168.1.105:52181/api/v1/r1/audio
I/M3_1A_WS( 2608): ping_sent id=1 index=1 text=M3-1-A PING
I/M3_1A_WS( 2608): connect_result id=1 ok=true readyState=OPEN
I/M3_1A_WS( 2608): message_received id=1 text=M3-1-A PONG
I/M3_1A_WS( 2608): pong_received id=1 ok=true index=1
I/M3_1A_WS( 2608): stop_begin id=1 readyState=OPEN
I/M3_1A_WS( 2608): client_closed id=1 code=1000 reason=M3-1-A test stop remote=false
I/M3_1A_WS( 2608): stop_result id=1 closed=true readyState=CLOSED ws_threads=count=0 names=[]
I/M3_1A_WS( 2608): config_loaded host=192.168.1.105 port=52199 path=/api/v1/r1/audio subprotocol=r1-tv-audio
I/M3_1A_WS( 2608): connect_begin id=5 uri=ws://192.168.1.105:52199/api/v1/r1/audio ...
W/M3_1A_WS( 2608): client_error id=5 type=java.net.SocketException message=Socket closed
I/M3_1A_WS( 2608): connect_result id=5 ok=false readyState=CLOSED lastError=connect failed/timeout ws_threads=count=0 names=[]
...
I/M3_1A_WS( 2608): config_loaded host=192.168.1.105 port=52181 ...
I/M3_1A_WS( 2608): client_open id=6 httpStatus=101 subprotocol=r1-tv-audio ...
I/M3_1A_WS( 2608): pong_received id=6 ok=true index=6
I/M3_1A_WS( 2608): stop_result id=6 closed=true readyState=CLOSED ws_threads=count=0 names=[]
```

PC 测试 Server（`evidence/m3-1-a/server_log_m3_1_a.txt`）：

```text
2026-12-21 20:02:29.236 SERVER_START port=52181 path=/api/v1/r1/audio subprotocol=r1-tv-audio
2026-12-21 20:13:17.019 HANDSHAKE path=/api/v1/r1/audio protocolOffer=r1-tv-audio
2026-12-21 20:13:17.019 CLIENT_OPEN remote=/192.168.1.106:47413 resource=/api/v1/r1/audio subprotocol=r1-tv-audio
2026-12-21 20:13:17.019 MESSAGE_RECEIVED remote=/192.168.1.106:47413 text=M3-1-A PING
2026-12-21 20:13:17.020 MESSAGE_SENT remote=/192.168.1.106:47413 text=M3-1-A PONG
2026-12-21 20:13:18.811 CLIENT_CLOSE remote=/192.168.1.106:47413 code=1000 reason=M3-1-A test stop remote=true
```

构建与验签关键日志（`evidence/m3-1-a/build_rel_V205_console.txt`）：

```text
== [1/6] javac ==      javac rc=0 (log: javac_v166.log, 0 error) / classes: 146 / 关键 class 齐备: OK
== [2/6] R8 ...        R8 rc=0 / stand-alone dex method_ids = 4376
== [5/6] smali ...     merged method_ids = 45755 / 65536 / PARASITE + SHERPA + MusicResume PRESENT: OK
== [6/6] janus ...     dex=7062080B so=312804B prefix=7374884B
  MANIFEST 条目摘要: ok=131 bad=0; CERT.SF ... OK; CERT.RSA(PKCS#7) 验签: OK; 判定: PASS
```

原厂唤醒调试测试（`evidence/m3-1-a/r1_debug_wakeup_logcat.txt`）：

```text
I/R1CLIENT( 2608): wakeup src=debug:adb state=IDLE
I/R1CLIENT( 2608): wake ack cue played (260ms), mic echo dropped 0ms
I/R1CLIENT( 2608): playback started, buffered=260ms, waited=1ms
I/R1CLIENT( 2608): AudioCapture started: 16000Hz/out-mono ... 60ms mono ...
I/R1CLIENT( 2608): handshake done -> LISTENING
E/CrashReport( 2608): java.lang.NullPointerException: Attempt to invoke virtual method 'byte[] cn.workbuddy.r1client.OpusCodec.encode(byte[], int)' on a null object reference
E/AndroidRuntime( 2608): FATAL EXCEPTION: pending-flush
  at cn.workbuddy.r1client.SessionController.pacedFlushLoop(SourceFile)
```

启动自检（`evidence/m3-1-a/r1_startup_selfcheck.txt`）：`bus wakeup register=true`、`tts init ok=true`、`xz pipeline ready (USC-KWS-ONLY...)`、`web console on http://127.0.0.1:8088/`；启动时 `opus init FAILED`（`dlopen failed: couldn't map "/data/data/com.phicomm.speaker.device/files/libr1opus.so" segment 1: Permission denied`；`cn.workbuddy.r1client` 未安装）。

---

## 8. 临时验证组件说明

- 位置：`04-build-scripts/device/v2src/cn/workbuddy/r1client/m3validation/M3ValidationWsClient.java`；仅被 `WebConsole` 的临时 `op=m3ws` 分支调用；不接入 `AppContainer`/`SessionController`/`XzBootstrap`/`TvLinkWs` 初始化链，不影响待机行为。
- 行为：读 `files/m3_1_a_test.conf` 的 `host/port`；构造 `WebSocketClient`（`Draft_6455([], [Protocol("r1-tv-audio")])`，`setConnectionLostTimeout(0)`、`setTcpNoDelay(true)`、连接超时 5 s）；连接 URI `ws://host:port/api/v1/r1/audio`；`onOpen` 发送 `M3-1-A PING`；`onMessage` 记录并识别 `M3-1-A PONG`；`onClose/onError` 记录；`stop` 主动 `close(1000, "M3-1-A test stop")` 并等待释放（必要时 `closeConnection` 兜底）。
- 隔离/清理清单：M3-1-B 开工前删除 `m3validation` 包、删除 `WebConsole` 的 `op=m3ws` 分支、删除设备上的 `files/m3_1_a_test.conf`（本次验证后保留以方便复测，不影响待机逻辑）。组件不实现 `hello/hello.ack`、`wakeup/session.ready`、UDP 发现、自动重连、PCM、音频播放。

---

## 9. 对原厂 Hook、播放链路及构建流程的影响分析

1. **Smali Hook / 原厂类**：未改动 `uni_smali` 任何文件；构建脚本 PCHECK2 自检全过（含 DefaultMusicHandler/PhicommExternalMusicHandler 钩子计数、TtsPlayer 首帧钩子等）；15 处硬调用点保持；`libr1opus.so`、`Unisound.apk` 未修改。
2. **播放链路**：`TtsPlayer` 未修改；真机 debug 唤醒日志确认 `wake ack cue played (260ms)` 且 `playback started, buffered=260ms`，AudioTrack 播放链可用。注意既有 OpusCodec 初始化失败只影响 Opus 编码/解码相关路径（见 §10），与本次 Java-WebSocket/SLF4J 改动无调用关系。
3. **构建流程**：只改变 classpath（由 `javacp/*` 自动纳入）与 R8 输入列表（追加 3 个 jar）；dex 生成/Smali 合并/Janus 签名校验流程完全沿用；最终 APK 相对基线仅 dex 区增量（+68,788 B），原厂 134 个 ZIP 条目与签名内容逐字节一致，Janus v1 PASS。
4. **运行时隔离**：验证组件为临时独立包；不改变 `SessionController`/`TtsPlayer`/`AudioCapture`/`WakeupBridge` 逻辑；待机状态下无任何额外连接或线程（最终重启后 `session.state=IDLE`、HTTP 仅 127.0.0.1:8088）。

---

## 10. 已知问题与风险

1. **★ 既有 OpusCodec 初始化失败（影响 A10 完整唤醒会话，非本阶段引入）**：
   - 启动日志：`so load FAIL /data/data/.../files/libr1opus.so ... Permission denied`、`r1client not installed`、`opus init FAILED`（每次启动均出现，早于任何 M3 测试动作）。
   - 原因：`cn.workbuddy.r1client` 伴随包未安装（无法借其 nativeLibraryDir），且 app data 目录加载 `.so` 被 SELinux 拒绝（`couldn't map ... segment 1: Permission denied`）。
   - 后果：`SessionController.pacedFlushLoop` 调用 `OpusCodec.encode` 抛 NPE（`FATAL EXCEPTION: pending-flush`）；进程未退出但线程异常。
   - 归属：`OpusCodec`、`SessionController`、`libr1opus.so` 未在 M3-1-A 修改；属于 M3-0 基线/设备部署环境遗留。建议 M3-1-B 前确认处理方式（安装配套包或修复 so 加载路径；正式 M3 链路按协议用 PCM，不依赖 Opus，但既有 XiaoZhi 会话代码路径仍可能触发）。
2. **SLF4J Provider 依赖系统属性**：Janus 不能携带 `META-INF/services` 资源；必须在首次使用 SLF4J 前设置 `slf4j.provider=org.slf4j.nop.NOPServiceProvider`。正式 `TvLinkWs` 需在自身静态初始化或 `XzBootstrap` 早期统一设置；否则虽可回退 SLF4J 内置 NOP，但会输出 provider 警告，且失去显式绑定。`NOPServiceProvider` 的 keep 规则需随正式实现保留。
3. **SLF4J 2.x fluent API 与 API 22**：当前 R8 已裁剪未使用的 `LoggingEventBuilder` 等类（最终 dex 无 `java/util/function` 引用）；若正式代码引入 fluent API / `atDebug()` 等，API 22 上会缺 `java.util.function`。正式实现请继续使用经典 `Logger` 方法并回归检查 dex 引用。
4. **R1 adbd 安装限制**：`adb install` 在该 R1 上会因 `adbd` 拒绝 `pm` 子进程而挂起；需 `adb push` + `adb shell "sh -c 'pm install -r ...'"`。CI/自动化脚本需按此适配（或改用带 `sh -c` 的 `pm` 调用）。
5. **连接失败路径 onClose 回调两次**：`connectBlocking` 超时后本组件 `closeConnection` 触发第二次 `onClose`（`code=-1` 与 `code=1000`，`closeCount` 计 2）；无崩溃/无线程泄漏，但正式连接管理器应避免重复计数或重复回调导致的错误状态。
6. **临时组件残留**：`m3validation` 包与 `WebConsole` `op=m3ws` 分支必须在 M3-1-B 前删除；`build_v205.sh` 已同步修改但未单独执行构建验证。
7. **测试 Server 替代**：真实 T1（`192.168.1.101`）不可达，A8 使用 PC 侧 Java-WebSocket 1.6.0 Server 验证；真实 TV 应用端 `WebSocketServer` + R1 Client 联调留待 M3-1-B。
8. **R8 资源警告**：多 jar `META-INF/MANIFEST.MF` / `module-info.class` 重名警告仅为资源合并提示，本流程只消费 `classes.dex`，不影响产物；不修改原厂 APK 资源。
9. **R1 当前状态**：已安装本次验证构建 `XiaoZhi_Unisound_V2.0.5.apk`（32,311,271 B），重启后处于 IDLE；`/data/local/tmp` 安装包已清理；设备 `files/m3_1_a_test.conf` 暂时保留用于复测。原安装包为 31,254,519 B（2025-03-20，不含注入代码），如需回退可通过系统/原包处理（本报告记录其大小与 SHA-256 `21fedb72...` 供追溯）。

---

## 11. 验证层级声明

- **构建验证**：已在 Windows 主机实际执行 `JAVA_HOME=F:/Java bash 04-build-scripts/device/build_rel_V205.sh`，全流程成功。
- **PC 侧测试 Server**：Java-WebSocket 1.6.0 在本机 JDK 17 运行成功。
- **R1 真机验证**：在 `192.168.1.106` 实际设备（Android 5.1.1 / API 22）安装并运行，完成 §7.3/§7.4 的客户端连接、收发、断开与失败恢复验证。
- **未验证**：真实 T1/TV 应用 WebSocketServer 联调；`build_v205.sh` 独立执行；原厂声学唤醒（未实际喊唤醒词，仅 `op=wakeup` 调试通道）。

---

## 12. 是否建议进入 M3-1-B

**结论：就 Java-WebSocket 1.6.0 + SLF4J 2.0.13 技术选型与 R1 构建/运行链路而言，建议进入 M3-1-B；但需先确认以下前置事项。**

理由：

- Java-WebSocket 1.6.0 已进入 `04-build-scripts/` 正式 javac→R8→dex→Smali 合并→Janus 全链路；R8/dex 无类缺失、无重复类/冲突；Janus v1 验签 PASS，原厂资源/Manifest/签名完全未变。
- 实际 R1 真机（Android 5.1.1 / API 22）上 `WebSocketClient` 初始化、路径/子协议握手（HTTP 101 + `r1-tv-audio`）、`M3-1-A PING`/`PONG`、主动关闭（code=1000）、重复连接/断开、连接失败超时与恢复均正常，无进程崩溃/无线程泄漏；APK 正常安装启动。
- 未发现 Java-WebSocket/SLF4J 的构建或兼容性阻断问题。

进入 M3-1-B 的前置确认项：

1. **既有 OpusCodec 问题处置**：确认 M3-1-B 实施前是否先修复/规避 `libr1opus.so` 加载（companion 包或 so 加载路径），或明确新 TvLinkWs 唤醒路径不触发既有 XiaoZhi 的 Opus encode 路径；避免 A10 的既有缺陷影响 M3-1-B 验收。
2. **清理**：M3-1-B 开工前删除临时 `cn.workbuddy.r1client.m3validation` 包、`WebConsole` 的 `op=m3ws`、设备上的 `m3_1_a_test.conf`；正式 `TvLinkWs` 沿用本阶段确定的依赖集成、最小 keep 规则、`slf4j.provider` 初始化约定与经典日志 API 用法。
