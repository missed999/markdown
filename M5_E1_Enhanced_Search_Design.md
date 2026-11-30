# M5-E1：Enhanced Search 架构与配置设计

> 阶段：M5-E1（Enhanced Search 设计）
> 日期：2026-11-30
> 状态：设计完成，待评审；**未实现代码**
> 文档性质：架构、配置契约与验证计划设计；**本阶段不实施代码**
> 目标设备：斐讯 T1，Android 7.1.2 / API 25
> 最低兼容：Android 7.0 / API 24（`:tv` 与 `:mobile` 均为 `minSdk = 24`）
> 依据：`AGENTS.md`、[M5_Architecture.md](M5_Architecture.md)、[M5_Development_Plan.md](M5_Development_Plan.md)、
> [M5-E_Plan.md](M5-E_Plan.md)、[M5_Schema_v1.md](M5_Schema_v1.md)、M5-A～M5-D 实施与验收报告、当前真实源码
> 状态口径：本文的“已确定设计”不等于“已实现”；“源码事实”只描述本次实际核对到的代码；
> “待真机确认”不得在后续报告中写成已验证。

---

## 0. 阅读约定与结论摘要

### 0.1 证据标签

| 标签 | 含义 |
|---|---|
| **【源码事实】** | 本次在仓库源码、测试或证据文件中直接核对到的行为，可定位到文件 |
| **【已确定设计】** | 项目负责人已确定、本文据此冻结的契约或决策；E2 起按此实现 |
| **【待真机确认】** | 当前仓库没有 T1 实测证据，必须后续在真机上采集；不得写成已实现/已验证 |
| **【后续阶段】** | 明确不属于 E1 的交付物，或需另行评审的能力 |
| **【设计判断】** | 为填补已确定设计之外的配置缺口而提出的最小方案，需评审通过后实施 |

### 0.2 结论摘要

1. **【已确定设计】** Enhanced Search 是 M5-E 新增的**独立搜索业务模块**，只负责把搜索词按应用专用配置送入目标应用，不判断搜索结果是否出现、是否找到影片、是否进入播放页。
2. **【已确定设计】** 第一版只支持四种确定搜索方式：`GENERAL`、`EXPLICIT_INTENT`、`DEEP_LINK`、`VIRTUAL_KEYBOARD`。每个应用只配置一种方式，不设候选策略列表，不自动尝试其他方式，不盲目失败重试。
3. **【已确定设计】** Root 不是搜索方式，而是 `EXPLICIT_INTENT` / `DEEP_LINK` 的一种执行通道；搜索方式与执行通道分离。
4. **【源码事实】** 当前 `:tv` 已依赖 `com.belerweb:pinyin4j:2.5.1`，封装类为 `parser/pinyin/PinyinMatcher.kt`；可获取无声调全拼，但没有公开的“拼音首字母”方法，且对非汉字字符会统一小写。
5. **【源码事实】** 当前 Schema v1 的 `helpers.search` 尚未注册子 Schema；真实 Loader 对非空 `helpers.search` 返回 `HELPER_SCHEMA_UNAVAILABLE`，`MacroBuilder` 对专用 Search 辅助器明确失败，不回退通用入口。
6. **【源码事实】** 当前 SearchMedia 通用路径为：一次页面观察 → `PageMatcher` 唯一命中 → 页面无 Search Helper 时按可见“搜索”控件构建 `Tap + SetText`。它默认不追加 `ENTER`，不消费 `queryFormat/submitKey`，且 `SearchMedia.targetPackage != null` 时明确失败。
7. **【已确定设计】** Enhanced Search 复用现有 `Tap`、`SetText`、`PressKey` 单动作执行能力，不重构 `MacroExecutor` / `MacroActionExecutor`，不把拼音、Intent、键盘坐标映射塞入 `AndroidMacroActionExecutor`。
8. **【设计判断】** 同一应用包最多允许一个页面配置声明 `helpers.search`，作为该应用唯一搜索方式。页面方式要求当前页面唯一命中该声明页；Intent / Deep Link 方式不做页面匹配。多个声明直接报配置冲突，禁止任选一个。
9. **【已确定设计】** Root 执行只允许固定的 `runcon u:r:shell:s0 am start ...` 操作边界：固定程序、固定操作类型、类型化参数列表、统一转义、超时/退出码/错误输出检查；JSON 不得提供任意 Shell 字符串。
10. **【已确定设计】** 虚拟键盘第一版使用归一化坐标（0～1）、独立键盘档案 JSON、逐字符点击；缺键立即停止并返回明确失败，不跳过、不猜坐标、不换布局。T9 多击/预测输入不属于第一版。
11. **【源码事实】** 当前仓库不存在 `tv/src/main/assets/辅助器/` 或 `tv/src/main/assets/键盘/`；没有任何正式应用搜索配置或键盘坐标资产。所有真实应用能力仍属**待真机调查**。
12. **【源码事实】** 当前没有 E0“应用搜索能力调查”正式报告归档。本文不把任何真实应用搜索 Activity、Extra、Deep Link 或键盘坐标写成已验证事实。

---

## 1. 目标、范围与非目标

### 1.1 目标

在现有 M5-A～M5-D 架构之上增加应用专用搜索能力：

1. 统一入口读取目标应用的 Search 辅助配置。
2. 支持四种确定搜索方式：通用搜索、显式 Intent、深链接、虚拟键盘。
3. 支持搜索关键词的三种转换：原文、拼音首字母、拼音全拼。
4. 支持普通应用权限（APP）与 Root 权限（ROOT）两种 Intent 执行通道。
5. 配置驱动，不在 Kotlin 中为单个应用硬编码搜索 Activity、Extra、键盘坐标。
6. 失败原因明确；不自动回退其他搜索方式、不自动重试、不判断搜索成功。
7. 为 E2～E7 定义可执行的阶段边界、测试计划和 T1 真机验证口径。

### 1.2 非目标与明确排除事项

以下内容**不属于 M5-E1**，也不得借 E1 文档提前实现：

- 修改 M4 `IntentParser`、`VoiceIntent`、`SearchMedia` 意图结构或解析行为。
- 修改 M5-A 页面观察模型、`AccessibilityPageObserver`、`PageSnapshot`/`PageNode`。
- 修改 M5-B 已冻结的 Schema v1 核心字段、Loader、PageMatcher 语义。
- 重构 M5-C `HelperResolver`、`MacroBuilder` 或现有 `Macro` 机制。
- 重构 M5-D `DefaultMacroExecutor`、`MacroActionExecutor`、`AndroidMacroActionExecutor`。
- 修改已验收的 Root 按键、音量、返回、主页路径。
- 修改 SELinux 模式、加宽 SELinux 策略、使用 `setenforce`、引入 `sendevent`/`uinput`。
- JSON 配置任意 Shell、任意类名、反射、插件、脚本或动态代码。
- 搜索结果识别、结果页判定、选片、选集、播放、播放状态验证。
- OCR、截图识别、视觉识别、uiautomator dump 作为运行时页面观察。
- 自动多策略回退、候选策略列表、失败后自动尝试另一方式。
- 手机伴侣键盘坐标采集工具、专用采集 Skill、坐标拾取器。
- 为某一真实应用写死 Kotlin 搜索执行器。
- 在 E1 阶段新增正式 `辅助器/` 或键盘资产（E1 只给格式与占位示例）。

### 1.3 术语

| 术语 | 含义 |
|---|---|
| Search 辅助对象 | 页面配置 JSON 中 `helpers.search` 对象，描述该应用唯一搜索方式及参数 |
| 搜索方式（method） | `GENERAL` / `EXPLICIT_INTENT` / `DEEP_LINK` / `VIRTUAL_KEYBOARD` 四选一 |
| 执行通道（execution） | `APP` / `ROOT`；仅对 Intent / Deep Link 有效，不是搜索方式 |
| 关键词转换（queryFormat） | `ORIGINAL` / `PINYIN_INITIALS` / `PINYIN_FULL` |
| 键盘档案 | 独立 JSON，描述某应用虚拟键盘的归一化按键坐标与特殊按钮 |
| 搜索执行完成 | 已按固定顺序发出输入/提交动作，底层无明确错误；**不等于搜到结果** |
| 页面方法 | `GENERAL` 与 `VIRTUAL_KEYBOARD`，需要当前页面唯一命中声明 Search Helper 的页面 |
| 非页面方法 | `EXPLICIT_INTENT` 与 `DEEP_LINK`，不要求当前页面识别，直接启动搜索入口 |

---

## 2. 当前源码事实（本次调查基线）

本节只记录**已核对事实**。后续代码变动不自动改变本文结论。

### 2.1 输入 → 解析 → 调度 → 宏执行链路

| 事实 | 源码位置 |
|---|---|
| `TvAction.SearchMedia` 已携带 `query` 与可选 `targetPackage` | `automation/model/TvAction.kt` |
| 调度层已校验 `query` 非空白、长度 ≤ `CommandPolicy.maxQueryLength`（默认 64）、无 ISO 控制字符；`targetPackage` 非空时校验格式、长度与允许列表 | `dispatcher/CommandDecisionEngine.kt` |
| 默认执行超时为 15 秒 | `dispatcher/model/DispatcherConfig.kt` |
| `MacroTvCommandExecutor` 对非 SearchMedia 直接构建；对 SearchMedia 当前只观察一次页面、加载一次包级配置、解析 Search 辅助器、构建宏 | `automation/executor/MacroTvCommandExecutor.kt` |
| `SearchMedia.targetPackage != null` 时，当前 C3 明确失败 `UNSUPPORTED_TARGET_PACKAGE`，不观察页面、不启动应用 | `automation/macro/MacroBuilder.kt` |
| 当前生产装配使用真实 `AndroidMacroActionExecutor`；Mock 仅位于 `src/test` | `app/AppContainer.kt` |

### 2.2 当前 SearchMedia 通用路径

**【源码事实】** `MacroBuilder.buildSearchMedia()` 当前行为：

1. 拒绝空白搜索文本、ISO 控制字符。
2. 拒绝非空 `targetPackage`（`UNSUPPORTED_TARGET_PACKAGE`）。
3. 依赖调用方传入 `MacroBuildContext.searchHelper`，缺失即失败 `SEARCH_CONTEXT_MISSING`。
4. `HelperResolveResult.NotFound` → 通用搜索入口；`Matched(definition == null)` → 通用搜索入口。
5. `Matched(definition != null)` → 始终失败 `SEARCH_HELPER_UNSUPPORTED`，因为 Schema v1 尚未注册 Search 子 Schema；**不回退通用入口**。
6. 配置无效 / 未注册 Helper 结构 → 失败，**不回退通用入口**。
7. 通用搜索入口从当前快照可见、启用、自身或祖先可点击、bounds 可计算中心的节点中，查找 `text`/`contentDescription` trim 后包含字面量“搜索”的控件；必须恰好 1 个，否则 `SEARCH_ENTRY_NOT_FOUND` / `SEARCH_ENTRY_AMBIGUOUS`。
8. 成功后固定生成 `Tap(入口中心) → SetText(完整 query)` 两步；不追加 `ENTER`，不消费 `queryFormat`/`submitKey`，不 trim/改写 query。

### 2.3 Schema / Validator / Loader

| 事实 | 源码位置 |
|---|---|
| 根字段只允许 `schemaVersion/page/helpers/macros` | `automation/helper/PageConfigValidator.kt` |
| `helpers` 只允许 `targets/search/player/numbering` | 同上 |
| `REGISTERED_HELPER_SCHEMAS` 当前为空；任何非空 `helpers.search` 都报 `HELPER_SCHEMA_UNAVAILABLE` | `automation/helper/PageConfigWhitelists.kt` |
| `PageConfigDocument.helpers` 仍是不可变 JSON AST，尚未建 Search 业务模型 | `automation/helper/PageConfigModel.kt` |
| 用户与默认配置按 `(packageName,page.id)` 整文件覆盖；每包原子发布；旧副本保留 | `automation/helper/PageConfigLoader.kt` |
| 当前 `tv/src/main/assets/辅助器/` 不存在，无正式页面配置资产 | 本次目录核对 |
| 既有测试确认 `helpers.search={}` 会被拒绝 | `PageConfigValidatorTest.kt`、`PageConfigLoaderTest.kt` |

### 2.4 页面观察与 Accessibility 动作

| 事实 | 源码位置 |
|---|---|
| `PageSnapshot.activity` 类型可空；M5-A 当前真实快照中恒为 `null`（历史结论） | `automation/pages/PageModel.kt`、`PROJECT_STATUS.md` |
| `PageSnapshot` 含 `packageName/nodes/stable/recognitionError/observedAtMs/source/confidence` | 同上 |
| `PageNode` 含 `resourceId/text/contentDescription/className/clickable/focusable/focused/editable/scrollable/enabled/visibleToUser/bounds/children` | 同上 |
| `AccessibilityPageObserver.observe()` 通过 `AccessibilityBridge` 在 IO 线程获取纯数据快照；失败以 `recognitionError` 表达，不抛异常 | `automation/pages/AccessibilityPageObserver.kt` |
| `AccessibilityActionBridge` 只负责动作转发，服务未启用/未连接明确失败 | `automation/accessibility/AccessibilityActionBridge.kt` |
| `Tap` 使用 `dispatchGesture` + `GestureDescription`（API 24），等待完成回调，超时按 `RESULT_UNCONFIRMED`，不重试 | `AccessibilityServiceActionPerformer.kt` |
| `Tap` 会按 `service.resources.displayMetrics` 检查坐标在屏幕内、非负 | 同上 |
| `SetText` 只操作 `rootInActiveWindow.findFocus(FOCUS_INPUT)` 的当前焦点输入框，校验可编辑/启用/动作声明 | 同上 |
| `SetText` 使用 `ACTION_SET_TEXT`，成功只表示动作被接受，不验证文本生效 | 同上 |
| 无障碍服务声明 `canPerformGestures=true` | `res/xml/accessibility_service_config.xml` |

### 2.5 M5-C / M5-D 执行模型

| 事实 | 源码位置 |
|---|---|
| `HelperResolver` 根据 `HelperReference.Search` 从命中页 `helpers` AST 取 `search` 对象；非对象报 `Error`；缺失为 `Matched(definition=null)` | `automation/helper/HelperResolver.kt` |
| `HelperResolveResult.UnsupportedConfig` 仅由 `HELPER_SCHEMA_UNAVAILABLE` 原因码触发 | 同上 |
| `MacroAction` 第一版只有 `Tap/SetText/PressKey/Back/Home/SetVolume/AdjustVolume/LaunchApp`，**没有 Delay** | `automation/macro/MacroAction.kt` |
| `Macro` 最多 20 步；构建后不可变；失败不返回部分宏 | `Macro.kt`、`MacroValidator.kt`、`MacroLimits.kt` |
| `DefaultMacroExecutor` 严格按顺序执行，动作间读取全局 `delayBetweenActionsMs` 快照，失败即停，取消透传，不重试/不重新观察/不重建宏 | `automation/executor/DefaultMacroExecutor.kt` |
| `MacroExecutor` 成功消息固定 `goal not verified`，details 含 `macroOutcome=actions_completed`、`goalVerified=false` | 同上 |
| 全局动作间隔默认 300ms，范围 0～2000ms，TV 端保存，每次执行开始读取一次 | `MacroExecutionConfig.kt`、`SharedPreferencesMacroExecutionConfigStore.kt` |

### 2.6 Root 执行现状

| 事实 | 源码位置 |
|---|---|
| 通用 Root 端口为 `RootShellGateway.execute(argv: List<String>, timeoutMs)`；结果含被保护命令 `exitCode/stdout/stderr/timedOut` | `automation/root/RootShellGateway.kt` |
| `SuRootShellGateway` 生产实现不是直接把 `argv` 交给 `ProcessBuilder`：它把 argv 逐项 `shellQuote` 拼成单条命令字符串，再执行 `ProcessBuilder("su", "-c", command)` | `automation/root/SuRootShellGateway.kt` |
| 追加 shell 内部退出码标记 `__MSD_ROOT_EXIT=$?`，避免 SuperSU 子命令失败仍返回 0；无标记时返回 `-1`，不当作成功 | 同上 |
| `shellQuote`：安全字符直接保留，其余用单引号包裹并转义内部单引号（`'` → `'\''`） | 同上 |
| 进程输出上限 4 KiB；超时后 `destroy()`；不使用 API 26+ `waitFor(timeout)` | 同上 |
| Root 按键注入固定 argv：`runcon u:r:shell:s0 input keyevent <数字键码>`；T1 已验证 DPAD_UP/DOWN/LEFT/RIGHT/CENTER | `SuMacroRootKeyInjector.kt`、`M5-D4_RootKey_Injection_Fix_Report.md` |
| Root 按键注入会探测 uid=0 与 `u:r:shell:s0` 域；失败识别 AVC/NPE/Killed | 同上 |
| 当前生产 `RootShellGateway` 只装配给按键注入器，搜索尚未使用 | `AppContainer.kt`、`AndroidMacroActionExecutor.kt` |

### 2.7 M4 拼音库现状（调查结论）

| 项目 | 结论 |
|---|---|
| 库名称/坐标 | `pinyin4j`，Maven 坐标 `com.belerweb:pinyin4j` |
| 版本 | `2.5.1` |
| 声明位置 | `gradle/libs.versions.toml`：`pinyin4j = "2.5.1"`；`pinyin4j = { group = "com.belerweb", name = "pinyin4j", version.ref = "pinyin4j" }` |
| 模块依赖 | 仅 `:tv` 声明 `implementation(libs.pinyin4j)`（`tv/build.gradle.kts`）；`:mobile` 未声明 |
| 封装类 | `com.msd.voicecontroltvbymsd.parser.pinyin.PinyinMatcher` |
| 调用方 | `DefaultIntentParser` 默认构造 `PinyinMatcher()`；`AppRegistry.resolve/resolvePinyin` 使用 `bestMatch` 做已知 App 名模糊匹配 |
| 全拼能力 | **有**。`pinyinString(text)` 把汉字转换为无声调、小写、音节直接拼接的全拼；`syllables(text)` 返回音节列表 |
| 首字母能力 | **无专用公开方法**。只能由 `syllables()` 的每项首字符自行派生；非汉字项也会被当作“音节”返回，不能直接区分汉字/非汉字 |
| 多音字 | 取 `toHanyuPinyinStringArray()` 返回数组的第一项；不做语义消歧；`PinyinConfig.maxReadingsPerChar` 注释说明当前实现取首个读音 |
| 声调 | `HanyuPinyinToneType.WITHOUT_TONE`，无声调 |
| ü 处理 | `HanyuPinyinVCharType.WITH_V`，输出 `v`（如“女” → `nv`） |
| 英文 | **会被小写**：`syllables("A-b")` 返回 `["a","-","b"]`，`pinyinString` 返回 `"a-b"`；现有测试 `PinyinMatcherTest.nonHanziKeptAsIs` 固定该行为 |
| 数字 | 保留原字符，按单字符音节返回；不做中文数字转换 |
| 标点/特殊字符 | 保留原字符，按单字符音节返回；不删除、不转义；控制字符未在 M4 层统一拒绝 |
| 混合字符串 | 逐字符处理；汉字转拼音，非汉字小写/原样保留；可行但英文大小写丢失 |
| 汉字范围 | 当前仅 `0x4E00..0x9FFF` 被当汉字；扩展 A/B、兼容区、`〇` 等不转换，按普通字符处理 |
| 是否可直接复用做搜索关键词转换 | **库可复用；封装不能原样满足“英文字母保留大小写 + 首字母输出”**。最小方案是在 Enhanced Search 内新增薄转换器，按字符判断，只把汉字交给 `PinyinMatcher.syllables()`，非汉字原样保留；不新增第二个拼音库，不修改 M4 |
| 复用约束 | 禁止修改 `PinyinMatcher` 现有语义、`DefaultIntentParser` 匹配顺序、`AppRegistry` 数据与阈值；M4 回归测试必须保持通过 |

**【设计判断】** 搜索关键词转换不直接调用 `PinyinMatcher.pinyinString(query)`，因为该方法会把英文/混合文本中的非汉字统一小写，破坏“英文字母保留”的要求。推荐实现：

```text
SearchKeywordConverter
  ├─ ORIGINAL：原样返回
  ├─ PINYIN_FULL：逐字符；汉字取 PinyinMatcher.syllables(单字).first()，非汉字原样追加
  └─ PINYIN_INITIALS：逐字符；汉字取上述音节首字符并大写，非汉字原样追加
```

这是对 M4 **依赖与封装的复用**，不是 M4 重构；只有 E3 评审通过后才实施。

### 2.8 M5-A / 应用调查缺口

- **【源码事实】** `PageSnapshot.activity` 恒为 null 的历史缺口仍在 `PROJECT_STATUS.md` 登记；任何依赖 Activity 的 Search 页面配置都不可假设可用。
- **【源码事实】** 仓库没有 E0 应用搜索能力调查报告，也没有正式 Search 配置或键盘档案。
- **【待真机确认】** 银河奇异果（`com.gitvdemo.video`）和央视频（`com.newtv.cboxtv`）是否暴露可调用搜索 Activity、是否支持显式 Intent Extra、是否支持 Deep Link、搜索框是否可由坐标聚焦、键盘类型与键位坐标、是否支持拼音/首字母、提交按钮行为。
- **【待真机确认】** 任务描述中的 `com.newtv.cboxtv.plugin.search.SearchActivity` 仅是格式线索；本次未在 APK、Manifest 或 T1 上验证其存在性、导出状态、Extra 契约。正式资产前必须验证，禁止直接写入配置并声称可用。
- **【源码事实】** M4 `AppRegistry.DEFAULT_ENTRIES` 未包含 `com.gitvdemo.video`（银河奇异果），包含的是 `com.qiyi.video`（爱奇艺）；因此“在银河奇异果搜索”这类显式 target `SearchMedia` 是否能在 M4 阶段解析出正确包名，属于待确认缺口。E1 不修改 M4。

---

## 3. 总体架构

### 3.1 定位

Enhanced Search 位于**调度层与单动作执行能力之间**，是 `SearchMedia` 意图的搜索业务实现。它不解析自然语言、不管理队列/确认/取消、不实现底层 Tap/SetText/按键/启动应用，只负责：

1. 解析应用 Search 辅助配置；
2. 转换搜索关键词；
3. 按配置选择四种搜索执行器之一；
4. 通过已有能力执行固定步骤；
5. 返回结构化搜索执行结果与失败原因。

### 3.2 分层图

```text
M4 DefaultIntentParser
  └─ VoiceIntent.SearchMedia(query, targetAppPackage?)
        │
        ▼
CommandDispatcher（队列/去重/确认/取消/整体 15s 超时，保持不变）
        │  TvCommand(action = TvAction.SearchMedia)
        ▼
MacroTvCommandExecutor（M5 执行端口；新增 Search 分支编排）
        │
        ├─ 目标包解析（显式 targetPackage 或当前页面包名）
        ├─ PageConfigLoader.reloadPackage(targetPackage)（一次）
        ├─ SearchConfigResolver（包级唯一 Search Helper；页面方式再做一次 PageMatcher）
        │
        ├─ 无 Search Helper ──────────────► 既有 MacroBuilder 通用搜索路径
        │                                    （Tap 可见“搜索”入口 + SetText）
        └─ 有 Search Helper
              │
              ▼
        EnhancedSearchCoordinator（统一入口）
          ├─ SearchKeywordConverter（ORIGINAL / PINYIN_INITIALS / PINYIN_FULL）
          └─ 按 method 分发
              ├─ GeneralSearchExecutor
              │     └─ SearchActionRunner → MacroActionExecutor
              │           Tap(entry) → SetText(converted) → [PressKey(ENTER)]
              ├─ ExplicitIntentSearchExecutor
              │     └─ SearchLaunchChannel
              │           ├─ AppSearchIntentLauncher（Context.startActivity）
              │           └─ RootSearchIntentLauncher（RootShellGateway → runcon ... am start）
              ├─ DeepLinkSearchExecutor
              │     └─ SearchLaunchChannel（同上，ACTION_VIEW + Uri）
              └─ VirtualKeyboardSearchExecutor
                    └─ SearchActionRunner → MacroActionExecutor
                        Tap(entry) → [Tap(switch)] → [wait] → Tap(key)... → [Tap(submit)]
```

### 3.3 模块职责

| 模块 | 职责 | 不负责 |
|---|---|---|
| `MacroTvCommandExecutor` | 识别 `SearchMedia`；解析目标包；只观察一次页面（如需）；加载一次包配置；把搜索请求交给 Enhanced Search；无专用配置时保持既有通用路径 | 拼音转换、Intent 构造、键盘坐标、Root 命令拼装 |
| `SearchConfigResolver`（新，E2） | 从已加载 `PackagePageConfig` 中定位唯一 `helpers.search`；页面方式调用一次 `PageMatcher` 并校验命中页就是声明页；返回 Missing/Found/Conflict/Invalid/PageMismatch | 执行动作、重新观察、扫描文件系统 |
| `EnhancedSearchCoordinator`（新，E2） | 统一入口：校验请求、转换关键词、按 `method` 分发执行器、映射结果/错误、记录日志 | 构建通用宏、重试、回退、结果识别 |
| `SearchKeywordConverter`（新，E3） | `ORIGINAL/PINYIN_INITIALS/PINYIN_FULL` 纯逻辑转换；复用 M4 `PinyinMatcher` 的汉字音节能力 | 搜索、点击、选择输入法 |
| `GeneralSearchExecutor`（新） | `Tap(entry)` → `SetText(converted)` → 可选 `PressKey(ENTER)` | 判断搜索是否成功 |
| `ExplicitIntentSearchExecutor`（新） | 构造类型化显式 Intent；APP/ROOT 通道启动 | 改写用户意图、自动切换通道 |
| `DeepLinkSearchExecutor`（新） | 关键词 URI 编码、模板替换、ACTION_VIEW 启动 | 结果页识别 |
| `VirtualKeyboardSearchExecutor`（新） | 键盘档案解析、预检、逐字符 Tap、可选提交 | 识别输入是否生效、T9 候选 |
| `SearchActionRunner`（新） | 以现有 `MacroActionExecutor` 顺序执行搜索步骤；全局间隔；失败即停；取消透传 | 观察页面、重试、回退、改宏 |
| `SearchLaunchChannel`（新） | 最小平台抽象：APP `startActivity` / ROOT 固定 `am start` argv | 任意 Shell、通用命令执行 |
| `KeyboardProfileStore/Validator`（新，E4） | 独立键盘档案 JSON 的读取、严格校验、用户覆盖 | 页面匹配、坐标自动采集 |
| `PageConfigValidator/Loader`（M5-B） | **扩展**：注册 `helpers.search` 子 Schema；增加包级唯一 Search Helper 校验 | 搜索执行、键盘档案加载 |
| `MacroActionExecutor`（M5-D） | **复用**：执行 Tap/SetText/PressKey | 感知搜索语义、拼音、Intent |
| `AccessibilityActionBridge`（M5-D） | **复用**：Tap/SetText 真实动作 | 搜索策略 |
| `RootShellGateway`（M5-D4） | **复用**：固定 argv 的 Root 执行、超时/退出码/输出 | 搜索配置解释、任意命令入口 |

### 3.4 关键边界

- **【已确定设计】** `HelperResolver` 只返回 Search 辅助器 JSON，不执行搜索；`MacroBuilder` 不承担搜索策略判断；`AndroidMacroActionExecutor` 不包含应用专用搜索逻辑。
- **【已确定设计】** Enhanced Search 不重复实现 Tap/SetText/PressKey；通过 `MacroActionExecutor` 端口调用既有单动作执行器。
- **【已确定设计】** Root 不是独立搜索方式；`execution` 只是 Intent / Deep Link 的通道选择。
- **【已确定设计】** 不设计候选策略列表；每个应用唯一 `helpers.search` 的 `method` 即唯一方式。
- **【已确定设计】** 单次任务不重新观察页面、不重新匹配配置、不重新生成步骤、不自动重试、不自动切换方式；固定等待只表示时间间隔，不表示条件成立。

---

## 4. Search 辅助对象配置 Schema

### 4.1 载体与唯一性

**【已确定设计】** `helpers.search` 是应用规则 JSON 的子结构，沿用 Schema v1 的 `helpers` 容器。因页面配置以 `辅助器/<包名>/<page.id>.json` 组织，Search Helper 的载体规则定为：

1. 一个应用包名（目录）下，**最多一个页面文件**声明 `helpers.search`。
2. 该 Search Helper 是该应用**唯一的搜索方式**；不允许同一包多个页面分别声明不同搜索方式。
3. 声明 Search Helper 的页面文件本身仍必须是合法 Schema v1 页面（有 `page.id/name` 和至少一个正向匹配条件）；但非页面方式（EXPLICIT_INTENT/DEEP_LINK）**不要求当前页面命中该页**。
4. 页面方式（GENERAL/VIRTUAL_KEYBOARD）要求当前页面**唯一命中声明页**；命中其他页、零命中、冲突均失败，不回退通用入口。
5. 一个包没有任何 Search Helper 是合法状态；此时当前页面搜索仍可走既有通用路径。
6. 一个包多个 Search Helper 是配置冲突；Loader 在包级发布前拒绝该包本次更新（保留旧完整副本，若有）。**不得**按页面顺序、文件顺序、method 优先级或“第一个”选择。

> 这是 E1 为落实“每个应用只配置一种确定的搜索方式”而冻结的最小规则；不新增根级搜索节点，不改变页面文件组织。若后续确需一个应用多套搜索入口，必须另行 Schema 评审。

### 4.2 `helpers.search` 字段

| 字段 | 类型 | 必填 | 默认值 | 适用方式 | 语义与校验 |
|---|---|---:|---|---|---|
| `method` | string enum | 是 | 无 | 全部 | `GENERAL` / `EXPLICIT_INTENT` / `DEEP_LINK` / `VIRTUAL_KEYBOARD`；大小写敏感；未知值报 `UNSUPPORTED_SEARCH_METHOD` |
| `queryFormat` | string enum | 否 | `ORIGINAL` | 全部 | `ORIGINAL` / `PINYIN_INITIALS` / `PINYIN_FULL`；未知值报 `UNSUPPORTED_SEARCH_QUERY_FORMAT` |
| `execution` | string enum | 否 | `APP` | `EXPLICIT_INTENT` / `DEEP_LINK` | `APP` / `ROOT`；其他方式忽略，但存在时必须是合法枚举值 |
| `entry` | object | 条件 | 无 | `GENERAL` / `VIRTUAL_KEYBOARD` | `{x,y}` 归一化屏幕坐标；两种方式必填 |
| `submit` | boolean | 否 | `false` | `GENERAL` / `VIRTUAL_KEYBOARD` | GENERAL：`true` 时 SetText 后按 `ENTER`；VK：`true` 时逐字符后点档案 `submitButton`；其他方式忽略 |
| `intent` | object | 条件 | 无 | `EXPLICIT_INTENT` | 显式 Intent 组件与 Extras；该方式必填 |
| `deepLink` | object | 条件 | 无 | `DEEP_LINK` | URI 模板与可选目标包；该方式必填 |
| `keyboardProfile` | string | 条件 | 无 | `VIRTUAL_KEYBOARD` | 键盘档案 ID；该方式必填；格式 `^[a-z][a-z0-9_]{0,63}$`，必须与文件名主干一致 |

**【已确定设计】** 不同搜索方式只读取自己需要的字段：

- `GENERAL`：读取 `entry`、`submit`；忽略 `execution`、`intent`、`deepLink`、`keyboardProfile`。
- `EXPLICIT_INTENT`：读取 `execution`、`intent`；忽略 `entry`、`submit`、`deepLink`、`keyboardProfile`。
- `DEEP_LINK`：读取 `execution`、`deepLink`；忽略 `entry`、`submit`、`intent`、`keyboardProfile`。
- `VIRTUAL_KEYBOARD`：读取 `entry`、`submit`、`keyboardProfile`；忽略 `execution`、`intent`、`deepLink`。

**【设计判断】** “忽略”指执行语义不读取；为避免拼写错误静默通过，Search Helper 对象本身仍拒绝未知字段。已知但不适用的字段若存在，E2 可选择只做顶层类型检查，或直接拒绝“字段与 method 不匹配”。本文推荐 **fail-closed 拒绝不匹配字段**；无论选哪种，都不得在运行时偷偷切换到该字段描述的方式。

> 错误码分层：Validator/Loader 内部原因码用 `UNSUPPORTED_SEARCH_METHOD` / `UNSUPPORTED_SEARCH_QUERY_FORMAT` / `SEARCH_HELPER_CONFLICT`；运行时 `SearchExecutionResult` 统一映射为 `SEARCH_METHOD_UNSUPPORTED` / `SEARCH_QUERY_FORMAT_UNSUPPORTED` / `SEARCH_CONFIG_CONFLICT`。内部原因码进入 `details`，不得与运行时公开码混用为同一层级。

### 4.3 `entry` 对象

| 字段 | 类型 | 必填 | 约束 |
|---|---|---:|---|
| `x` | number | 是 | 有限数值，`0.0 ≤ x ≤ 1.0`；归一化屏幕宽度 |
| `y` | number | 是 | 有限数值，`0.0 ≤ y ≤ 1.0`；归一化屏幕高度 |

- 原点为当前显示区域左上角；`x` 向右，`y` 向下。
- 坐标基准是**可点击控件中心**，不是控件左上角，也不是图片估算位置。
- v1 不提供 `space` 字段；Search Helper 的 `entry` 固定使用全屏归一化空间。`helpers.targets` 的 `space` 语义不适用于 Search。
- 运行时用实际显示宽高换算，并裁剪到屏幕内；不硬编码 1920×1080。
- 不根据图片估算坐标；必须由真机页面采集/校准得到。

### 4.4 `intent` 对象（EXPLICIT_INTENT）

| 字段 | 类型 | 必填 | 约束 |
|---|---|---|---|
| `component` | string | 是 | Activity 的**全限定类名**；1～255 字符；符合 Java 类名；必须以配置所属包名 + `.` 为前缀；不得包含 `/`、空白或控制字符 |
| `extras` | array | 是 | 1～16 项；至少一项 string extra 的值包含 `{keyword}`；空数组在加载期拒绝 |

**【已确定设计】** `intent.component` 是 Activity 类名，不是 `Intent` action 字符串。目标包名取自配置所属目录或 M4 `SearchMedia.targetPackage`；执行时构造 `ComponentName(targetPackage, component)`，因此组件名与包名都必须明确。

**【设计判断】** 要求 `component` 以 targetPackage + `.` 为前缀，防止应用配置启动其他应用组件；如真实应用确实把搜索 Activity 放在独立包且已验证，需单独评审放行，不在 E1 默认放宽。

`extras[]`：

| 字段 | 类型 | 必填 | 约束 |
|---|---|---|---|
| `key` | string | 是 | 1～128 字符；`^[A-Za-z][A-Za-z0-9_.-]*$`；同一 extras 内不得重复 |
| `type` | string enum | 是 | `string` / `int` / `long` / `boolean` / `float`；大小写敏感 |
| `value` | string | 是 | JSON 中必须为字符串；模板 1～256 字符；无 ISO 控制字符；按 `type` 严格解析；string 替换后最终 ≤512 字符 |

- `{keyword}` 是保留占位符，**只允许出现在 `type=string` 的 `value` 中**；可整值出现，也可嵌入固定文本（如 `"voice:{keyword}"`）。
- `{keyword}` 出现次数不限；执行时全部替换为转换后的关键词。
- 非 string 类型的 `value` 不得含 `{keyword}`；必须是字面量的严格表示：
  - `int`：十进制整数，范围 `-2147483648..2147483647`；拒绝小数/科学计数法/空白/前导 `+`（`-` 允许）。
  - `long`：十进制整数，范围 `-9223372036854775808..9223372036854775807`；规则同上。
  - `boolean`：仅 `true` 或 `false`，区分大小写。
  - `float`：`java.lang.Float.parseFloat` 可解析的有限十进制；拒绝 `NaN`、`Infinity`、`-Infinity`、空白、十六进制、后缀 `f/F/d/D`。
- 转换失败必须报 `SEARCH_EXTRA_TYPE_CONVERSION_FAILED`，带 extra key、type、path；不得跳过该 extra 继续启动。
- 不为 Extra 开放 `uri`、`component`、`bundle`、`array` 等复杂类型；避免把 JSON 变成任意 Intent 构造语言。

### 4.5 `deepLink` 对象（DEEP_LINK）

| 字段 | 类型 | 必填 | 约束 |
|---|---|---|---|
| `uriTemplate` | string | 是 | 1～2048 字符；必须含字面量 `{keyword}`；必须是带 scheme 的绝对 URI；不得含空白/ISO 控制字符 |
| `packageName` | string | 否 | 合法 Android 包名；1～255 字符；省略时使用目标应用包名 |

- **【已确定设计】** 执行时只对 `{keyword}` 做 URI 参数编码，不改变模板中的静态部分；模板里的 `?`、`&`、`=`、`#` 等分隔符由配置作者负责。
- 推荐编码语义：Android `Uri.encode(convertedKeyword)`；空格为 `%20`，中文按 UTF-8 百分号编码，`&`/`=`/`?`/`#`/`/` 等保留字符被编码。
- 多个 `{keyword}` 全部替换；替换值为空时报 `SEARCH_KEYWORD_EMPTY`，不得生成缺少搜索词的 URI。
- `Intent` 使用 `ACTION_VIEW`；`packageName` 存在/省略时均解析为具体目标包并调用 `setPackage`，避免被其他应用接管。APP 通道加 `FLAG_ACTIVITY_NEW_TASK`。
- ROOT 通道固定为 `am start -a android.intent.action.VIEW -d <encodedUri> -p <resolvedPackageName>`。
- URI 校验失败报 `SEARCH_DEEP_LINK_URI_INVALID`；不得把原始关键词直接拼进 URI 后启动。

### 4.6 `queryFormat` 语义

**【已确定设计】** `GENERAL` 是 Search Helper 的一种 `method`，**不等于“无专用配置时的通用回退路径”**；后者仍是既有 `MacroBuilder.genericSearch`，E2 不改变其行为。

**【已确定设计】** `queryFormat` 表示**送入目标应用搜索入口的关键词格式**，不是输入方式，也不能根据目标应用输入框能力反推：

| 值 | 语义 | 示例（西游记） |
|---|---|---|
| `ORIGINAL` | 保留 M4 `SearchMedia` 的原始关键词；不转拼音、不改写、不 trim | `西游记` |
| `PINYIN_INITIALS` | 汉字转拼音首字母并大写；非汉字原样保留 | `XYJ` |
| `PINYIN_FULL` | 汉字转无声调拼音全拼并小写；非汉字原样保留 | `xiyouji` |

- 多音字使用 `pinyin4j` 默认返回的第一个读音；不做语义消歧、候选列表、自动纠错。
- 不处理声调；`ü` 输出 `v`（随 M4 `WITH_V`）。
- 英文大小写、数字、标点、空格按 6.3 的规则保留，不擅自转换。
- 转换一次后即为最终关键词；不因执行失败重新转换或换格式再搜。
- 转换完成不等于搜索成功；仍需真实执行和（测试时人工）结果观察。

### 4.7 `execution` 语义

**【已确定设计】** `execution` 只决定 `EXPLICIT_INTENT` / `DEEP_LINK` 的启动通道：

| 值 | 语义 | 适用 |
|---|---|---|
| `APP` | 用本应用 `Context.startActivity` 发起 Intent；普通应用权限 | EXPLICIT_INTENT / DEEP_LINK，默认 |
| `ROOT` | 经既有 `RootShellGateway`，以固定 `runcon u:r:shell:s0 am start ...` 启动 | EXPLICIT_INTENT / DEEP_LINK |

- `GENERAL` / `VIRTUAL_KEYBOARD` 不读取 `execution`；它们只走 Accessibility 动作。
- Root **不是**独立搜索方式，`method` 枚举中没有 `ROOT`。
- `execution=APP` 失败不得自动改用 ROOT；`execution=ROOT` 失败不得自动改用 APP。每个应用配置一种确定通道。
- 是否真的需要 `ROOT` 由 E2 真机调查决定；没有证据时默认 `APP`。

### 4.8 完整 JSON 示例（合成应用，非真实资产）

以下四份为**同一合成包** `com.example.tv` 的四种互斥示例，逻辑路径示例为
`辅助器/com.example.tv/search.json`。它们只是 Schema 说明：**同一时间只能存在一份 Search Helper**；
四份同时放入同一包会触发 `SEARCH_HELPER_CONFLICT`。四份的 `page.id` 均为 `search`，以匹配逻辑文件名 `search.json`；实际只能存在一份。均省略 `activity`，因为真实 T1 快照 Activity 可能为 null。

#### 4.8.1 GENERAL

```json
{
  "schemaVersion": 1,
  "page": {
    "id": "search",
    "name": "搜索页",
    "recognition": {
      "containsAll": ["搜索", "历史"]
    }
  },
  "helpers": {
    "search": {
      "method": "GENERAL",
      "queryFormat": "PINYIN_FULL",
      "entry": { "x": 0.5, "y": 0.18 },
      "submit": true
    }
  },
  "macros": {}
}
```

执行含义：当前快照唯一命中该页 → `Tap(entry)` → `SetText("xiyouji")` → `PressKey(ENTER)`。

#### 4.8.2 EXPLICIT_INTENT（APP）

```json
{
  "schemaVersion": 1,
  "page": {
    "id": "search",
    "name": "显式 Intent 搜索入口",
    "recognition": {
      "containsAny": ["搜索"]
    }
  },
  "helpers": {
    "search": {
      "method": "EXPLICIT_INTENT",
      "queryFormat": "PINYIN_INITIALS",
      "execution": "APP",
      "intent": {
        "component": "com.example.tv.SearchActivity",
        "extras": [
          { "key": "search_key", "type": "string", "value": "{keyword}" },
          { "key": "search_from", "type": "string", "value": "voice" }
        ]
      }
    }
  },
  "macros": {}
}
```

执行含义：不要求当前页面命中；构造 `ComponentName("com.example.tv", "com.example.tv.SearchActivity")`，
写入 `search_key="XYJ"`、`search_from="voice"`，经 APP 通道启动；不检查结果页。

#### 4.8.3 EXPLICIT_INTENT（ROOT）

```json
{
  "schemaVersion": 1,
  "page": {
    "id": "search",
    "name": "显式 Intent 搜索入口（Root）",
    "recognition": {
      "containsAny": ["搜索"]
    }
  },
  "helpers": {
    "search": {
      "method": "EXPLICIT_INTENT",
      "queryFormat": "ORIGINAL",
      "execution": "ROOT",
      "intent": {
        "component": "com.example.tv.SearchActivity",
        "extras": [
          { "key": "search_key", "type": "string", "value": "{keyword}" }
        ]
      }
    }
  },
  "macros": {}
}
```

执行含义：固定 argv `runcon u:r:shell:s0 am start -n com.example.tv/com.example.tv.SearchActivity --es search_key <keyword>`，
经既有 `RootShellGateway` 执行；不修改 SELinux、不拼任意 Shell。

#### 4.8.4 DEEP_LINK

```json
{
  "schemaVersion": 1,
  "page": {
    "id": "search",
    "name": "Deep Link 搜索入口",
    "recognition": {
      "containsAny": ["搜索"]
    }
  },
  "helpers": {
    "search": {
      "method": "DEEP_LINK",
      "queryFormat": "PINYIN_FULL",
      "execution": "APP",
      "deepLink": {
        "uriTemplate": "exampletv://search?keyword={keyword}",
        "packageName": "com.example.tv"
      }
    }
  },
  "macros": {}
}
```

执行含义：`xiyouji` URI 编码后替换 `{keyword}`，构造 `ACTION_VIEW`，限定 `com.example.tv`，经 APP 通道启动；不检查结果页。

#### 4.8.5 VIRTUAL_KEYBOARD

```json
{
  "schemaVersion": 1,
  "page": {
    "id": "search",
    "name": "虚拟键盘搜索页",
    "recognition": {
      "containsAll": ["搜索", "键盘"]
    }
  },
  "helpers": {
    "search": {
      "method": "VIRTUAL_KEYBOARD",
      "queryFormat": "PINYIN_INITIALS",
      "entry": { "x": 0.5, "y": 0.18 },
      "keyboardProfile": "example_t26",
      "submit": true
    }
  },
  "macros": {}
}
```

对应的独立键盘档案 `键盘/example_t26.json`（**坐标全为占位，必须在 T1 实采后替换**）：

```json
{
  "schemaVersion": 1,
  "packageName": "com.example.tv",
  "layoutName": "Example TV 26 键（占位）",
  "referenceWidth": 1920,
  "referenceHeight": 1080,
  "switchKey": { "x": 0.5, "y": 0.72 },
  "switchWaitMs": 800,
  "submitButton": { "x": 0.92, "y": 0.72 },
  "keys": {
    "a": { "x": 0.10, "y": 0.45 },
    "b": { "x": 0.18, "y": 0.55 },
    "c": { "x": 0.26, "y": 0.45 },
    "d": { "x": 0.34, "y": 0.45 },
    "j": { "x": 0.66, "y": 0.55 },
    "x": { "x": 0.18, "y": 0.35 },
    "y": { "x": 0.26, "y": 0.35 },
    "0": { "x": 0.10, "y": 0.80 },
    "2": { "x": 0.18, "y": 0.80 },
    "6": { "x": 0.34, "y": 0.80 }
  }
}
```

> 上例仅列部分按键用于说明结构；正式档案必须覆盖该应用实际会使用的全部字符键，否则预检会报 `SEARCH_KEYBOARD_KEY_MISSING`。`com.example.tv`、`example_t26` 均为合成标识，不是真实应用资产。

### 4.9 配置版本与兼容策略

- **【已确定设计】** Search Helper 不新增独立版本号；它受页面配置 `schemaVersion=1` 约束。E2 将其注册为 Schema v1 的受控 Helper 子 Schema。
- **【已确定设计】** 键盘档案独立文件，使用自己的 `schemaVersion=1`；读取器只接受整数 `1`。
- 新字段默认必须可选，旧 v1 配置继续有效；删除/重命名/改变语义、新增必填字段、把非法值变为有不同执行含义的合法值，均需版本升级评审。
- 未知字段、重复键、错误类型、错误枚举一律拒绝；不做字段级合并；用户键盘档案整文件覆盖默认同 ID 档案。
- 旧读取器遇到新 Search Helper 会以 `HELPER_SCHEMA_UNAVAILABLE` 拒绝，这是 Schema v1 严格策略的预期行为，不承诺前向兼容。
- **【源码事实】** 当前冻结的 `M5_Schema_v1.md` 把 `helpers.search` 内部字段留给 M5-E；本文即该扩展设计。E2 实施时应补充 Schema 说明或独立子 Schema 文档，但不得把本文未批准字段提前写入生产。
- **【设计判断】** `M5_Architecture.md` §4.6 的 `submitKey: "ENTER"` 只是早期示意。E1 将其收敛为 `submit: boolean`：v1 通用搜索提交键固定 `ENTER`，不开放任意按键映射；`EXPLICIT_INTENT` / `DEEP_LINK` 不需要提交键。若未来确需按键枚举，再单独评审，不在 E1 提前引入。

---

## 5. 四种搜索方式的执行流程

### 5.1 公共前置步骤

所有方式共享同一入口与失败即停原则：

1. **【已确定设计】** 只消费 M4 已解析的 `TvAction.SearchMedia`；不重新解析、不改写 query / targetPackage。
2. **【源码事实】** query 非空白、≤64、无 ISO 控制字符已由调度层校验；Enhanced Search 仍做防御性复核（空白、控制字符、转换后长度）。
3. **【设计判断】** 目标包解析：
   - `targetPackage != null` → 目标包就是它；不要求当前页面属于该包。
   - `targetPackage == null` → 需要当前页面可用快照的 `packageName`；缺失即 `SEARCH_TARGET_PACKAGE_UNRESOLVED`。
4. **【设计判断】** 目标包必须已安装（`PackageManager` 检查）；未安装 → `SEARCH_TARGET_NOT_INSTALLED`，不加载配置、不启动。
5. **【设计判断】** 只加载一次目标包配置：`PageConfigLoader.reloadPackage(targetPackage)`，随后使用 `snapshot().packageConfig(targetPackage)`。
6. **【设计判断】** 包级定位唯一 `helpers.search`：
   - 0 个：若 `targetPackage == null`，可继续既有通用搜索；若调用方要求专用搜索或 `targetPackage != null`，报 `SEARCH_CONFIG_MISSING`（不是配置错误）。
   - 1 个：读取其 `method/queryFormat/...`。
   - >1 个：`SEARCH_CONFIG_CONFLICT`，列出 pageId，禁止选择。
7. **【设计判断】** 配置无效：`SEARCH_CONFIG_INVALID`，带 Loader/Validator 原因码；不得回退通用搜索。
8. **【已确定设计】** 关键词转换失败：`SEARCH_PINYIN_CONVERSION_FAILED` 等；不得改用原文再搜。
9. **【已确定设计】** 专用方式执行失败：立即停止并报告；不得改走通用方式、不得换另一个 method、不得重试。
10. **【已确定设计】** 成功只表示“输入/提交动作已按要求执行完”，不检查结果页、不判断找到影片。

> **配置无效的执行口径**：Loader 本次返回 `CONFIG_INVALID` 时，SearchMedia 失败并报告，不使用该包旧完整副本、不回退通用搜索。Loader 保留旧副本是加载器状态，不等同于执行器可选择旧副本。此口径沿用 C4/M5-D 最终验收的严格失败决定。

**搜索执行安全上限（E1 冻结值，待 T1 校准但不放大）：**

| 上限 | 值 | 说明 |
|---|---:|---|
| 原始 query | 64 UTF-16 | 调度层 `CommandPolicy.maxQueryLength` 已保证 |
| 转换后关键词（GENERAL/Intent/DeepLink） | 128 UTF-16 | 超出失败，不截断 |
| 转换后关键词（VK） | 32 UTF-16 | 超出失败，零点击；`PINYIN_FULL` 易放大，优先 initials/original |
| 搜索动作步数 | 40 | 覆盖 VK 32 字符 + 入口 + 切换 + 提交；超出失败 |
| Intent extras | 16 | 超出失败 |
| URI 模板 / 最终 URI | 2048 / 4096 | 超出失败 |
| Root 命令超时 | 5000ms | 不重试 |
| 整体任务超时 | 15000ms | 既有 Dispatcher；不可延长 |

### 5.2 GENERAL（通用搜索）

**适用**：应用搜索框可通过坐标点按聚焦，且聚焦后标准 `ACTION_SET_TEXT` 可写入。

**前置条件**：

- 页面快照可用，且包名与目标包一致；否则 `SEARCH_TARGET_NOT_FOREGROUND` / `SEARCH_PAGE_SNAPSHOT_UNAVAILABLE`。
- `PageMatcher` 唯一命中声明 Search Helper 的页面；否则 `SEARCH_PAGE_NOT_MATCHED` / `SEARCH_PAGE_CONFLICT` / `SEARCH_PAGE_MISMATCH`。
- `entry` 合法；`queryFormat` 合法；转换后关键词非空且 ≤128。

**步骤**（执行前一次性构建，不在步骤间观察页面）：

```text
1. Tap(entryX, entryY)                   // 点击搜索输入区，聚焦
2. SetText(convertedKeyword)             // 复用既有 Accessibility SetText
3. [submit == true] PressKey(ENTER)      // 复用既有按键执行；submit=false 跳过
```

- `execution/intent/deepLink/keyboardProfile` 忽略。
- 步骤之间由 `SearchActionRunner` 按全局动作间隔等待；默认 300ms，范围 0～2000ms。
- `Tap`/`SetText`/`PressKey` 任一步明确失败 → 停止，返回失败；不跳过、不重试、不追加清除文本。
- `SetText` 成功只表示无障碍动作被接受，不验证输入框显示/应用搜索触发。
- `submit=false` 时成功表示“关键词已发出输入动作”，不表示已提交搜索。

**【待真机确认】** 点击 `entry` 后焦点是否立即落入输入框；若应用需要先进入搜索页再等待，300ms 是否足够。E1 不新增“等待页面条件”字段。

### 5.3 EXPLICIT_INTENT（显式 Intent）

**适用**：应用暴露可通过 `ComponentName` 启动的搜索 Activity，并接受 Extra 关键词。

**前置条件**：

- `intent.component` 合法，且属于目标包命名空间。
- `extras` 结构合法；至少一个 string extra 含 `{keyword}`。
- `execution` 为 APP 或 ROOT。
- 关键词转换完成且长度 ≤128。
- 不要求页面快照、不调用 PageMatcher；但 `targetPackage == null` 时仍需一次观察取得当前包名（仅取包名，不匹配页面）。
- **【设计判断】** 目标包配置必须存在且恰好一个 Search Helper；该 Helper 的 `method=EXPLICIT_INTENT`。

**APP 通道**：

```text
1. 校验/解析 component -> ComponentName(targetPackage, componentClass)
2. 构造 Intent().setComponent(component).addFlags(FLAG_ACTIVITY_NEW_TASK)
3. 逐项按 type putExtra(key, typedValue)
4. Context.startActivity(intent)
5. 捕获 ActivityNotFoundException / SecurityException / 其他异常 -> 明确失败
```

**ROOT 通道**：

```text
1. 校验 component、extra key、typed value
2. 固定 argv：
   runcon  u:r:shell:s0  am  start  -n  <targetPackage>/<componentClass>
   [--es key stringValue | --ei key intValue | --el key longValue |
    --ez key booleanValue | --ef key floatValue] ...
3. RootShellGateway.execute(argv, 5000ms)
4. 检查 RootShellAvailability、timedOut、exitCode、stderr/stdout 失败特征
5. 退出码 0 且无失败特征 -> 启动请求被接受；不验证页面
```

- `execution=APP` 失败不得改用 ROOT；`execution=ROOT` 失败不得改用 APP。
- 不启动当前页面、不点击搜索入口坐标；`entry`/`keyboardProfile` 忽略。
- 成功的唯一含义：`startActivity` 未抛异常，或 `am start` 命令被系统 shell 接受并返回 0/无错误特征。**不是搜索结果成功**。
- `am start` 输出 `Warning: Activity not started, intent has been delivered to currently running top-most instance.` 视为启动请求已接受，不视为搜索成功，也不重试。
- 输出 `Error: Activity not started` / `does not exist` / `Permission Denial` / `Exception` / `AVC: denied` 等视为失败。

### 5.4 DEEP_LINK（深度链接）

**适用**：应用暴露搜索 Deep Link URI，可通过 `ACTION_VIEW` 拉起搜索页并携带关键词。

**前置条件**：

- `deepLink.uriTemplate` 至少含一个字面量 `{keyword}`，且为带 scheme 的绝对 URI。
- 模板长度 ≤2048，无空白/控制字符。
- `execution` APP 或 ROOT；`packageName` 可选且合法。
- 关键词转换完成且长度 ≤128。
- 目标包配置必须存在且恰好一个 Search Helper；该 Helper 的 `method=DEEP_LINK`。
- 不要求页面快照、不调用 PageMatcher；但 `targetPackage == null` 时仍需一次观察取得当前包名（仅取包名，不匹配页面）。

**步骤**：

```text
1. 校验模板
2. convertedKeyword = SearchKeywordConverter.convert(query, queryFormat)
3. encodedKeyword = Uri.encode(convertedKeyword)
4. uri = uriTemplate.replace("{keyword}", encodedKeyword)   // 全部替换
5. 校验最终 uri：scheme 存在、长度 ≤4096、无控制字符
6. APP:
     Intent(ACTION_VIEW, Uri.parse(uri))
       .addFlags(FLAG_ACTIVITY_NEW_TASK)
       .setPackage(deepLink.packageName ?: targetPackage)
       -> startActivity
   ROOT:
     runcon u:r:shell:s0 am start -a android.intent.action.VIEW -d <uri>
       -p <deepLink.packageName ?: targetPackage>
7. 成功 = 启动请求被接受；不检查搜索页/结果页
```

- 默认包名策略：`packageName` 显式存在时 `setPackage` 到该包；省略时使用目标应用包名（配置所属包），即仍限定目标应用，避免被其他应用接管。若 T1 实测某些 URI 必须不限定包，需单独评审并记录，不在 v1 静默放宽。
- 不对模板静态部分做二次编码；只编码替换值。
- URI 构造失败（scheme 缺失、模板 >2048 或最终 >4096、控制字符、编码异常）→ `SEARCH_DEEP_LINK_URI_INVALID`，不启动。
- 启动请求被接受不等于进入搜索结果；不重新观察、不判定成功。

### 5.5 VIRTUAL_KEYBOARD（虚拟键盘）

**适用**：搜索框无可编辑 Accessibility 控件，但应用自带可点击的 26 键/数字键盘；必须通过逐字符坐标按键输入。

**前置条件**：

- 目标包配置恰好一个 Search Helper，且 `method=VIRTUAL_KEYBOARD`。
- 页面快照可用且唯一命中声明 Search Helper 的页面；目标包一致。
- `keyboardProfile` 非空，档案存在、Schema 合法、`profile.packageName == targetPackage`。
- `entry` 合法；`submit=true` 时档案必须有 `submitButton`。
- 关键词转换完成；长度 ≤32 UTF-16 code units（**执行期安全上限，待 T1 校准**）。这是**转换后**长度；`PINYIN_FULL` 会放大中文片名，长标题通常应选 `PINYIN_INITIALS` 或 `ORIGINAL`。超限在动作前失败，不截断。
- 预检：转换后每个字符都能在档案 `keys` 中找到（ASCII 大小写回退规则见 9.5）；任一缺失 → `SEARCH_KEYBOARD_KEY_MISSING`，**不执行任何点击**。

**步骤**（执行前一次性构建）：

```text
1. Tap(entry)                              // 打开/聚焦搜索输入区
2. [profile.switchKey != null] Tap(switch) // 切换到应用自带键盘
3. [switch 后] wait(profile.switchWaitMs ?: globalDelay)
4. 逐字符：Tap(keyCenter(char))；字符间 wait(globalDelay)
5. [submit == true] Tap(profile.submitButton)
```

- `entry` 使用 Search Helper 的 `entry`；`switchKey`/`submitButton` 使用键盘档案坐标。
- 所有坐标都是归一化坐标；运行时换算为实际屏幕像素。
- 等待全部为固定 `delay()`，不等待“键盘出现/文本变化/结果出现”；不做任何执行后检查。
- `switchWaitMs` 存在时优先于全局间隔；仅作用于“切换键点击后、第一个字符前”这一处。其余按键间隔仍用全局值。
- 缺键、档案缺提交按钮、档案包名不匹配、坐标非法 → 预检失败，零点击。
- 执行中某一 Tap 明确失败 → 停止，返回 `SEARCH_KEY_TAP_FAILED`（带字符序号/坐标/底层错误）；不重试、不跳过、不换布局。
- `submit=false` 成功表示字符点击序列完成，不表示输入框显示/应用搜索提交。
- **【已确定设计】** 第一版不支持 T9 九宫格的多击/预测选择；键盘档案必须是“一个字符对应一个可点击键”的直接键位。若某应用只有 T9 且需要候选选择，E1 结论为暂不支持，不写猜测逻辑。

---

## 6. 拼音转换设计

### 6.1 转换接口

**【设计判断】** 建议接口（E3 实施，纯 Kotlin/JVM，不依赖 Android UI）：

```kotlin
enum class SearchQueryFormat {
    ORIGINAL,
    PINYIN_INITIALS,
    PINYIN_FULL
}

sealed interface SearchKeywordConversionResult {
    data class Success(
        val original: String,
        val converted: String,
        val format: SearchQueryFormat
    ) : SearchKeywordConversionResult

    data class Failure(
        val errorCode: String,
        val message: String,
        val charIndex: Int? = null
    ) : SearchKeywordConversionResult
}

interface SearchKeywordConverter {
    fun convert(query: String, format: SearchQueryFormat): SearchKeywordConversionResult
}

class PinyinSearchKeywordConverter(
    private val pinyinMatcher: PinyinMatcher = PinyinMatcher()
) : SearchKeywordConverter
```

- 只暴露一个纯函数入口；无状态、可并发调用。
- 不返回候选列表；不自动纠错；不自动换格式。
- 失败原因可定位到字符下标，但不把完整敏感文本写入错误报告。
- 不新增依赖：复用 `:tv` 已有的 `pinyin4j` 与 `PinyinMatcher`。

### 6.2 转换规则

**【已确定设计】** 按以下规则处理，不做额外语言处理：

1. **ORIGINAL**：原样返回 M4 传入的 `SearchMedia.query`（M4 已在自身 `cleanQuery` 中做过其既有清洗）；Enhanced Search 不再 trim、不改大小写、不删标点、不做 Unicode 归一化。
2. **汉字判断**：与 M4 保持一致，仅 `'\u4E00'..'\u9FFF'` 视为汉字。扩展 A/B、兼容区、`〇` 等不转换，按非汉字原样保留。
3. **汉字全拼**：对单个汉字调用 `PinyinMatcher.syllables(char.toString())`，取第一个音节；无音节或返回仍为该汉字 → `SEARCH_PINYIN_CONVERSION_FAILED`。多音字取 `pinyin4j` 返回的第一个读音；无声调；小写；`ü` → `v`。
4. **汉字首字母**：取上述音节的首字符并转大写（`zh/ch/sh` → `Z/C/S`）；只对汉字生成首字母。
5. **非汉字**：ASCII 字母、数字、标点、空白、符号、emoji 等**原样保留**，不转拼音、不改大小写、不删除、不插入分隔符。这样 `ABC西游记` 的首字母为 `ABCXYJ`，全拼为 `ABCxiyouji`。
6. **不处理声调、不做多音字消歧、不做同音字替换、不做简繁转换。**
7. **控制字符**：`Char.isISOControl()` 为 true 的输入在转换前拒绝，报 `SEARCH_KEYWORD_INVALID`；不进入 pinyin4j。
8. **空结果**：转换后为空或全空白 → `SEARCH_KEYWORD_EMPTY`。
9. **长度**：原始 query 已由 Dispatcher 限制 ≤64；转换后统一上限 128 UTF-16 code units；VK 另限 ≤32。超限在动作前失败。
10. **不做 trim**：保留用户原始空格/标点；是否适合目标应用由应用配置与真机验证决定。GENERAL 的 `SetText` 已有“非空白”校验；纯空格会在转换层拒绝。

**【设计判断】** 为什么非汉字保留而不是删除：pinyin4j 对非汉字返回 null；M4 现有封装把每个非汉字作为单字符保留（只做小写）。删除标点/英文会改变用户搜索词，属于超出“拼音转换”的语义改写；保留是最小、可预测规则。虚拟键盘若没有对应键，由预检明确失败，而不是静默删除。

### 6.3 示例

| 原始关键词 | ORIGINAL | PINYIN_INITIALS | PINYIN_FULL |
|---|---|---|---|
| 西游记 | 西游记 | `XYJ` | `xiyouji` |
| 电影2026 | 电影2026 | `DYY2026` | `dianying2026` |
| ABC西游记 | ABC西游记 | `ABCXYJ` | `ABCxiyouji` |
| A-B 西游记 | A-B 西游记 | `A-B XYJ` | `A-B xiyouji` |
| 你好，世界 | 你好，世界 | `NH，SJ` | `nihao，shijie` |

> 上表后两行是规则演算，不是 M4 现有测试用例。标点/空格原样保留；VK 遇到 `-`/空格/中文标点会报缺键，除非未来评审允许这些键。

### 6.4 M4 拼音库复用调查结论

**结论：优先复用 `pinyin4j:2.5.1` 依赖与 `PinyinMatcher` 的汉字音节能力；不新增第二套拼音库；不修改 M4。**

具体差距：

1. `PinyinMatcher` 没有 `initials()`/`firstLetters()` 公开方法；首字母只能由 `syllables()` 结果派生。
2. `PinyinMatcher.syllables()` 对非汉字统一 `lowercaseChar()`；直接对混合 query 调用会丢失英文大小写，不满足“英文字母保留”。
3. `PinyinMatcher.pinyinString()` 是“全拼拼接”，不是“逐字符保留非汉字”的搜索转换接口。
4. 当前封装没有长度上限、没有转换失败结果类型；搜索模块需自己加防御与错误码。

最小扩展建议（按优先级）：

| 方案 | 做法 | 评价 |
|---|---|---|
| A（推荐，E3 实施） | 在 `automation/search/` 新增 `PinyinSearchKeywordConverter`，逐字符判断；仅汉字调用现有 `PinyinMatcher.syllables(单字)`；非汉字原样追加；首字母取音节首字符大写 | 复用现有库与封装行为；不改 M4；不新增依赖；代码量小；英文大小写可控 |
| B（需 M4 评审） | 给 `PinyinMatcher` 增加新的纯函数方法，如 `hanziSyllable(char)`、`pinyinInitials(text, preserveNonHan=true)`，不改变现有方法语义 | 复用更彻底，但属于修改 M4；E1 不采用，需项目负责人批准并补 M4 回归 |
| C（禁止） | 引入 TinyPinyin、HanLP 等第二套拼音库 | 增加依赖/APK 体积/行为差异，违反“不增加拼音库依赖” |

**E1 选择 A**：不修改 M4、不新增拼音库；只新增 Enhanced Search 内部薄转换器。该转换器不是第二套拼音库，仍使用 `pinyin4j` 与 M4 封装。

- **【设计判断】** 依赖方向为 `automation/search` → `parser/pinyin/PinyinMatcher`（只读复用）；M4 不反向依赖搜索模块。该单向依赖需在 E3 代码评审时确认，若评审要求严格分层，可在 E3 前改为共享拼音工具，但不得改变 M4 现有行为。

### 6.5 拼音转换测试计划

单元测试至少覆盖：

- `ORIGINAL`：中文/英文/数字/空格/标点/混合原样；不 trim；不改变大小写。
- `PINYIN_FULL`：`西游记 → xiyouji`；`电影2026 → dianying2026`；`ABC西游记 → ABCxiyouji`；`A-B 西游记 → A-B xiyouji`。
- `PINYIN_INITIALS`：`西游记 → XYJ`；`电影2026 → DYY2026`；`ABC西游记 → ABCXYJ`；`A-B 西游记 → A-B XYJ`。
- 多音字：断言取 `PinyinMatcher.syllables(单字).first()`，不声称语义正确。
- `ü`：如“女” → `nv`（与 M4 `WITH_V` 一致）。
- 标点/空格/emoji：原样保留；不删除、不替换。
- 控制字符：拒绝 `SEARCH_KEYWORD_INVALID`。
- 空/全空白：`SEARCH_KEYWORD_EMPTY`。
- 超长：转换后 >128 拒绝；VK >32 拒绝。
- 汉字范围外：扩展 A 字符不被当汉字转换（记录为已知限制，不静默“修正”）。
- 不新增依赖：`:tv` 依赖树中不得出现第二套拼音库；测试只使用现有 `pinyin4j`。

---

## 7. Intent 与 Deep Link 参数设计

### 7.1 全部参数使用字符串

**【已确定设计】** JSON 中 Extra 的 `key`、`type`、`value` 全部是字符串；Deep Link 的 `uriTemplate`、`packageName` 全部是字符串。Kotlin 执行时按 `type` 转成实际类型；不接受 JSON 数字/布尔直接作为 Extra 值，避免“字符串数字”和“数值数字”双契约。

### 7.2 类型转换与边界

| type | Kotlin 类型 | 解析规则 | 失败码 |
|---|---|---|---|
| `string` | `String` | 原样；替换 `{keyword}`；非空白；≤256 | `SEARCH_EXTRA_TYPE_CONVERSION_FAILED` |
| `int` | `Int` | 十进制，严格整数；32 位范围 | 同上 |
| `long` | `Long` | 十进制，严格整数；64 位范围 | 同上 |
| `boolean` | `Boolean` | 仅 `true`/`false` | 同上 |
| `float` | `Float` | 有限十进制；`Float.parseFloat`；拒绝 NaN/Infinity | 同上 |

- 任一 Extra 转换失败：整个搜索失败，不启动；不跳过该 Extra。
- Extra key 重复：配置无效 `SEARCH_EXTRA_DUPLICATE_KEY`；不采用“后者覆盖前者”。
- Extra key 不合法：`SEARCH_EXTRA_KEY_INVALID`。
- 无 `{keyword}` 的 string extra 是常量，合法；但 extras 中必须至少有一个含 `{keyword}` 的 string extra，否则 `SEARCH_INTENT_KEYWORD_EXTRA_MISSING`。
- 非 string extra 含 `{keyword}`：`SEARCH_PLACEHOLDER_TYPE_INVALID`。
- 非 string extra 的 `value` 无法解析：`SEARCH_EXTRA_TYPE_CONVERSION_FAILED`。

### 7.3 显式 Intent 组件

- `intent.component` 是全限定 Activity 类名，例如 `com.example.tv.SearchActivity`。
- 目标包名 `targetPackage` 来自 M4 或当前页面；执行时构造 `ComponentName(targetPackage, component)`。
- `component` 必须以 `targetPackage + "."` 开头；否则 `SEARCH_COMPONENT_OUTSIDE_PACKAGE`。
- 不接受 `pkg/.Activity`、`pkg/Activity`、相对类名、空串；如果需要简写，E2 评审后再加，不在 E1 私放。
- 长度 1～255；只允许 Java 类名字符与 `$`；不允许 `/`、空格、控制字符、`;`、`&`、`|`、反引号等 shell 元字符。
- 不硬编码任何真实应用 Activity 名；配置资产负责填写，代码只校验。
- v1 不开放 `action`、`category`、`flags`、`data`、`mimeType` 字段；如 T1 证明某搜索 Activity 必须 action/category，E2 评审后新增受控字段，禁止 JSON 自由写 Intent 选项。

### 7.4 Deep Link URI

- `uriTemplate` 必须含字面量 `{keyword}`，至少一次。
- 必须匹配 `^[A-Za-z][A-Za-z0-9+.-]*:`（有 scheme）；不支持相对 URI。
- 模板长度 1～2048；不得含空白、ISO 控制字符、`\u0000`。
- 关键词先 `Uri.encode`，再替换；不对模板其他部分编码/解码。
- 最终 URI 再次校验 scheme 与长度（≤4096）；失败 `SEARCH_DEEP_LINK_URI_INVALID`。
- `packageName` 可选；若存在必须是合法包名；省略时使用目标应用包名并 `setPackage`，见 4.5/5.4。

### 7.5 APP / ROOT 通道差异

| 项目 | APP | ROOT |
|---|---|---|
| 显式 Intent | `Intent().setComponent(ComponentName)` + `putExtra` + `startActivity` | `runcon u:r:shell:s0 am start -n <pkg>/<cls>` + `--es/--ei/--el/--ez/--ef` |
| Deep Link | `Intent(ACTION_VIEW, uri)` + `setPackage(resolvedPkg)` + `startActivity` | `am start -a android.intent.action.VIEW -d <uri> -p <resolvedPkg>` |
| 成功判定 | `startActivity` 未抛异常 | `RootShellResult.exitCode==0`、非 timedOut、输出无失败特征 |
| 失败判定 | `ActivityNotFoundException`/`SecurityException`/其他异常 | Root 不可用/拒绝/命令不存在/SELinux 拒绝/超时/非 0/输出错误 |
| 结果验证 | 无 | 无 |
| 自动切换通道 | **禁止** | **禁止** |

**【待真机确认】** Android 7.1 的 `am` 是否支持 `--el`（long）与 `--ef`（float）；若某类型不支持，E2 必须明确拒绝该配置或报告不支持，不能静默改成 string 后继续。`--ez` 的布尔值拼写、`-p` 包名限制也需要 T1 实测登记。

### 7.6 Intent / Deep Link 错误

| 错误码 | 触发 |
|---|---|
| `SEARCH_CONFIG_MISSING` | 目标包无页面配置，或无 Search Helper，但调用方要求专用搜索 |
| `SEARCH_CONFIG_INVALID` | Loader/Validator 判定配置无效，或 Search 子 Schema 不合法 |
| `SEARCH_CONFIG_CONFLICT` | 同包多个页面声明 Search Helper |
| `SEARCH_METHOD_UNSUPPORTED` | `method` 不在四值白名单 |
| `SEARCH_QUERY_FORMAT_UNSUPPORTED` | `queryFormat` 不在三值白名单 |
| `SEARCH_COMPONENT_INVALID` | 组件名格式/长度/字符非法 |
| `SEARCH_COMPONENT_OUTSIDE_PACKAGE` | 组件不以目标包名 + `.` 开头 |
| `SEARCH_EXTRA_INVALID` | extras 结构非法（非数组、非对象、超数量） |
| `SEARCH_EXTRA_KEY_INVALID` | Extra key 非法 |
| `SEARCH_EXTRA_DUPLICATE_KEY` | 同 extras 重复 key |
| `SEARCH_EXTRA_TYPE_CONVERSION_FAILED` | 类型解析/转换失败 |
| `SEARCH_PLACEHOLDER_TYPE_INVALID` | 非 string Extra 含 `{keyword}` |
| `SEARCH_INTENT_KEYWORD_EXTRA_MISSING` | 显式 Intent 没有任何含 `{keyword}` 的 string extra |
| `SEARCH_DEEP_LINK_URI_INVALID` | URI 模板/最终 URI 非法 |
| `SEARCH_INTENT_LAUNCH_FAILED` | APP/ROOT 启动请求明确失败 |
| `SEARCH_ROOT_UNAVAILABLE` | Root 不可用 |
| `SEARCH_ROOT_PERMISSION_DENIED` | Root 授权拒绝 |
| `SEARCH_ROOT_COMMAND_NOT_FOUND` | `runcon` / `am` 不存在 |
| `SEARCH_ROOT_SELINUX_DENIED` | SELinux/AVC 拒绝 |
| `SEARCH_ROOT_TIMEOUT` | Root 命令超时 |
| `SEARCH_ROOT_COMMAND_FAILED` | Root 命令非 0/输出错误/退出码未知 |

> 与既有 `ErrorCodes` 的关系：`ROOT_UNAVAILABLE`、`ROOT_PERMISSION_DENIED`、`ROOT_COMMAND_NOT_FOUND`、`ROOT_SELINUX_DENIED`、`ROOT_COMMAND_FAILED`、`ACTION_TIMEOUT` 已存在。**本文采用新增 `SEARCH_ROOT_*` 作为搜索运行时错误码**，不复用既有码作为 `searchError`；底层 details 继续保留 `rootStatus`、`rootExitCode`、`rootStderr` 等既有语义。E2 不得两套并存。

---

## 8. Root 安全调用设计

### 8.1 已验证的 Root 环境

**【源码事实】** 当前项目生产 Root 路径：

- `SuRootShellGateway` 通过 `ProcessBuilder("su", "-c", command)` 启动。
- `command` 不是任意 JSON 字符串，而是 `argv.joinToString(" ") { shellQuote(it) }` + 固定退出码标记后缀。
- `shellQuote`：安全字符 `[A-Za-z0-9_./:=+-]+` 直接使用；其余单引号包裹，内部 `'` 转义为 `'\''`。
- `SuMacroRootKeyInjector` 的 argv 固定为 `["runcon","u:r:shell:s0","input","keyevent",<数字键码>]`。
- T1 已验证该路径可注入 DPAD_UP/DOWN/LEFT/RIGHT/CENTER；`rootShellContext=u:r:shell:s0`；无 AVC。
- 该路径未修改 SELinux 策略、未关闭 SELinux、未加宽 allow、未引入 `sendevent`/`uinput`。

**【待真机确认】** 任务描述给出的 `su 0 runcon u:r:shell:s0 am start ...` 与当前生产 `su -c "... runcon ... am start ..."` 是否等价。E2 必须：

1. 优先复用现有 `RootShellGateway`/`SuRootShellGateway`，不另建第二套 Root 通道；
2. 在 T1 上对 `am start` 做实测；
3. 如 `su -c` 与 `su 0` 行为不同，先报告差异，不擅自改变现有 Root 执行方式；
4. 不因搜索需求修改 `SuRootShellGateway` 的可用性检查、退出码标记或按键路径。

### 8.2 固定可执行程序与操作类型

**【已确定设计】** 搜索侧 Root 只允许以下固定形态，不接受任意 Shell：

```text
runcon u:r:shell:s0 am start -n <targetPackage>/<componentClass> [typed extras]
runcon u:r:shell:s0 am start -a android.intent.action.VIEW -d <uri> -p <resolvedPackageName>
```

- 程序固定：`runcon`、`am`、`start`。
- 操作类型固定为上面的显式组件启动或 VIEW 深链接启动。
- Extra 选项只允许由 `type` 映射出的固定项：`--es`、`--ei`、`--el`、`--ez`、`--ef`。
- 禁止 `sh`、`-c`（在 am 之后）、`input`、`pm`、`settings`、`cmd`、`rm`、`chmod`、`setenforce`、`mount`、`sendevent`、`uinput`、重定向、管道、`;`、`&&`、`||`、`$()`、反引号等。
- JSON 中不存在 `shell`、`command`、`args`、`argv`、`script` 字段；出现即 `UNKNOWN_FIELD`。
- 程序名/选项名来自代码常量，不来自 JSON；JSON 只能提供受校验的 component、key、typed value、uri、package。

### 8.3 argv 构造与转义

**【设计判断】** 新增 `RootSearchIntentLauncher`，输入类型化 `SearchLaunchSpec`，输出固定 argv：

```kotlin
// 示意，不是已实现代码
sealed interface SearchLaunchSpec {
    data class Component(
        val targetPackage: String,
        val componentClass: String,
        val extras: List<TypedExtra>
    ) : SearchLaunchSpec

    data class View(
        val uri: String,
        val resolvedPackageName: String
    ) : SearchLaunchSpec
}
```

- Component 分支：
  `["runcon", "u:r:shell:s0", "am", "start", "-n", "$targetPackage/$componentClass"] + extras.flatMap { listOf(option, key, value) }`
- View 分支：
  `["runcon", "u:r:shell:s0", "am", "start", "-a", "android.intent.action.VIEW", "-d", uri, "-p", resolvedPackageName]`
- 每个 argv 元素原样交给 `RootShellGateway.execute(argv, timeoutMs)`；**不预先拼接成字符串**，不预先加引号；由 `SuRootShellGateway` 统一 `shellQuote`。
- 不接受 JSON 的 `option`/`flag`；`option` 由 Kotlin 的 `TypedExtra.type` 决定。
- 不以 `--` 开头的用户关键词作为额外选项位置；关键词只出现在 `--es` 的 value 位置（或 URI 的 `-d` value 位置），由 argv 位置保证。

**现有 gateway 的安全边界必须说清**：当前 `SuRootShellGateway` 不是“ProcessBuilder 参数数组直传”，而是把 `argv` 逐项 `shellQuote` 后拼成一条 `su -c` 命令字符串再交给 `su` 执行。搜索模块的可信前提是：**调用方只传固定程序 + 已校验参数，引用与拼接全部由既有 gateway 完成**。搜索模块不得自行 `joinToString`、不得自行加引号、不得传入预拼接命令。不能仅凭“用了 ProcessBuilder”就宣称无注入风险；E2 必须用 §8.8 的注入用例在 JVM 与 T1 上验证 gateway 的实际引用行为。

**搜索侧唯一 Root 入口**：`RootSearchIntentLauncher`。`EnhancedSearchCoordinator`、四个 method executor、UI/HTTP 层均不得直接调用 `RootShellGateway`；这样“固定程序/固定操作类型”才有可审查的边界。

### 8.4 校验

| 对象 | 规则 |
|---|---|
| targetPackage | 合法包名 `^[a-zA-Z][a-zA-Z0-9_]*(\.[a-zA-Z][a-zA-Z0-9_]*)+$`；≤255；必须属于已加载包配置，且已安装 |
| component | 全限定 Java 类名；≤255；必须以 targetPackage + `.` 开头；无 `/`、空白、控制字符、shell 元字符 |
| extra key | 1～128；`^[A-Za-z][A-Za-z0-9_.-]*$`；不含 `{keyword}`；不重复 |
| extra value | 模板字符串 1～256；string 替换后 ≤512；无 ISO 控制字符；按 type 严格解析；float 有限 |
| URI | 模板 ≤2048；含 `{keyword}`；scheme 合法；最终 URI ≤4096 且无控制字符；关键词已编码 |
| extras 数 | ≤16 |
| argv 数 | ≤64（组件 + 最多 16×3 + 固定头部；留余量） |
| 单参数长度 | ≤2048（URI）；其他按字段上限 |
| 命令总长 | ≤8192 字符（设计安全上限，待 T1 验证） |

- 非法值不得“截断后执行”；必须失败。
- 控制字符（`isISOControl`）一律拒绝，包括换行、制表、NUL。
- 拒绝以 `--` 开头的 Extra key（regex 已不允许）；Extra value 是否允许以 `--` 开头由 E2 T1 实测决定，默认允许但记录测试。

### 8.5 执行、超时、退出码与错误输出

- 命令超时固定 **5000ms**（与现有 Root 按键默认一致）；不新增无限等待。
- 执行前检查 `RootShellAvailability`：
  - `AVAILABLE` → 继续；
  - `DENIED` → `SEARCH_ROOT_PERMISSION_DENIED`；
  - `SU_NOT_FOUND` → `SEARCH_ROOT_UNAVAILABLE`；
  - `UNKNOWN` → `SEARCH_ROOT_UNAVAILABLE`。
- 检查 `am` 命令存在（`hasCommand("am")`）；不存在 → `SEARCH_ROOT_COMMAND_NOT_FOUND`。
- `runcon` 不存在 / 无法切域 → 由 `RootShellResult.stderr` 识别，报 `SEARCH_ROOT_SELINUX_DENIED` 或 `SEARCH_ROOT_COMMAND_NOT_FOUND`。
- `timedOut == true` → `SEARCH_ROOT_TIMEOUT`；不重试。
- `exitCode != 0` → 按 stderr 特征映射：
  - AVC denied / selinux → `SEARCH_ROOT_SELINUX_DENIED`；
  - permission denied / not allowed → `SEARCH_ROOT_PERMISSION_DENIED`；
  - not found / inaccessible / no such file → `SEARCH_ROOT_COMMAND_NOT_FOUND`；
  - killed / exit 137 → `SEARCH_ROOT_COMMAND_FAILED`（reason=process_killed）；
  - exit status marker missing / -1 → `SEARCH_ROOT_COMMAND_FAILED`（reason=exit_status_unknown）。
- `exitCode == 0` 仍扫描 stdout/stderr：
  - `AVC: denied` → SELinux 拒绝；
  - `NullPointerException` / `DeadObjectException` / `FATAL EXCEPTION` / `java.lang.` / `Killed` → 命令失败；
  - `Error:` / `Exception` / `Permission Denial` / `does not exist` / `Unable to` → 启动失败；
  - `Warning: Activity not started, intent has been delivered to currently running top-most instance.` → 视为启动请求被接受，不当作失败；
  - `Status: ok` / `Starting:` 可作为成功诊断，但不是业务搜索成功。
- **【已确定设计】** 退出码 0 不等于用户目标达成；输出无错误特征也不等于搜索结果出现。

### 8.6 错误映射

| 条件 | searchError | 底层 details |
|---|---|---|
| su 不存在 | `SEARCH_ROOT_UNAVAILABLE` | `rootStatus=SU_NOT_FOUND` |
| su 拒绝 | `SEARCH_ROOT_PERMISSION_DENIED` | `rootStatus=DENIED` |
| su 未知 | `SEARCH_ROOT_UNAVAILABLE` | `rootStatus=UNKNOWN` |
| `am` 不存在 | `SEARCH_ROOT_COMMAND_NOT_FOUND` | `rootCommand=am` |
| runcon/域拒绝 | `SEARCH_ROOT_SELINUX_DENIED` | `rootStderr`, `rootShellContext` |
| 超时 | `SEARCH_ROOT_TIMEOUT` | `rootTimedOut=true` |
| 非 0 | `SEARCH_ROOT_COMMAND_FAILED` | `rootExitCode` |
| 退出码未知 | `SEARCH_ROOT_COMMAND_FAILED` | `rootFailureReason=exit_status_unknown` |
| 输出 Error/Exception | `SEARCH_INTENT_LAUNCH_FAILED` | `rootFailureEvidence` |
| 命令不存在（stderr） | `SEARCH_ROOT_COMMAND_NOT_FOUND` | `rootFailureReason=command_not_found` |

- 首次 Root 授权与 3 秒可用性检查冲突的已知限制继承 D4：首次可能返回 `ROOT_UNAVAILABLE`；E2 不通过重试/延长等待掩盖，用户需先在 TV 完成 SuperSU 授权。**【已确定设计】不修改现有 Root 授权方式。**
- 任何 Root 失败都不得自动改走 APP 通道；反之亦然。

### 8.7 禁止事项

- 不修改 SELinux 模式、不 `setenforce 0`、不新增 `allow` 规则。
- 不扩大 Root 权限范围（不 mount/chmod/chown/setprop/install/卸载/读私有数据）。
- 不提供任意 Shell/命令入口。
- 不把用户关键词直接拼进 Shell 命令字符串；关键词只作为已引用 argv 的 value。
- 不把 JSON 的 `component`/`key` 当作命令或选项；只作为受校验的组件名/Extra key。
- 不把 `packageName`/URI 直接作为 shell 片段；URI 经编码和校验后作为单参数。
- 不绕过组件导出/权限限制；不 `--user` 切换、不 `-f` 强制标志（除非 E2 真机证明必须且单独评审）。
- 不重试 Root 命令；不把 `su` 退出码 0 直接当成功（沿用 gateway 内部退出码标记）。
- 不记录 Root 授权凭据、SuperSU 提示、Token。

### 8.8 Root 安全测试

单元/JVM（注入假 `RootProcessRunner`）：

1. 断言 argv 精确顺序与内容：`runcon,u:r:shell:s0,am,start,-n,<pkg>/<cls>,--es,key,value`。
2. 关键词含 `"`、`'`、`;`、`&`、`|`、`$`、反引号、`\`、换行、空格、中文时，argv 中仍是单个 value 元素；gateway 的 `shellQuote` 输出只含一个命令与一个退出码标记。
3. Extra key 含 `;`/空格/`--` 时配置校验拒绝，不进入执行。
4. component 含第二个 `/`、`..`、空格、`;` 拒绝。
5. URI 模板含控制字符/无 scheme/超长拒绝；关键词含 `&`/`?`/`#` 时最终 URI 中已编码。
6. Root 超时 → `SEARCH_ROOT_TIMEOUT`，不重试。
7. 退出码 0 但 stderr 含 `AVC: denied` → `SEARCH_ROOT_SELINUX_DENIED`。
8. 退出码 0 但 stdout 含 `Error: Activity not started` → `SEARCH_INTENT_LAUNCH_FAILED`。
9. 退出码 0 且 `Warning: Activity not started...` → 启动请求接受（不误报失败）。
10. 退出码 0 但无退出码标记 → 失败，不当作成功。
11. APP 失败不调用 Root；Root 失败不调用 APP（通道固定）。
12. 不允许 JSON 传入 `sh`/`-c`/`input` 等；未知字段拒绝。

T1 真机：

- 已验证 Root 授权、`runcon u:r:shell:s0` 可执行；
- 用一个合成 Activity/已有应用搜索 Activity 验证 `am start -n` 与 `--es`；
- 验证 `--ei/--el/--ez/--ef` 支持情况；
- 验证失败场景输出（不存在组件/未导出/权限拒绝）；
- 不修改 SELinux、不扩大权限。

---

## 9. 虚拟键盘 JSON 设计

### 9.1 文件组织与加载

**【设计判断】** 键盘档案独立于页面配置，逻辑路径建议：

```text
APK 默认：tv/src/main/assets/键盘/<profileId>.json
用户覆盖：<TV filesDir>/键盘/<profileId>.json
```

- `<profileId>` 匹配 `^[a-z][a-z0-9_]{0,63}$`，必须与文件主干一致；不允许 `/`、`\`、`..`、空格。
- 文件内 `schemaVersion` 必须为整数 `1`；`packageName` 必须是非空合法包名；`layoutName` 非空 1～64。
- 用户同 ID 文件整文件覆盖默认；用户文件存在但损坏/校验失败时**不得**回退默认同 ID；该次加载明确失败（与页面配置覆盖语义一致）。
- 默认档案只读；用户档案在 `filesDir`。
- 先用 `StrictJsonParser` 做严格 JSON 解析（重复键、数字 token、语法、尾随内容），再做 Keyboard Schema 校验。
- 单文件上限沿用 256 KiB；每档案 `keys` 最多 64 项；未知字段拒绝。
- 键盘档案加载是独立 Store；不改变 `PageConfigLoader` 的页面扫描（当前页面 Loader 只扫包目录一层 `.json`，不要把键盘档案放进 `辅助器/<pkg>/` 根目录，以免被当成页面配置）。

> 该路径是 E1 的最小设计建议，需 E2/E4 评审确认；确认前不得创建正式资产目录。也正因如此，E1 不修改 `PageConfigLoader`。

### 9.2 键盘档案 Schema

| 字段 | 类型 | 必填 | 默认 | 校验 |
|---|---|---:|---|---|
| `schemaVersion` | integer | 是 | 无 | 必须为 JSON 整数 `1`；`"1"`/`1.0`/`true` 拒绝 |
| `packageName` | string | 是 | 无 | 合法包名；≤255；必须与加载时的目标包名精确相等；不得为空 |
| `layoutName` | string | 是 | 无 | trim 后 1～64；不得首尾空白；可为中文 |
| `referenceWidth` | integer | 是 | 无 | 1～10000；采集时屏幕宽度 |
| `referenceHeight` | integer | 是 | 无 | 1～10000；采集时屏幕高度 |
| `switchKey` | object | 否 | 无 | `{x,y}` 归一化点；有按下才算键盘切换 |
| `switchWaitMs` | integer | 否 | 无 | 0～5000；仅当 `switchKey` 存在时合法；优先于全局间隔 |
| `submitButton` | object | 否 | 无 | `{x,y}` 归一化点；Search Helper `submit=true` 时必填 |
| `keys` | object | 是 | 无 | 1～64 个键；键名单个 ASCII 字母/数字；值为 `{x,y}` |

- `keys` 键名规则：`^[A-Za-z0-9]$`；大小写敏感；正式档案建议统一小写字母。查找时先精确，再 ASCII 大小写回退（见 9.5）。
- `keys` 值不得为 `null`/数组/字符串；`x`/`y` 必须是有限 JSON number，`0.0 ≤ x ≤ 1.0`，`0.0 ≤ y ≤ 1.0`。
- 档案不接受 `deleteKey`/`clearKey`/`spaceKey` 等未确定字段；未知字段拒绝。E1 不设计删除/清空/切换输入模式动作。
- `referenceWidth/Height` 只用于记录采集基准与人工核对，不参与运行时坐标计算；运行时以设备实际显示宽高换算。
- 不根据图片估算坐标；坐标必须来自 T1 页面采集（节点 bounds 中心或人工实测中心）。
- 不硬编码真实应用包名/键位到 Kotlin；档案由配置资产提供。

### 9.3 坐标换算

**【已确定设计】**

```text
displayWidthPixels, displayHeightPixels 来自设备当前显示
screenX = round(normalizedX * displayWidthPixels).coerceIn(0, displayWidthPixels - 1)
screenY = round(normalizedY * displayHeightPixels).coerceIn(0, displayHeightPixels - 1)
```

- `x/y` 范围 0～1；`1.0` 裁剪为 `dimension - 1`，避免越界。
- 基准是**按键字母的正中心**；不是键位左上角、不是图片像素估算点。
- `entry`、`switchKey`、`keys[*]`、`submitButton` 全部使用同一换算。
- v1 不做窗口 inset/导航栏/状态栏补偿；T1 电视全屏场景由真机校准保证。若实测有偏移，先报告，不在 E1 私自加偏移公式。
- v1 不根据 `referenceWidth/Height` 做二次缩放；归一化已经是分辨率无关表示。参考宽高只用于审核采集环境。
- `PageSnapshot` 没有屏幕宽高字段；E2 需要新增一个只读 `SearchDisplayMetricsProvider`（或等价最小端口）提供实际宽高。不得把 1920/1080 写死到执行器。
- `Tap` 坐标仍受既有 `AccessibilityServiceActionPerformer` 的屏幕范围安全检查；换算后的坐标必须在 `[0,widthPixels)`/`[0,heightPixels)` 内。

### 9.4 等待规则

**【已确定设计】**

1. 每次点击之间遵循现有全局动作间隔 `MacroExecutionConfig.delayBetweenActionsMs`（默认 300ms，0～2000ms）。
2. 键盘档案可单独配置 `switchWaitMs`（0～5000ms）。
3. `switchWaitMs` 优先于全局默认值，且**只作用于键盘切换按钮点击后、第一个字符点击前**。
4. 其他字符之间、入口点击后、提交按钮前，均使用全局动作间隔。
5. 所有等待是固定 `delay()`，不是“等待键盘出现/等待页面条件成立”；不得在等待后重新观察页面。
6. 一次搜索执行开始时读取一次全局间隔快照；执行中设置变化不改变本次节奏。键盘档案在本次搜索开始时加载一次。
7. 等待计入 Dispatcher 整体 15s 超时；取消时 `delay()` 必须可取消。
8. 不使用阻塞 `Thread.sleep`。

**【设计判断】** 若 `switchWaitMs` 未配置，使用全局间隔。若配置为 0，表示不额外等待（立即输入），仍受设备实际响应影响；T1 需验证 0 是否可靠。

### 9.5 字符查找规则

**【已确定设计】**

1. 转换后的关键词按 Kotlin `Char` 逐个拆分（BMP；代理对作为两个 Char，v1 不支持 emoji 键）。
2. 先按原字符精确查 `keys`；找到即用。
3. 未找到且字符是 ASCII 字母 `A-Z`/`a-z` → 尝试相反大小写；找到即用。
4. 仍未找到 → `SEARCH_KEYBOARD_KEY_MISSING`，带字符与下标；立即停止本次搜索。
5. 预检阶段完成全部字符查找；任一缺失则**不执行任何点击**，不产生半截关键词。
6. 不跳过缺失字符、不用空格/占位符替代、不猜坐标、不尝试其他键盘布局、不切换 T9/26 键。
7. 同一字符在档案中只允许一个坐标；重复键由严格 JSON 重复键检查拒绝。
8. 大小写回退只影响“找键”，不改变实际要发送的转换后关键词；GENERAL/Intent/DeepLink 不受影响。
9. **【待真机确认】** 若档案只有小写键而关键词含大写（如 `PINYIN_INITIALS` 的 `XYJ`），回退点击小写键后应用实际输入是大写还是小写、搜索是否大小写不敏感，必须在 T1 实测。执行器不验证输入框文本；要求严格大写的应用应在档案中提供对应大写键，或改用 `PINYIN_FULL`/`ORIGINAL`。

### 9.6 输入执行与失败

**【已确定设计】**

- 逐字符顺序点击；每个字符之间按全局间隔等待；不得并行、不得乱序。
- 点击用既有 `MacroAction.Tap` → `MacroActionExecutor`，不新增底层点击实现。
- 缺键、档案缺失、档案无效、包名不匹配、提交按钮缺失：均在点击前失败，返回明确错误。
- 任一 Tap 明确失败：停止，不继续后续字符；返回 `SEARCH_KEY_TAP_FAILED`，details 含 `charIndex/char/keyX/keyY/underlyingError`。
- 不自动重试可能造成重复输入的按键；不自动退格/清空（会引入额外动作和状态风险）。
- 不验证输入框文本是否出现、不验证键盘是否展开、不验证搜索是否提交；成功仅表示点击序列已按顺序发出且底层无明确错误。
- 若执行中用户取消/整体超时：已发出的点击可能已造成部分输入；结果按 `CANCELLED`/`TIMEOUT` 报告，并在 details 标记 `partialInputPossible=true`；不自动清理。

### 9.7 第一版明确不支持

- T9 九宫格多击、候选词选择、预测输入、拼音候选列表。
- 26 键中的中文 IME 候选选择、删除键、清空键、空格键、标点/符号键。
- 键盘布局自动识别、OCR/截图估算、按图片估算坐标。
- 多键盘档案自动回退、按键坐标自动纠错、输入过程自动重试。
- 手机伴侣键盘坐标采集工具/Skill。
- 在不同分辨率/方向下自动重排键盘。
- 输入后验证文本/结果。

> 第一版 `VIRTUAL_KEYBOARD` 的可靠适用范围是：应用搜索页有固定 26 键（或直接字符键）布局，且目标关键词只含 `[A-Za-z0-9]`。T9 应用不满足此条件时，应明确报告不支持，而不是猜测。

### 9.8 键盘坐标采集流程（人工，非 E1 工具）

**【设计判断】** 后续 E4/E6 可复用现有诊断/远程采集能力，但 E1 不实现新工具：

1. 在 T1 打开目标应用搜索页，呼出目标键盘。
2. 用现有页面诊断/远程采集取得 `PageSnapshot`（若键盘节点有 `bounds`，优先用节点中心；键盘自绘无节点时记录不可用）。
3. 节点可用：记录每个字符键 `bounds` 中心，按当前屏幕宽高归一化。
4. 节点不可用：人工在 T1 上逐键点击并用坐标证据记录中心（截图 + 分辨率 + 点击结果），由 AI 辅助填写 JSON；不得根据图片目测估算。
5. 至少验证：入口点击、切换键、每个字符键、提交键；记录动作前后页面。
6. 采集结果写入 `键盘/<profileId>.json`，附 T1 证据；坐标未实测前标记 TODO，不得作为正式资产。

---

## 10. 错误处理、日志与结果语义

### 10.1 内部结果模型

**【设计判断】** Enhanced Search 内部返回 `SearchExecutionResult`，再映射到既有 `ExecutionResult`；不新造上游任务状态：

```kotlin
data class SearchExecutionResult(
    val success: Boolean,
    val errorCode: String? = null,
    val message: String,
    val method: String? = null,
    val targetPackage: String? = null,
    val queryFormat: String? = null,
    val originalQuery: String = "",
    val convertedQuery: String? = null,
    val stepCount: Int = 0,
    val executedStepCount: Int? = null,
    val details: Map<String, String> = emptyMap()
)
```

- 成功映射 `ExecutionResult.success`，details 固定：
  - `searchStage="done"`
  - `searchMethod`
  - `searchQueryFormat`
  - `searchOriginalQuery`
  - `searchConvertedQuery`
  - `searchStepCount`
  - `searchSubmitted`（是否发出提交动作）
  - `goalVerified="false"`
  - `searchResultVerified="false"`
- 失败映射 `ExecutionResult.failure`，details：
  - `searchStage`（`config/page/convert/entry/input/submit/launch/root` 之一）
  - `searchError`（具体码）
  - `searchMethod`/`targetPackage`（已知时）
  - 底层 `macroError`/`rootExitCode`/`exceptionType` 等
- 不改变 `ExecutionStatus` 10 态语义；`CANCELLED`/`TIMEOUT` 继续由 Dispatcher 任务状态表达。

### 10.2 搜索错误码

| 分类 | 错误码 | 含义 |
|---|---|---|
| 配置 | `SEARCH_CONFIG_MISSING` | 目标包无页面配置/无 Search Helper，但要求专用搜索 |
| 配置 | `SEARCH_CONFIG_INVALID` | Search Helper 结构无效；details 带 Validator 原因码 |
| 配置 | `SEARCH_CONFIG_CONFLICT` | 同包多个页面声明 Search Helper |
| 配置 | `SEARCH_METHOD_UNSUPPORTED` | method 不在四值 |
| 配置 | `SEARCH_QUERY_FORMAT_UNSUPPORTED` | queryFormat 不在三值 |
| 目标 | `SEARCH_TARGET_PACKAGE_UNRESOLVED` | 无显式 targetPackage，且无可用当前页面包名 |
| 目标 | `SEARCH_TARGET_NOT_INSTALLED` | 目标包未安装 |
| 页面 | `SEARCH_PAGE_SNAPSHOT_UNAVAILABLE` | 页面方式需要快照，但快照不可用/包名缺失/不稳定/识别错误 |
| 页面 | `SEARCH_PAGE_NOT_MATCHED` | 页面方式零命中 |
| 页面 | `SEARCH_PAGE_CONFLICT` | 页面方式多页命中 |
| 页面 | `SEARCH_PAGE_MISMATCH` | 唯一命中页不是声明 Search Helper 的页 |
| 页面 | `SEARCH_TARGET_NOT_FOREGROUND` | 页面方式目标包不是当前前台包 |
| 关键词 | `SEARCH_KEYWORD_EMPTY` | 原始/转换后为空或全空白 |
| 关键词 | `SEARCH_KEYWORD_INVALID` | 控制字符或其他非法输入 |
| 关键词 | `SEARCH_KEYWORD_TOO_LONG` | 转换后超长（统一 128；VK 32） |
| 关键词 | `SEARCH_PINYIN_CONVERSION_FAILED` | pinyin4j 对某汉字无音节 |
| 入口 | `SEARCH_ENTRY_TAP_FAILED` | GENERAL/VK 点击 entry 明确失败 |
| 输入 | `SEARCH_SET_TEXT_FAILED` | SetText 明确失败（底层 `TEXT_INPUT_FAILED` 等） |
| 提交 | `SEARCH_SUBMIT_FAILED` | ENTER/提交按钮点击失败 |
| 键盘 | `SEARCH_KEYBOARD_PROFILE_NOT_FOUND` | 档案不存在 |
| 键盘 | `SEARCH_KEYBOARD_PROFILE_INVALID` | 档案 JSON/Schema 无效 |
| 键盘 | `SEARCH_KEYBOARD_PROFILE_PACKAGE_MISMATCH` | 档案包名 ≠ 目标包 |
| 键盘 | `SEARCH_KEYBOARD_KEY_MISSING` | 转换后关键词含档案没有的字符 |
| 键盘 | `SEARCH_KEYBOARD_SUBMIT_KEY_MISSING` | `submit=true` 但档案无 `submitButton` |
| 键盘 | `SEARCH_KEY_TAP_FAILED` | 逐字符点击中某一步明确失败 |
| 键盘 | `SEARCH_DISPLAY_METRICS_UNAVAILABLE` | 无法取得实际显示宽高 |
| Intent | `SEARCH_COMPONENT_INVALID` | 组件名非法 |
| Intent | `SEARCH_COMPONENT_OUTSIDE_PACKAGE` | 组件不属于目标包 |
| Intent | `SEARCH_EXTRA_INVALID` | extras 结构非法 |
| Intent | `SEARCH_EXTRA_KEY_INVALID` | key 非法 |
| Intent | `SEARCH_EXTRA_DUPLICATE_KEY` | key 重复 |
| Intent | `SEARCH_EXTRA_TYPE_CONVERSION_FAILED` | 类型转换失败 |
| Intent | `SEARCH_PLACEHOLDER_TYPE_INVALID` | 非 string 含占位符 |
| Intent | `SEARCH_INTENT_KEYWORD_EXTRA_MISSING` | 无关键词 Extra |
| Intent | `SEARCH_INTENT_LAUNCH_FAILED` | 启动请求明确失败 |
| DeepLink | `SEARCH_DEEP_LINK_URI_INVALID` | URI 模板/最终 URI 非法 |
| Root | `SEARCH_ROOT_UNAVAILABLE` | Root 不可用/未知 |
| Root | `SEARCH_ROOT_PERMISSION_DENIED` | Root 授权拒绝 |
| Root | `SEARCH_ROOT_COMMAND_NOT_FOUND` | runcon/am 不存在 |
| Root | `SEARCH_ROOT_SELINUX_DENIED` | SELinux/AVC 拒绝 |
| Root | `SEARCH_ROOT_TIMEOUT` | Root 命令超时 |
| Root | `SEARCH_ROOT_COMMAND_FAILED` | Root 命令非 0/输出错误/退出码未知 |
| 上限 | `SEARCH_ACTION_LIMIT_EXCEEDED` | 搜索步骤数超限 |
| 通用 | `SEARCH_EXECUTION_ERROR` | 未归类异常（不得吞掉取消） |

### 10.3 执行完成 vs 搜索成功

**【已确定设计】** 必须始终区分：

| 概念 | 含义 | 本模块是否判断 |
|---|---|---|
| 搜索动作已执行 | Tap/SetText/按键/Intent 启动请求已按配置顺序完成，底层无明确错误 | 是 |
| 搜索已提交 | 按要求发出了 ENTER 或点击了提交按钮；应用是否接受未知 | 只记录“已发送” |
| 搜索结果已出现 | 页面出现结果列表/详情 | **否** |
| 找到目标影片 | 搜索结果含用户想要的影片 | **否** |
| 已进入播放页/正在播放 | 后续业务流程 | **否** |

- 成功消息必须带 `goal not verified` / `search result not verified` 语义；details 固定 `goalVerified=false`、`searchResultVerified=false`。
- 不得把 `EXECUTED` 或 `success=true` 解释为“搜索成功”“已找到”“已播放”。
- 不检查结果页、不重试、不等待页面条件；`submit=true` 也只表示提交动作已发出。
- T1 测试中可以人工观察结果页作为业务证据，但不得写成执行器自动判定成功；不得把人工观察接入生产逻辑。

### 10.4 日志

**【设计判断】** 沿用项目现有 `android.util.Log` 风格，不新增日志框架。搜索模块使用固定 TAG（如 `EnhancedSearch`），事件以 key=value 输出。`AGENTS.md` 要求的字段：

| 字段 | 内容 |
|---|---|
| time | 日志时间（Logcat 自带；结构化行可带） |
| eventId | `TvCommand.eventId` |
| taskId | 上游任务 ID；当前 `TvCommand` 无 taskId，E2 不得伪造；能拿到则记录，拿不到记录 `taskId=unavailable` 并保留 commandId |
| commandId | `TvCommand.commandId`（补充关联） |
| module | 固定 `enhanced_search` |
| stage | `resolve_config` / `page_match` / `convert_query` / `entry` / `input` / `submit` / `launch_intent` / `root_exec` / `done` |
| event | `search_start` / `search_config_resolved` / `search_page_matched` / `search_keyword_converted` / `search_action_started` / `search_action_finished` / `search_done` / `search_failed` |
| durationMs | 单调时钟差值；总耗时与单步耗时 |
| resultCode | 成功 `EXECUTED`；失败用 10.2 错误码或底层错误码 |

必记业务字段：

- `targetPackage`
- `method`
- `queryFormat`
- `originalQuery`
- `convertedQuery`
- 当前执行步骤（`stepIndex/stepName`）
- 执行耗时
- 失败原因（`searchError` + `message`）

**隐私约束（继承 AGENTS.md）**：

- 只记录 M4 `SearchMedia.query`，不记录完整语音文本、ASR 原始 transcript、Token、Cookie、Authorization、配对 Token、Root 授权凭据、SuperSU 提示内容。
- `originalQuery`/`convertedQuery` 做长度上限（如 128）与 ISO 控制字符清洗/转义；不换行输出，防止日志注入。
- 日志不写入完整 Extra 值集合、不写入完整 URI（可能含其他参数）；只写 `extraCount`、key、type、`uriScheme`、`uriLength`。
- 不长期保存搜索词到文件/诊断包；Logcat 本地诊断用途，发布前按项目隐私要求审查。
- 失败日志不打印 Root 命令全文；只打印固定程序、component、退出码、stderr 摘要（≤200 字符）。

---

## 11. 与 M4、M5-A～M5-D 的接口及依赖关系

### 11.1 M4（Intent Parser）

- **【已确定设计】** 不修改 `IntentParser`、`DefaultIntentParser`、`VoiceIntent`、`ParseResult`、`ParserContext`、`AppRegistry`、`PinyinMatcher` 现有行为。
- 只消费 `TvAction.SearchMedia(query, targetPackage)`；不新增 `ClickTarget`/`SelectIndexedItem`，不改搜索意图。
- 复用 `pinyin4j` 依赖与 `PinyinMatcher.syllables()` 汉字音节能力；搜索关键词转换器放在 Enhanced Search，不放进 M4。
- **【源码事实】** `PinyinMatcher` 的现有方法会被 M4 单元测试约束；E3 不修改其签名/行为，避免 M4 回归。
- **【待确认】** M4 `AppRegistry` 未包含 `com.gitvdemo.video`（银河奇异果），显式 target 搜索能否解析出正确包名需 E2/E6 调查；E1 不改 M4。

### 11.2 M5-A（页面观察）

- 复用 `PageObserver.observe()` 与 `PageSnapshot`；不新增观察方式，不使用 uiautomator dump/OCR。
- 每次 `SearchMedia` 的页面方式只观察一次；非页面方式在显式 targetPackage 非空时不观察。
- 快照 `activity` 可能为 null：Search 配置不得强制依赖 Activity；页面识别使用既有 `containsAny/containsAll/notContainsAny/nodeConditions`。
- 快照的 `nodes/bounds` 可用于后续键盘坐标采集，但 E1 不实现采集工具；运行时 VK 不根据节点动态找键，只用档案坐标。
- 页面变化/键盘弹出不触发重新观察；Enhanced Search 不是事件驱动编号能力。

### 11.3 M5-B（Schema / Loader / Validator / PageMatcher）

- **【已确定设计】** `helpers.search` 是 Schema v1 的扩展子 Schema；E2 在 `PageConfigWhitelists.REGISTERED_HELPER_SCHEMAS` 注册 `search`，并在 `PageConfigValidator` 增加 Search 校验。
- 不修改 `schemaVersion` 根值、`page`/`recognition`/`macros` 语义、Loader 选源/原子发布语义、PageMatcher 匹配算法。
- 新增包级校验：同包最多一个 Search Helper；多个 → `CONFIG_INVALID` + `SEARCH_HELPER_CONFLICT`。该检查在完整候选集合构造后、发布前执行；失败保留旧完整副本，不影响其他包。
- 不新增正式资产；E1 只给合成示例。
- `PageConfigDocument.helpers` 仍保留 JSON AST；E2 新增 `SearchConfigParser` 将已验证的 `helpers.search` AST 映射为类型化 `SearchHelperConfig`，不改变通用页面身份模型。
- 错误报告沿用 `PageConfigIssue`（causeCode/packageName/source/file/path/message）。E2 建议新增的原因码：
  - `UNSUPPORTED_SEARCH_METHOD`
  - `UNSUPPORTED_SEARCH_QUERY_FORMAT`
  - `SEARCH_HELPER_CONFLICT`
  - `INVALID_SEARCH_INTENT`
  - `INVALID_SEARCH_DEEP_LINK`
  - `INVALID_KEYBOARD_PROFILE_REFERENCE`
  > 以上为 E2 建议；若评审认为可用 `INVALID_KEYWORD`/`UNKNOWN_FIELD` 表达，则减少新增，但不得用泛化错误掩盖失败阶段。

### 11.4 M5-C（HelperResolver / MacroBuilder）

- **【已确定设计】** 不重构 `HelperResolver`；不把搜索执行塞入 `HelperResolver`。它仍只做辅助对象提取。
- **【已确定设计】** 不重构 `MacroBuilder`；不把拼音、Intent 搜索、键盘坐标映射塞入 `MacroBuilder`。
- **【源码事实】** 当前 `MacroBuilder` 对非空 Search Helper 直接 `SEARCH_HELPER_UNSUPPORTED` 失败。E2 需要在该分支**之前**接入 Enhanced Search 路由，使声明了 Search Helper 的包走新模块；未声明 Search Helper 的包保持既有 `genericSearch` 路径。
- **【设计判断】** 这是 E2 的最小集成改动：`MacroTvCommandExecutor` 先判断是否存在专用 Search 配置；存在则调用 Enhanced Search，不存在则继续现有 `MacroBuilder`。`MacroBuilder` 的通用搜索规则、`SetText` 完整文本、默认无 Enter 行为不变。
- `MacroBuildContext` 不改；搜索模块自己接收 `LoadedPageConfig`/`PackagePageConfig`，不从 `MacroBuildContext` 硬塞新字段。

**【设计判断】E2 建议集成顺序（保证最多一次观察、一次匹配）：**

```text
1. targetPackage = action.targetPackage
2. 若 targetPackage == null：
     snapshot = pageObserver.observe() 一次
     targetPackage = snapshot.packageName（缺失 -> SEARCH_TARGET_PACKAGE_UNRESOLVED）
   否则：
     snapshot = null（暂不观察）
3. loadResult = pageConfigLoader.reloadPackage(targetPackage)
   packageConfig = pageConfigLoader.snapshot().packageConfig(targetPackage)
4. resolution = SearchConfigResolver.locate(packageConfig)
5. resolution == Missing：
     - action.targetPackage == null -> 用同一 snapshot 走既有 MacroBuilder 通用搜索
     - action.targetPackage != null -> SEARCH_CONFIG_MISSING
   resolution == Conflict/Invalid -> 失败，不回退
6. resolution.method 为非页面方式（EXPLICIT_INTENT/DEEP_LINK）：
     - 不需要 snapshot，不调用 PageMatcher
     - coordinator 执行
7. resolution.method 为页面方式（GENERAL/VIRTUAL_KEYBOARD）：
     - snapshot 仍为 null -> pageObserver.observe() 一次
     - 要求 snapshot.packageName == targetPackage，否则 SEARCH_TARGET_NOT_FOREGROUND
     - PageMatcher 只调用一次；唯一命中页必须是声明 Search Helper 的页
     - 不满足 -> 明确失败，不回退通用
8. coordinator 执行；执行后不再观察/匹配/构建
```

> `targetPackage == null` 时必须观察一次才能知道当前应用；`targetPackage != null` 的 Intent/DeepLink 方式可以完全不观察。这是“不要求先识别当前页面”的实现口径，不表示所有方式都绝对零观察。

### 11.5 M5-D（MacroExecutor / MacroActionExecutor）

- **【已确定设计】** 不修改 `DefaultMacroExecutor` 的全局间隔、失败即停、取消/超时语义。
- **【已确定设计】** 不修改 `AndroidMacroActionExecutor` 的 Tap/SetText/PressKey/Back/Home/音量/LaunchApp 路由；不把拼音/Intent/键盘映射塞入其中。
- GENERAL/VK 复用单动作端口执行 `MacroAction.Tap`/`SetText`/`PressKey`；不新增 `MacroAction` 类型。
- **【设计判断】** 直接用 `MacroExecutor` 执行 VK 宏不可行：
  - `MacroValidator` 最大 20 步，而 32 字符 + 入口 + 切换 + 提交会超过；
  - `DefaultMacroExecutor` 只有统一动作间间隔，无法表达“切换键后使用档案 `switchWaitMs`”；
  - 没有 `Delay` 动作，且 E1 不授权新增动作类型。
  因此新增 `SearchActionRunner` 只做搜索序列调度，复用同一 `MacroActionExecutor` 端口和同一全局配置源；不替换 `DefaultMacroExecutor`，不改变既有宏路径。
- **【已确定设计】** 不影响已验收 Root 按键、音量、返回、桌面：搜索模块不修改 `AndroidMacroKeyController`、`SuMacroRootKeyInjector`、`AndroidMediaVolumeController`、`MacroHomeLauncher`、`HomeIntentSpec`，只新增 Root 搜索启动消费者。
- **【待确认】** `SearchActionRunner` 是否可抽取 `DefaultMacroExecutor` 的公共小函数复用；E2 若做必须保持既有行为与测试不变，E1 不要求。

### 11.6 依赖方向

```text
app/AppContainer
  ├─ PageConfigLoader / PageMatcher / HelperResolver（既有）
  ├─ MacroActionExecutor（既有）
  ├─ RootShellGateway（既有）
  ├─ EnhancedSearchCoordinator（新）
  │    ├─ SearchConfigResolver
  │    ├─ SearchKeywordConverter
  │    ├─ GeneralSearchExecutor
  │    ├─ ExplicitIntentSearchExecutor
  │    ├─ DeepLinkSearchExecutor
  │    ├─ VirtualKeyboardSearchExecutor
  │    ├─ SearchActionRunner → MacroActionExecutor
  │    └─ SearchLaunchChannel → App / Root launcher
  └─ MacroTvCommandExecutor（既有，新增 Search 分支编排）
```

- 新模块只依赖既有接口；不让既有模块依赖新模块（`AppContainer` 装配除外）。
- 不引入 DI 框架；构造函数注入。
- 不在 Search 模块直接读文件；配置由 Loader/Store 提供。
- 不在 Search 模块直接操作 `AccessibilityNodeInfo`；只通过既有单动作端口。

---

## 12. API 24/25 兼容性要求

| 能力 | API | 处理 |
|---|---|---|
| `AccessibilityService.dispatchGesture` / `GestureDescription` | 24 | 既有 D3 路径；`minSdk=24` 满足；不新增更高 API |
| `AccessibilityNodeInfo.ACTION_SET_TEXT` | 21 | 既有 SetText；不新增 |
| `performGlobalAction` | 16 | 既有 Back/Home；不新增 |
| `Intent.putExtra(String, String/Int/Long/Boolean/Float)` | 1 | 可使用；无分支 |
| `Intent.ACTION_VIEW` / `Uri.parse` / `Uri.encode` | 1 | 可使用；无分支 |
| `ComponentName(String,String)` | 1 | 可使用 |
| `Context.startActivity` + `FLAG_ACTIVITY_NEW_TASK` | 1 | 可使用；Application Context 必须加 NEW_TASK |
| `PackageManager.getLaunchIntentForPackage` / `getLeanbackLaunchIntentForPackage` | 1 / 21 | 既有 LaunchApp；搜索不依赖 |
| `ProcessBuilder` | 1 | 既有 Root；搜索复用 |
| `Process.waitFor(timeout)` / `destroyForcibly()` | 26 / 26 | **禁止使用**；既有 gateway 已用轮询 `exitValue()` + `destroy()` 兼容 API 24/25 |
| `WindowManager.defaultDisplay.getRealMetrics` | 17 | 若用于显示宽高，API 24/25 可用；不使用 API 30+ `WindowMetrics` |
| `Char.isISOControl()` | Kotlin 标准库 | 可用 |
| `String.lowercaseChar()` / `uppercaseChar()` | Kotlin 标准库 | 可用；不依赖 Android |
| `pinyin4j` 纯 Java | Java 6+ | T1 API 25 可用；无 Android 依赖 |

- **【已确定设计】** 不抬高 `minSdk`；不为搜索引入 API 26+ 接口。
- 若 E2/E4 需要 `DisplayMetrics`，优先 `resources.displayMetrics` 或 API 17 的 `Display.getRealMetrics`；不得使用 API 30 的 `WindowMetrics` 作为唯一路径。
- Android 10+ 后台启动 Activity 限制不影响 T1 API 25 目标，但**不得声称新系统已兼容**；若未来支持更高版本，需单独评审。
- Android 11+ 包可见性不影响 T1；显式组件启动在 T1 验证；更高版本需 `<queries>`/可见性评审，E1 不新增权限。
- **【源码事实】** `AndroidManifest.xml` 当前无搜索所需新权限；E1 设计不新增权限、不新增 `queries`、不新增 `exported` 组件。
- 所有 IO/等待在协程工作线程；`delay()` 可取消；Root 进程轮询在 `Dispatchers.IO`。

---

## 13. 测试与 T1 真机验证计划

### 13.1 验证层级（不得混报）

| 层级 | 本轮 E1 | E2+ 目标 |
|---|---|---|
| 文档审查 | 本文件 + 源码核对 | 设计评审 |
| 单元测试（JVM） | **未运行**（本轮无代码） | 配置校验、转换、路由、错误映射、argv 构造、假通道 |
| 配置链路测试 | 未运行 | 真实 Loader/Validator/PageMatcher/HelperResolver + 测试夹具 |
| 模拟器 | 未运行 | 可选，不等同真机 |
| 局域网联调 | 未运行 | 非搜索范围 |
| T1 真机 | **未验证** | E2 Intent/DeepLink；E4 键盘；E6/E7 业务 |

### 13.2 单元测试计划

**配置与校验**

1. 四种 method 的最小合法 Search Helper 通过。
2. 缺失 `method`、非法 `method`、`ROOT` 作为 method → 拒绝。
3. 缺失 `queryFormat` → 默认 ORIGINAL；非法值 → 拒绝。
4. GENERAL 缺 `entry` → 拒绝；entry 非 object/非 number/越界/NaN/Infinity → 拒绝。
5. VK 缺 `entry`/`keyboardProfile` → 拒绝；profile ID 非法 → 拒绝。
6. EXPLICIT_INTENT 缺 `intent`/`component` → 拒绝；component 不以目标包开头 → 拒绝；component 含 `/`、空白、控制字符 → 拒绝。
7. extras 非数组、超 16、项非对象、key 非法/重复、type 非法、value 非字符串 → 拒绝。
8. 非 string extra 含 `{keyword}` → 拒绝；extras 无任何含 `{keyword}` 的 string → 拒绝。
9. int/long 越界、小数、科学计数法、空白 → 转换失败；boolean `True`/`1` → 失败；float `NaN`/`Infinity` → 失败。
10. DeepLink 缺 `{keyword}`/无 scheme/超 2048/空白/控制字符 → 拒绝；packageName 非法 → 拒绝。
11. 未知字段在各层拒绝；重复键由 StrictJsonParser 拒绝；`schemaVersion` 非整数 1 拒绝。
12. 同包多页声明 Search Helper → Loader 包级 `CONFIG_INVALID` + `SEARCH_HELPER_CONFLICT`；旧副本保留；其他包不受影响。
13. 同包单页 Search Helper + 其他页普通 Helper → 合法。
14. 用户 Search 配置覆盖默认同页；用户配置损坏不回退默认；旧副本保留。
15. 无 Search Helper 的包保持合法，通用路径不变。

**页面/路由**

16. GENERAL：快照包名 = 目标包，唯一命中声明页 → 执行。
17. GENERAL：快照包名 ≠ 目标包 → `SEARCH_TARGET_NOT_FOREGROUND`，不点击。
18. GENERAL：目标包页面未命中/冲突/快照不可用 → 对应失败，不回退通用。
19. GENERAL：唯一命中其他页 → `SEARCH_PAGE_MISMATCH`，不点击。
20. EXPLICIT_INTENT/DEEP_LINK：targetPackage 非空且当前页不同 → 不观察/不页面匹配，仍可执行。
21. EXPLICIT_INTENT/DEEP_LINK：targetPackage 为空，当前快照可用 → 用当前包配置执行。
22. EXPLICIT_INTENT/DEEP_LINK：无 targetPackage 且快照不可用 → `SEARCH_TARGET_PACKAGE_UNRESOLVED`。
23. 无 Search Helper 且 targetPackage 为空 → 既有通用路径；targetPackage 非空 → `SEARCH_CONFIG_MISSING`，不搜索当前页。
24. 配置存在但无效 → 失败，不回退通用。
25. 专用方式执行失败 → 失败，不回退通用/其他 method/其他通道。

**关键词**

26. ORIGINAL 原样（含大小写/标点/空格），不 trim。
27. PINYIN_FULL/PINYIN_INITIALS 的 6.3 示例逐项断言。
28. 多音字与 M4 `syllables` 首读音一致；`ü → v`。
29. 非汉字保留；控制字符拒绝；空/空白拒绝；超长拒绝。
30. VK 转换后 >32 拒绝，零点击。
31. 转换失败不自动改用 ORIGINAL。

**GENERAL / VK 动作序列**

32. GENERAL compose：entry Tap → SetText；submit=false 无 Enter；submit=true 末尾 Enter。
33. 任一步失败停止，后续不执行；不重试。
34. 动作间使用全局间隔；执行开始只读取一次配置。
35. VK 预检：缺键 → 零动作；缺 submitButton + submit=true → 零动作；profile 包名不匹配 → 零动作。
36. VK compose：entry → switch（若配置）→ switchWait → 逐字符 → submit（若配置）；顺序/坐标正确。
37. VK 大小写回退：keys 有 `a` 时 `A` 可找到；有 `A` 时 `a` 可找到；两者都有时精确优先。
38. VK 缺键字符下标正确；`*`/空格/中文标点按缺键失败（v1）。
39. VK 点击失败停止，`partialInputPossible=true`；不重试、不退格。
40. 取消在等待/点击中透传；不把取消报成成功。
41. 动作数上限（40）超限失败，不部分执行。
42. 成功 details 固定 `goalVerified=false`、`searchResultVerified=false`。

**Intent / DeepLink / Root**

43. APP 显式 Intent：ComponentName、Extras 类型/值、NEW_TASK、setPackage 行为断言（fake context）。
44. DeepLink：`{keyword}` 全部替换；中文/空格/`&`/`=`/`?`/`#` 编码断言；不二次编码；最终 URI scheme。
45. APP 失败异常映射：ActivityNotFound/Security/其他 → 明确码；不调用 Root。
46. Root argv 精确断言（component/extras/uri/package）；无 JSON 选项/任意命令。
47. Root 失败映射：su 不存在/拒绝/未知、am 不存在、runcon 拒绝、AVC、超时、非 0、无退出码标记、输出 Error/Exception。
48. Root 输出 Warning（top-most）→ 启动请求接受。
49. 注入用例：关键词含 `"; rm -rf /"`、`$(reboot)`、反引号、换行、单双引号、`--ez`、`;`、`|`、`&&`；断言 gateway 命令只有固定 `am start` 与一个退出码标记，argv 中关键词仍是单元素 value。
50. 通道固定：APP 失败不尝试 ROOT；ROOT 失败不尝试 APP；EXPLICIT 失败不尝试 DEEP_LINK。
51. 现有 Root 按键、音量、Back/Home 回归测试保持通过（E2 全量）。

**日志**

52. 必记字段存在：package/method/format/original/converted/step/duration/result。
53. 不打印 Token/Authorization/Cookie/配对 Token/Root 凭据/完整 ASR 文本。
54. 控制字符/换行被清洗，不产生日志注入。
55. 失败 details 不包含完整 URI/Extra 值集合。

### 13.3 T1 真机验证计划（E2 起）

**E2：Schema + GENERAL + EXPLICIT_INTENT + DEEP_LINK（建议）**

1. 安装 debug APK，启用无障碍；确认 `AccessibilityService` 已连接。
2. 用合成测试包/真实应用验证 GENERAL：页面唯一命中、Tap entry、SetText、submit=false/true。
3. 验证 EXPLICIT_INTENT APP：真实搜索 Activity + string extra；确认启动请求接受；**人工观察**是否进入搜索页；不把观察写成自动成功。
4. 验证 EXPLICIT_INTENT ROOT：`su -c "runcon u:r:shell:s0 am start ..."` 实测；确认 uid=0/域、退出码、输出；不改 SELinux。
5. 验证 DEEP_LINK：`ACTION_VIEW` + package；确认 URI 编码；启动失败/无处理应用的错误。
6. 验证失败路径：无配置、配置无效、多页冲突、页面不匹配、目标包非前台、组件不存在、未导出、Extra 类型不支持。
7. 记录：任务 JSON、日志、页面快照/截图、Root 输出；证据归档 `docs/evidence/m5-e/`（E2 新建时）。
8. 全量 `:tv:testDebugUnitTest`、`:tv:assembleDebug`、`:tv:lintDebug`；`:mobile` 未改则不运行并说明。

**E4：VIRTUAL_KEYBOARD**

1. 在 T1 上采集键盘档案：入口/切换/字符/提交坐标；记录分辨率与采集证据。
2. 用单字符测试逐个按键，确认点击命中；再测多字符顺序与全局间隔。
3. 验证 `switchWaitMs` 覆盖全局间隔：切换后立即输入是否丢键；不同取值对比。
4. 验证缺键预检零点击、点击失败停止、取消/超时部分输入标记。
5. 验证 32 字符上限与 15s 整体超时冲突；记录建议上限。
6. 用真实应用（银河奇异果优先）验证“输入动作完成”与“结果页出现”分开记录；不把结果页出现写成执行器自动验证。
7. 证据：键盘截图、坐标表、每次点击日志、结果页人工记录。

**E6/E7：业务验收**

- 按 [M5-E_Plan.md](M5-E_Plan.md) 的 E6/E7 流程执行；Enhanced Search 只负责搜索段，选片/选集/播放属 Targets/Player。
- 真实应用配置必须逐项 T1 采集；未采集的坐标/Activity/Extra 标 TODO，不得填入猜测值。
- 验收区分：搜索动作执行完成、人工观察到结果页、目标影片正确、播放状态正确。

### 13.4 E1 本轮验证

- **【已执行】** 阅读源码与文档、核对文件路径/字段/行为。
- **【未执行】** 未运行 Gradle 构建、单元测试、lint；未连接 T1；未修改生产代码。
- 因此本轮不能声称任何 E2+ 行为通过测试或真机验证。

---

## 14. E2～E7 阶段实施边界

> 以下为 E1 设计建议，具体任务书由项目负责人确认；E1 不实施任何一条。

| 阶段 | 范围 | 明确不做 | 前置/验收 |
|---|---|---|---|
| E2 | ① Schema v1 注册 `helpers.search` 子 Schema 与严格校验；② 包级唯一 Search Helper 检查；③ `SearchConfigResolver`/`EnhancedSearchCoordinator` 骨架；④ `GENERAL`；⑤ `EXPLICIT_INTENT` APP/ROOT；⑥ `DEEP_LINK` APP/ROOT（建议并入，若任务书拆分可后移）；⑦ 接入 `MacroTvCommandExecutor`，保持无 Helper 时通用路径不变；⑧ JVM 测试；⑨ T1 启动/失败路径验证 | 不做 VK；不做拼音库新增；不改 M4/M5-A/B/C/D 语义；不做结果识别/选片/播放；不做正式多应用资产 | 依赖 M5-D；Schema 注册与 C3 路由评审通过；`:tv` 全量回归；T1 Intent/DeepLink 证据 |
| E3 | ① `SearchKeywordConverter`；② ORIGINAL/PINYIN_INITIALS/PINYIN_FULL；③ 复用 `PinyinMatcher.syllables`；④ 长度/控制字符/转换失败；⑤ 与 E2/GENERAL/Intent/DeepLink 集成；⑥ 测试词表 | 不引入第二套拼音库；不改 `PinyinMatcher` 现有行为；不做多音字消歧/候选/纠错；不做 VK 键位 | E2 配置模型稳定；M4 `PinyinMatcherTest` 全量通过；新增转换测试 |
| E4 | ① 键盘档案 Store/Validator；② 默认 assets + 用户 filesDir 覆盖；③ 坐标换算与显示尺寸端口；④ `VIRTUAL_KEYBOARD` 预检/逐字符 Tap/提交；⑤ `switchWaitMs`；⑥ JVM 测试 | 不做 T9 多击/候选/预测；不做删除/清空/空格/标点键；不做键盘采集工具/Skill；不做自动布局识别/OCR；不做输入后验证；不做多档案回退 | E2/E3 完成；T1 键盘坐标实采；缺键/失败/取消测试；`:tv` 全量 |
| E5 | ① 正式 Search 资产组织与校验；② 应用专用 Targets/Player 配置接入（按 M5-E 计划）；③ 资产加载/覆盖/诊断；④ 单应用配置评审 | 不把应用规则写进 Kotlin；不引入脚本/循环/优先级；不做结果识别自动判定 | E2/E4 稳定；Schema/Validator 评审；T1 配置采集 |
| E6 | 银河奇异果完整业务流程：启动 → 识别 → 搜索 → 结果 → 选片 → 详情 → 选集 → 播放 → 实际播放验证 | 不修改通用引擎迎合单应用；不把 EXECUTED 当业务成功；不做 OCR | E5 + M5-G（编号选择）；T1 真实证据 |
| E7 | 央视频搜索验证与跨应用复用；M5-E 最终验收 | 不强制央视选片/播放完整流程；不为央视改通用执行器；不做未证实能力宣称 | E6；T1 真实证据；架构/质量验收 |

补充边界：

- E2 的 `DEEP_LINK` 可独立评审后并入；若任务书按 `M5-E_Plan.md` 只做 Intent/Activity，则 DeepLink 后移，但 Search Schema 字段仍保留（未实现字段必须被明确拒绝或标记未支持，不能静默忽略后声称支持）。
- E4 只支持直接字符键，不支持 T9 多击；`M5-E_Plan.md` 中 T9/QWERTY 是候选调查方向，E1 已收敛为 `VIRTUAL_KEYBOARD`。
- E5 才引入正式应用资产；E1/E2/E3/E4 的测试配置只放 `src/test/resources`，不得打包进 APK。
- E6/E7 的搜索结果识别、选片、选集、播放验证属于后续业务模块，不是 Enhanced Search 执行器职责；不得把人工验收写成执行器自动成功。

---

## 15. 尚未确认的问题与源码冲突

以下问题不影响 E1 文档成立，但会影响 E2+ 实施；必须先报告/确认，不得擅自改代码或改变已确定决策。

| 编号 | 问题 | 影响 | 当前处置 |
|---|---|---|---|
| E1-Q1 | 仓库没有 E0 应用搜索能力调查报告；银河奇异果/央视频的真实搜索 Activity、Extra、Deep Link、键盘布局未归档 | 无法写正式应用 Search 资产；无法声称真机可用 | 本文只用合成示例；E2/E6/E7 前补 T1 调查与证据 |
| E1-Q2 | 任务描述中的 `com.newtv.cboxtv.plugin.search.SearchActivity` 未在源码/证据中验证 | 不能直接作为正式 component | 仅作格式线索；T1 验证存在性/导出/Extra 后再写资产 |
| E1-Q3 | 当前生产 Root 路径是 `su -c "<quoted argv>"`，任务描述是 `su 0 runcon ... am start`；两者是否等价未验证 | Root Intent 通道能否按描述工作 | E2 复用现有 gateway，在 T1 对 `am start` 实测；差异先报告，不改现有 Root |
| E1-Q4 | Android 7.1 `am` 对 `--el`（long）、`--ef`（float）的支持未实测 | long/float Extra 可能不可用 | E2 T1 验证；不支持则明确拒绝，不降级成 string |
| E1-Q5 | GENERAL 点击 `entry` 后焦点/页面加载是否在全局间隔内就绪未验证 | 可能 SetText 失败或输入到错误控件 | T1 采集入口并验证；E1 不新增等待字段 |
| E1-Q6 | 虚拟键盘 `switchKey` 是否存在、键盘切换动画时长、提交按钮行为未采集 | VK 可能不可用或需更长等待 | E4 T1 采集；档案未实测不得作为正式资产 |
| E1-Q7 | 第一版 `keys` 只支持单字符 ASCII 字母/数字；空格/标点/中文 IME 候选未支持 | 含空格/标点的关键词在 VK 下失败 | 明确失败 `SEARCH_KEYBOARD_KEY_MISSING`；后续评审再扩展 |
| E1-Q8 | 同包“唯一 Search Helper”是 E1 设计判断，不是已冻结 Schema v1 核心字段 | 多入口应用可能不适合 | E2 评审确认；如不同意，改为按页面匹配后再选，但仍禁止自动回退 |
| E1-Q9 | 键盘档案逻辑根目录 `键盘/` 与独立 Store 尚未进入现有 Schema/目录规范 | E4 实施路径未定 | E2/E4 评审确认；确认前不创建正式目录 |
| E1-Q10 | `SearchActionRunner` 与 `DefaultMacroExecutor` 的调度职责有少量重叠 | 可能出现两套间隔实现漂移 | E2 复用同一 `MacroExecutionConfigSource` 和 `MacroActionExecutor`；不修改既有 executor；补一致性测试 |
| E1-Q11 | 当前 `PageSnapshot.activity` 恒 null；真实应用页面可能只能靠文字/节点区分 | 搜索页识别稳定性未知 | 配置不强制 Activity；T1 采集文字/节点；仍无解则记录缺口，不伪造 Activity |
| E1-Q12 | M4 `AppRegistry` 不含 `com.gitvdemo.video`，显式“银河奇异果搜索”可能无法得到正确 targetPackage | E6 显式目标搜索路径不确定 | E6 可用当前前台应用路径；不改 M4；需项目负责人决定是否另立 M4 注册表任务 |
| E1-Q13 | 关键词长度上限：M4 query ≤64，VK 转换后 ≤32，Intent/DeepLink ≤128；是否足够未真机验证 | 长片名可能被拒 | E2/E4 T1 校准；先安全失败，不截断执行 |
| E1-Q14 | DeepLink 省略 `packageName` 时的包限定 | 可能被其他应用接管 | 本文确定省略时使用目标应用包名并 setPackage；若 T1 证明必须不限定，另评审并记录 |
| E1-Q15 | 失败日志可能包含搜索词；隐私保留策略未定 | 用户内容进入 Logcat | 仅本地诊断、限长、不长期保存；发布前按隐私要求审查 |

### 15.1 与既有文档的差异说明

- `M5_Architecture.md` §4.6 的 `queryFormat: "pinyinInitials"`、`submitKey: "ENTER"` 是早期示意；E1 冻结为 `queryFormat: "PINYIN_INITIALS"` 与 `submit: boolean`（提交键固定 ENTER）。原因：与本文枚举/字段表保持一致，并避免提前开放任意按键映射。
- `M5-E_Plan.md` §3.1 的候选搜索方式包含 `INTENT/APP_SPECIFIC/SET_TEXT/T9_KEYBOARD/QWERTY_KEYBOARD`；E1 按项目负责人确定的四值 `GENERAL/EXPLICIT_INTENT/DEEP_LINK/VIRTUAL_KEYBOARD` 收敛。`M5-E_Plan.md` 仍是阶段目标/验收方向文档，不因 E1 改写；如两者冲突，以本文已确定设计为准，并回报项目负责人。
- 当前 `MacroBuilder` 对专用 Search Helper 的失败是 C3 冻结行为；E2 接入 Enhanced Search 不是修 C3 缺陷，而是新阶段路由。C3 的通用搜索行为、测试与结果语义不得改变。

---

## 16. E1 自检与结论

### 16.1 文档检查

| 检查项 | 结果 |
|---|---|
| 是否与真实源码一致 | 是；文件路径/字段/行为均按本次源码核对；未把计划写成已实现 |
| 是否与 M5-A～D 冲突 | 无设计冲突；E2 需在 `MacroTvCommandExecutor` 增加 Search 分支、在 Validator/Loader 注册 Search 子 Schema，这是阶段内最小扩展，不重构既有语义 |
| JSON 示例是否前后一致 | 是；统一 `method/queryFormat/execution/entry/submit/intent/extras/deepLink/keyboardProfile`；键盘档案统一 `switchKey/switchWaitMs/submitButton/keys` |
| 四种搜索方式是否都有完整流程 | 是；§5.2～§5.5；GENERAL/VK 有动作序列，Intent/DeepLink 有 APP/ROOT 分支 |
| Root 安全设计是否避免用户输入直接拼接命令 | 是；固定程序/操作/argv，关键词只作为已引用 value；不提供任意 Shell 字段；复用 gateway `shellQuote` |
| M4 拼音库调查是否有明确结论 | 是；§2.7/§6.4：`pinyin4j 2.5.1`，全拼可用，首字母无专用接口，非汉字会小写；选择复用依赖+新增薄转换器，不新增库、不改 M4 |
| 是否明确区分执行完成与搜索成功 | 是；§0/§5/§10.3/§13；成功 details 固定 `goalVerified=false`、`searchResultVerified=false` |
| 是否明确区分已验证/未验证 | 是；标签贯穿全文；§2.8/§13.4/§15 集中列出未验证项 |

### 16.2 本轮结论

1. **【已确定设计】** Enhanced Search 第一版采用四种确定方式；每个应用唯一 Search Helper；Root 仅是 Intent/DeepLink 通道。
2. **【设计判断】** Search Helper 由唯一页面配置承载；页面方式要求该页唯一命中；非页面方式跳过 PageMatcher。该规则需 E2 评审确认。
3. **【源码事实】** 现有 Schema/Validator/Loader 可通过注册 `search` 子 Schema 与包级唯一性检查扩展；无需改根结构。
4. **【源码事实】** M4 已有 `pinyin4j 2.5.1` 与 `PinyinMatcher`；全拼可复用，首字母与非汉字大小写需 Enhanced Search 薄适配；不新增第二套库。
5. **【源码事实】** Root 侧现有 gateway 已做 argv 引用、退出码标记、超时、输出上限与失败特征；搜索侧应复用并只允许固定 `am start` 形态。
6. **【已确定设计】** 执行完成 ≠ 搜索成功；不检查结果页、不重试、不自动回退。
7. **【待真机确认】** 真实应用搜索 Activity/Extra/DeepLink/键盘坐标、`am` 参数差异、`su -c` 与 `su 0` 等价性、GENERAL 入口等待。
8. **【未实施】** E1 未改任何生产代码、未新增拼音库、未改 Root/SELinux、未新增正式资产、未运行构建/测试。

---

## 附录 A：源码证据索引

| 主题 | 文件 |
|---|---|
| M4 拼音依赖版本 | `gradle/libs.versions.toml` |
| TV 模块拼音依赖 | `tv/build.gradle.kts` |
| M4 拼音封装 | `tv/src/main/java/com/msd/voicecontroltvbymsd/parser/pinyin/PinyinMatcher.kt` |
| M4 拼音测试 | `tv/src/test/java/com/msd/voicecontroltvbymsd/parser/PinyinMatcherTest.kt` |
| M4 App 名拼音匹配 | `parser/rules/AppRegistry.kt`、`parser/rules/DefaultIntentParser.kt` |
| SearchMedia 意图/动作 | `automation/model/TvAction.kt`、`automation/model/TvCommand.kt` |
| 调度参数校验 | `dispatcher/CommandDecisionEngine.kt`、`dispatcher/CommandPolicy.kt` |
| 整体超时 | `dispatcher/model/DispatcherConfig.kt` |
| SearchMedia 编排 | `automation/executor/MacroTvCommandExecutor.kt` |
| Search 宏构建/通用入口 | `automation/macro/MacroBuilder.kt` |
| 宏动作模型 | `automation/macro/MacroAction.kt`、`Macro.kt`、`MacroValidator.kt`、`MacroLimits.kt` |
| 宏执行器 | `automation/executor/DefaultMacroExecutor.kt`、`MacroExecutor.kt`、`MacroActionExecutor.kt` |
| Android 单动作执行 | `automation/executor/AndroidMacroActionExecutor.kt` |
| Accessibility 页面快照 | `automation/pages/PageModel.kt`、`AccessibilityPageObserver.kt`、`automation/accessibility/AccessibilityBridge.kt` |
| Tap/SetText 真实实现 | `automation/accessibility/AccessibilityServiceActionPerformer.kt`、`AccessibilityActionBridge.kt` |
| Root 端口/实现 | `automation/root/RootShellGateway.kt`、`SuRootShellGateway.kt` |
| Root 按键注入 | `automation/executor/SuMacroRootKeyInjector.kt` |
| 生产装配 | `app/AppContainer.kt` |
| Schema 冻结 | `docs/M5_Schema_v1.md` |
| M5 架构 | `docs/M5_Architecture.md` |
| M5-D 验收 | `docs/M5-D_Final_Acceptance_Report.md` |
| M5-E 计划 | `docs/M5-E_Plan.md` |

## 附录 B：示例性质声明

- 本文所有 JSON、Activity 类名、包名、URI、坐标均为**合成示例**，除 `com.gitvdemo.video`、`com.newtv.cboxtv` 作为调查对象名称出现外，不代表已验证的真实应用能力。
- `com.newtv.cboxtv.plugin.search.SearchActivity` 仅为任务描述中的格式线索，未验证。
- `example_t26.json`/`qiyiguo_t26.json` 的键位坐标均为占位；正式资产必须在 T1 上逐键采集并归档证据。
- E1 不创建任何正式 `辅助器/` 或 `键盘/` 资产；示例若未来落地，应先通过 E2/E4 评审与 T1 验证。

## 附录 C：与 M5-E1 任务要求的对照

| 要求 | 本文位置 |
|---|---|
| 目标与范围 | §1 |
| 非目标和明确排除事项 | §1.2 |
| 总体架构 | §3 |
| 模块职责和调用关系 | §3.3、§3.4、§11.6 |
| Search 辅助对象配置 Schema | §4 |
| 四种搜索方式的执行流程 | §5.2～§5.5 |
| 拼音转换接口设计 | §6.1～§6.3 |
| M4 拼音库复用调查结果 | §2.7、§6.4 |
| Intent 参数和 Deep Link 参数设计 | §7 |
| Root 安全调用设计 | §8 |
| 虚拟键盘 JSON Schema | §9.2 |
| 坐标换算与等待规则 | §9.3、§9.4 |
| 错误类型和日志设计 | §10 |
| 与 M5-A～D 的接口及依赖关系 | §11 |
| API 24/25 兼容性要求 | §12 |
| 单元测试与 T1 真机验证计划 | §13 |
| 后续 E2～E7 阶段的实施边界 | §14 |
| 未验证/待确认区分 | 标签、§2.8、§13.1、§13.4、§15 |

---
