# M5-E1：源码与真机调查事实

> 文档类型：调查报告（事实记录）
> 日期：2026-12-01
> 来源：从 [`M5_E1_Enhanced_Search_Design.md`](M5_E1_Enhanced_Search_Design.md)（第四轮修订稿）中提取全部与现有源码、模块结构、接口能力、技术限制及真机调查有关的内容，并做少量定点核对
> 目标设备：斐讯 T1，Android 7.1.2 / API 25；最低兼容 Android 7.0 / API 24
> 状态：只记录事实，不含新增设计决策；**本次未修改任何生产代码、测试代码或原始 E1 设计文档**

---

## 1. 文档说明

1. 本文档记录 M5-E1（Enhanced Search）设计所依赖的**现有源码事实与真机调查事实**，供后续设计文档（`M5_E1_Enhanced_Search_Design_V2.md`）与实施阶段（E2 起）引用。
2. 本文档**不是架构设计规范，也不是实施计划**。它不定义 Schema、不定义执行流程、不定义测试矩阵、不定阶段边界。
3. **设计决策以 `M5_E1_Enhanced_Search_Design_V2.md` 为准。** 该文件尚未创建，本次不创建。本文与未来设计文档冲突时，以设计文档中经评审确认的决策为准；本文只负责“代码里现在是什么样”与“真机上已经观察到什么”。
4. **源码调查事实与真机验证事实必须分开阅读。** 本文统一使用五级证据标注（见第 8 节），任何一条结论都必须能落到具体文件位置或具体测试记录。
5. 本文只保留与 Enhanced Search 有直接关系的事实。项目历史开发过程、完整 M4/M5-A～M5-D 验收记录、Schema 全文、配置示例、测试计划与阶段划分均不在本文范围内。
6. 本文的“现有”指 2026-12-01 仓库状态。后续代码变动不会自动改变本文结论；如发现不一致，应先报告差异，不擅自改代码。

---

## 2. 项目现有架构与模块边界

### 2.1 现有处理链路（与搜索相关的部分）

**【源码已确认】** 当前 SearchMedia 相关链路的真实形态：

```text
输入来源（语音/文本/HTTP）
  → 统一输入事件
  → InputEventProcessor（校验 + M4 IntentParser 解析）
  → CommandDispatcher → CommandDecisionEngine（参数校验）
  → MacroTvCommandExecutor（SearchMedia 专用编排：观察一次页面 → 加载一次包级配置 → HelperResolver）
  → MacroBuilder（构建 Macro）
  → MacroExecutor / AndroidMacroActionExecutor（单动作执行）
      ├─ Accessibility（Tap / SetText / PressKey / Back / Home）
      ├─ Android 原生（音量 / LaunchApp）
      └─ Root（SuMacroRootKeyInjector：按键注入）
```

与 E1 有关的边界判断：

- 解析发生在**入队之前**（`InputEventProcessor` 直接调用 `IntentParser` 并构造 `CommandRequest`），调度层不反向调用 Parser。这是已记录的架构口径差异（`PROJECT_STATUS.md` 第 17 条遗留问题），不属于 E1 范围。
- 调度层只做参数校验与任务串行，不解析页面、不读配置。
- `MacroTvCommandExecutor` 是 SearchMedia 唯一已有的编排点；`HelperResolver` 只做辅助对象提取；`MacroBuilder` 只构建宏；`MacroExecutor` 只按顺序执行。
- 执行层不感知输入来源；不存在“来自某个输入源走另一条搜索链路”的分支。

### 2.2 页面配置与页面匹配（M5-B 现状）

**【源码已确认】**

| 事实 | 位置 |
|---|---|
| 页面配置根字段只允许 `schemaVersion / page / helpers / macros`，未知字段拒绝 | `automation/helper/PageConfigValidator.kt` |
| `helpers` 只允许 `targets / search / player / numbering` 四个键，且只有 `search / player / numbering` 是“叶子辅助对象” | `PageConfigValidator.kt`（`HELPER_FIELDS`、`HELPER_LEAF_NAMES`） |
| 每个页面必须有正向匹配条件（`activity` 非空，或 `containsAny/containsAll/nodeConditions` 至少一个非空），否则 `NO_POSITIVE_MATCHER` | `PageConfigValidator.kt`、`docs/M5_Schema_v1.md` §5.1 |
| `PageConditionEvaluator` 对「无 activity 且无条件」的页面恒返回 true；该风险当前由 Validator 在加载期拦截 | `automation/helper/PageConditionEvaluator.kt` |
| `PageMatcher` 对同包全部页面一次性求值：0 命中 `Unmatched`、1 命中 `Matched`、多命中 `Conflict`（ID 升序仅用于稳定输出），**无优先级消解** | `automation/helper/PageMatcher.kt` |
| `REGISTERED_HELPER_SCHEMAS` 当前为空集合，任何非空 `helpers.search/player/numbering` 都被拒绝为 `HELPER_SCHEMA_UNAVAILABLE` | `automation/helper/PageConfigWhitelists.kt` |
| `PageConfigDocument.helpers` 仍是不可变 JSON AST，没有 Search 业务模型 | `automation/helper/PageConfigModel.kt` |
| 默认配置与用户配置按 `(packageName, page.id)` 整文件选源/替换，不做字段级合并；每包原子发布，失败保留该包旧完整副本 | `automation/helper/PageConfigLoader.kt`、`PageConfigStorage.kt` |
| 结构上限：单文件 256 KiB、每包 50 页、`targets` 每集合 100 项、目标名 1～64 字符、宏 20 步 | `automation/helper/PageConfigLimits.kt` |
| 当前 `tv/src/main/assets/` 目录不存在，仓库没有任何正式页面配置资产 | 目录核对 |

补充事实：**当前配置链路已具备“同应用多页面、每页独立 helpers”的容器与数据边界**（`PackagePageConfig.pages`、`page(pageId)`），但除空容器外全部业务 Helper 子 Schema 未注册，合法业务配置无法通过真实 Loader。不能把“结构支持”读成“业务可用”。

### 2.3 辅助对象提取（M5-C 现状）

**【源码已确认】** `automation/helper/HelperResolver.kt`：

- 接收 `HelperResolveRequest(helper, loadResult, packageConfig, snapshot, requiresPageSnapshot)`，内部**调用一次** `PageMatcher`。
- 唯一命中后用 `config.page(match.pageId)`，`extractHelper()` 只访问该页 `helpers`；命中页没有该辅助对象时返回 `Matched(page, definition = null)`。
- 页面零命中/冲突/快照不可用/包名不一致 → `PageMatchFailed`；`CONFIG_MISSING` → `NotFound`；`CONFIG_INVALID` → `InvalidConfig`，若原因含 `HELPER_SCHEMA_UNAVAILABLE` → `UnsupportedConfig`。
- **无跨页扫描、无包级 Search 缓存、无默认 Helper、无继承或合并。** `HelperReference` 目前只有 `Search / Player / Target(name)`，没有 Numbering。

### 2.4 宏构建与执行（M5-C / M5-D 现状）

**【源码已确认】**

| 事实 | 位置 |
|---|---|
| `MacroAction` 第一版只有 `Tap / SetText / PressKey / Back / Home / SetVolume / AdjustVolume / LaunchApp`，**没有 Delay** | `automation/macro/MacroAction.kt` |
| `Macro` 最多 20 步（受 `PageConfigLimits.MAX_MACRO_STEPS` 限制）、构建后不可变、失败不返回部分宏 | `Macro.kt`、`MacroValidator.kt`、`MacroLimits.kt` |
| `DefaultMacroExecutor` 严格按顺序执行，动作间读一次全局 `delayBetweenActionsMs` 快照，失败即停，取消透传，不重试、不重新观察、不重建宏 | `automation/executor/DefaultMacroExecutor.kt` |
| 成功结果固定 `goalVerified=false`、`macroOutcome=actions_completed` | 同上 |
| 全局动作间隔默认 300 ms，范围 0～2000 ms，TV 端保存，每次执行开始读取一次 | `MacroExecutionConfig.kt`、`SharedPreferencesMacroExecutionConfigStore.kt` |
| `AndroidMacroActionExecutor` 路由 Tap/SetText/PressKey/Back/Home/音量/LaunchApp，不包含任何搜索业务逻辑 | `automation/executor/AndroidMacroActionExecutor.kt` |
| 生产装配使用真实 `AndroidMacroActionExecutor`；Mock 只在 `src/test` | `app/AppContainer.kt` |

### 2.5 页面观察与单动作能力（M5-A / M5-D 现状）

**【源码已确认】**

| 事实 | 位置 |
|---|---|
| `PageSnapshot` 含 `packageName / activity / nodes / stable / recognitionError / observedAtMs / source / confidence`；`activity` 类型可空且**当前真实快照中恒为 `null`** | `automation/pages/PageModel.kt`、`docs/evidence/m5-a/*.json` |
| `PageNode` 含 `resourceId / text / contentDescription / className / clickable / focusable / focused / editable / scrollable / enabled / visibleToUser / bounds / children` | 同上 |
| `AccessibilityPageObserver.observe()` 在 IO 线程取纯数据快照，失败以 `recognitionError` 表达，不抛异常 | `automation/pages/AccessibilityPageObserver.kt` |
| `AccessibilityActionBridge` 只做动作转发，服务未启用/未连接明确失败 | `automation/accessibility/AccessibilityActionBridge.kt` |
| `Tap` 用 `dispatchGesture` + `GestureDescription`（API 24），等待完成回调，超时按 `RESULT_UNCONFIRMED`，不重试 | `AccessibilityServiceActionPerformer.kt` |
| `Tap` 坐标校验只用 `service.resources.displayMetrics`：`widthPixels/heightPixels > 0` 且 `x >= widthPixels \|\| y >= heightPixels` 即拒绝；**这是全项目唯一屏幕尺寸口径** | 同上（第 41～48 行） |
| `SetText` 只操作 `rootInActiveWindow.findFocus(FOCUS_INPUT)`，校验可编辑/启用/声明 `ACTION_SET_TEXT`；成功只表示动作被接受，不验证文本生效 | 同上（第 114～177 行） |
| 无障碍服务声明 `canPerformGestures=true` | `res/xml/accessibility_service_config.xml` |
| `PageSnapshot.activity` 恒 null 的缺口仍登记在项目状态中 | `PROJECT_STATUS.md` 遗留问题第 5 条 |

### 2.6 Root 执行现状

**【源码已确认】** `automation/root/`：

- `RootShellGateway` 接口只有三项能力：`checkAvailability(): RootShellAvailability`（`AVAILABLE / DENIED / SU_NOT_FOUND / UNKNOWN`）、`hasCommand(name): Boolean`、`execute(argv: List<String>, timeoutMs): RootShellResult`。
- `SuRootShellGateway` 生产实现把 argv 逐项 `shellQuote` 拼成单条命令，再 `ProcessBuilder("su", "-c", command)`；追加固定退出码标记 `__MSD_ROOT_EXIT=$?`，取不到退出码时返回 `-1`；`shellQuote` 对非安全字符用单引号包裹并转义内部单引号；输出上限 4 KiB；超时轮询 `exitValue()` 后 `destroy()`，不使用 API 26+ 的 `waitFor(timeout)`。
- `SuMacroRootKeyInjector` 固定 argv 为 `["runcon","u:r:shell:s0","input","keyevent",<数字键码>]`；可用性检查是**私有** `ensureReady`：`checkAvailability()` → `hasCommand("input")` → `execute(["runcon","u:r:shell:s0","id"])` 校验 `uid=0` 与域 `u:r:shell:s0`；通过后缓存 `verified`，失败清除重检。
- gateway 生产实例在 `AndroidMacroActionExecutor` 便捷构造器内部创建（`SuMacroRootKeyInjector(SuRootShellGateway())`），`AppContainer` 不单独持有 gateway 实例；Root 通道目前只用于按键注入，**搜索尚未使用**。
- T1 已验证该路径可注入 DPAD_UP/DOWN/LEFT/RIGHT/CENTER（`docs/M5-D4_RootKey_Injection_Fix_Report.md`、`docs/evidence/m5-d4-rootkey/`）。

### 2.7 手机伴侣与电视端通信现状（与 E1 的相关部分）

**【源码已确认】** 手机伴侣与电视端之间**没有任何搜索相关调用链**。唯一与 E1 有交集的是开发用按键测试接口：

- `TvHttpServer` 的 `/api/v1/dev/key-test` 直接调用 `KeyTestCoordinator`，不创建统一输入事件，也不经过 `InputEventProcessor` / `CommandDispatcher`。
- `KeyTestCoordinator.executionMutex` 只串行化该协调器内部的请求；`AppContainer` 让正常宏链路与 key-test **共用同一个** `MacroActionExecutor`，但二者**没有共享锁**。
- 因此 key-test 可以在搜索动作序列之间插入其他设备动作。该接口默认关闭只降低暴露面，不构成正确性保证。

### 2.8 当前尚不存在的东西

**【源码已确认】** 以下内容在仓库中不存在，任何文档都不得把它们描述为现有能力：

- `automation/search/` 包及其任何类（`EnhancedSearchCoordinator`、`SearchConfigParser`、`SearchKeywordConverter`、各类 Search Executor、`SearchActionRunner`、`RootSearchIntentLauncher` 等全部不存在）。
- `helpers.search` 子 Schema 注册；`SearchHelperConfig` 业务模型。
- `tv/src/main/assets/辅助器/`、`tv/src/main/assets/键盘/` 及任何正式搜索配置或键盘坐标档案。
- 任何 `SearchDisplayMetricsProvider` 之类的尺寸读取端口。
- `MacroAction` 的 Delay 类型、任何搜索专用宏动作。

---

## 3. 现有源码文件与职责

> 表中“与 M5-E 的关系”只说明该文件在搜索链路中的位置，不代表它已支持 Enhanced Search。

| 模块 | 文件或类 | 当前职责 | 与 M5-E 的关系 |
|---|---|---|---|
| M4 解析 | `tv/src/main/java/com/msd/voicecontroltvbymsd/parser/rules/DefaultIntentParser.kt` | 中文意图解析，产出 `VoiceIntent`；使用 `PinyinMatcher` 做 App 名模糊匹配 | 产出 `SearchMedia` 意图；E1 不修改 |
| M4 解析 | `parser/rules/AppRegistry.kt` | 内置 7 条应用条目（`DEFAULT_ENTRIES`），`packageVerified` 默认 `false`；`resolve/resolvePinyin` 做名称→包名解析 | 决定 `SearchMedia.targetPackage` 能否被解析出正确包名 |
| M4 拼音 | `parser/pinyin/PinyinMatcher.kt` | 汉字转无声调拼音音节、音节级相似度、候选最优匹配 | 拼音能力复用的唯一来源（第 5 节） |
| 动作模型 | `automation/model/TvAction.kt` | `TvAction.SearchMedia(query, targetPackage)` 等动作模型 | 搜索输入契约；E1 不扩展 |
| 调度 | `dispatcher/CommandDecisionEngine.kt`、`CommandPolicy.kt` | 校验 query 非空白、长度 ≤ `maxQueryLength`（默认 64）、无 ISO 控制字符；校验 `targetPackage` 格式与允许列表 | 搜索参数的第一道限制来源 |
| 调度 | `dispatcher/model/DispatcherConfig.kt` | `executionTimeoutMs = 15_000` | 搜索任务的整体超时上限来源 |
| 调度 | `dispatcher/CommandDispatcher.kt` | worker 协程串行取任务，等待上一任务执行结束 | 搜索序列所在的串行域 |
| 编排 | `automation/executor/MacroTvCommandExecutor.kt` | SearchMedia：`targetPackage != null` 直接交 MacroBuilder；否则观察一次 → `reloadPackage` 一次 → `HelperResolver` → `MacroBuilder`，同一快照不二次观察 | E2 接入 Enhanced Search 的既有编排点 |
| 宏构建 | `automation/macro/MacroBuilder.kt` | 拒绝空白/控制字符 query；拒绝非空 `targetPackage`（`UNSUPPORTED_TARGET_PACKAGE`）；按 `HelperResolveResult` 分支；`genericSearch()` 用可见“搜索”控件生成 `Tap + SetText` | 当前 SearchMedia 行为与两个旧拒绝点所在处 |
| 宏模型 | `automation/macro/MacroAction.kt`、`Macro.kt`、`MacroValidator.kt`、`MacroLimits.kt` | 单动作模型、宏不可变、最多 20 步、构建期校验 | 搜索动作序列的容量与组合约束 |
| 宏执行 | `automation/executor/DefaultMacroExecutor.kt`、`MacroExecutor.kt`、`MacroActionExecutor.kt` | 顺序执行、失败即停、取消透传、统一动作间隔 | 搜索复用的执行端口 |
| Android 单动作 | `automation/executor/AndroidMacroActionExecutor.kt` | 路由 Tap/SetText/PressKey/Back/Home/音量/LaunchApp；内部构造 `SuMacroRootKeyInjector(SuRootShellGateway())` | 搜索可复用的动作出口；不承载搜索语义 |
| 页面观察 | `automation/pages/PageModel.kt`、`AccessibilityPageObserver.kt`、`automation/accessibility/AccessibilityBridge.kt` | 产出 `PageSnapshot`/`PageNode`；`activity` 当前恒 null | 搜索的页面配置选择依据 |
| Accessibility 动作 | `automation/accessibility/AccessibilityServiceActionPerformer.kt`、`AccessibilityActionBridge.kt` | Tap（gesture + displayMetrics 校验）、SetText（焦点输入框 + `ACTION_SET_TEXT`） | 搜索点击/输入的底层能力 |
| 页面配置模型 | `automation/helper/PageConfigModel.kt` | `PageConfigDocument.helpers` 为 JSON AST；`PackagePageConfig.pages/page(pageId)` | 搜索配置的容器结构 |
| 页面配置校验 | `automation/helper/PageConfigValidator.kt`、`PageConfigWhitelists.kt`、`PageConfigIssue.kt` | 单页结构校验、`helpers` 四键白名单、Helper 子 Schema 注册表（当前为空）、原因码 | Search 子 Schema 注册与校验的唯一入口位置 |
| 页面配置加载 | `automation/helper/PageConfigLoader.kt`、`PageConfigStorage.kt`、`AssetPageConfigStorage.kt`、`FilePageConfigStorage.kt` | `(packageName, page.id)` 整文件选源；每包原子发布；失败保留旧副本 | 搜索配置的加载与选源机制 |
| 页面匹配 | `automation/helper/PageMatcher.kt`、`PageConditionEvaluator.kt`、`VisiblePageContent.kt` | 同包全页面求值，0/1/多命中三态；条件求值不读 helpers | 搜索配置选择的前置步骤 |
| 辅助对象提取 | `automation/helper/HelperResolver.kt`、`HelperReference.kt`、`HelperResolveRequest.kt`、`HelperResolveResult.kt` | 一次匹配 + 只读命中页 helpers；`Search/Player/Target` 三引用 | E2 取得当前页 Search 的既有入口 |
| Root 端口 | `automation/root/RootShellGateway.kt`、`SuRootShellGateway.kt` | 授权检查、命令存在检查、固定 argv 执行（引用、退出码标记、超时、输出上限） | Root 搜索通道唯一复用对象 |
| Root 按键 | `automation/executor/SuMacroRootKeyInjector.kt` | `runcon u:r:shell:s0 input keyevent`；私有 `ensureReady` 三步检查 | 域探测 argv 与检查顺序的现成参照 |
| 装配 | `app/AppContainer.kt` | 唯一依赖装配点；共享 `MacroActionExecutor`；构造 key-test 网关 | E2 新增搜索组件的装配位置 |
| key-test 旁路 | `app/KeyTestCoordinator.kt`、`input/http/TvHttpServer.kt` | 开发用按键测试，绕过 M4/Dispatcher，仅自身 Mutex | 与搜索序列并发的真实旁路（第 4.6 节） |
| 资产 | `tv/src/main/assets/` | **不存在** | 无任何正式搜索配置/键盘档案可复用 |
| 证据 | `docs/evidence/m5-a/snapshots/*.json` | T1 真机页面快照（含银河奇异果 4 份） | 应用页面特征与包名的真机证据 |

---

## 4. 现有能力与限制

### 4.1 页面快照与节点信息

- **【源码已确认】** 快照可提供：包名、节点树（文本、contentDescription、resourceId、className、clickable/focusable/editable/enabled/visibleToUser、bounds、children）、稳定标记、观察时间、来源、置信度。
- **【源码已确认】** 快照 `activity` 恒为 `null`（Accessibility 不提供 Activity 组件名）。因此任何依赖 Activity 精确匹配的页面配置在当前实现下无法生效，页面识别只能依靠文字/节点条件。
- **【真机现象已观察】** `docs/evidence/m5-a/README.md` 记录：`uiautomator dump` 会压制无障碍服务约 1 秒并触发服务重建，不得作为运行时并行观察手段（详见 `T1_PAGE_OBSERVATION_RESEARCH.md` §2.5）。

### 4.2 PageMatcher 的页面识别能力

- **【源码已确认】** 一次调用对同包全部页面求值；命中数决定 `Unmatched / Matched / Conflict`；多命中不做优先级消解，也不做“最具体规则”回退。
- **【源码已确认】** 条件求值不读取 `helpers`，因此页面识别与辅助对象配置互不影响。
- **【源码已确认】** 无 Activity 依赖的强制要求；但配置若把 `activity` 作为唯一正向条件，在当前快照下必然零命中。

### 4.3 HelperResolver 的配置选择能力

- **【源码已确认】** 一次 `PageMatcher` 后只读命中页 `helpers`；不存在跨页借用、包级聚合或默认配置补入。
- **【源码已确认】** `Matched(definition = null)` 与 `NotFound` 是两个不同语义（前者“当前页未配置”，后者“包级配置缺失”），调用方必须分别处理，不能合并成“配置不存在”。
- **【源码已确认】** 非空 `helpers.search` 目前必然以 `HELPER_SCHEMA_UNAVAILABLE` 被拒绝，因此**通过真实 Loader 的成功搜索配置路径当前不可能存在**。

### 4.4 现有 MacroAction 与执行器限制

- **【源码已确认】** 动作类型只有 8 种，**没有 Delay**；因此“等待”只能靠全局 `delayBetweenActionsMs` 表达，无法表达按步不同等待。
- **【源码已确认】** 单宏最多 20 步。逐字符点击类输入在字符数较多时无法装进一个宏。
- **【源码已确认】** 执行器只有统一动作间间隔，读取一次全局配置；不重试、不重新观察、不验证目标达成。
- **【源码已确认】** `MacroBuilder` 当前对 `SearchMedia` 的行为：
  1. 拒绝空白 query 与控制字符；
  2. 拒绝非空 `targetPackage`（`UNSUPPORTED_TARGET_PACKAGE`）；
  3. 依赖调用方传入 `searchHelper`，缺失即 `SEARCH_CONTEXT_MISSING`；
  4. `NotFound` 或 `Matched(definition = null)` → 进入 `genericSearch()`；
  5. `Matched(definition != null)` → 恒定失败 `SEARCH_HELPER_UNSUPPORTED`（子 Schema 未注册），**不回退通用入口**；
  6. `genericSearch()` 从可见、启用、自身或祖先可点击、bounds 可算中心的节点中找 `text`/`contentDescription` 含字面量“搜索”的控件，必须恰好 1 个，否则 `SEARCH_ENTRY_NOT_FOUND` / `SEARCH_ENTRY_AMBIGUOUS`；
  7. 成功只生成 `Tap(入口中心) → SetText(完整 query)` 两步，**不追加任何提交键**，不消费 `queryFormat`/`submitKey`，不 trim/改写 query。
- 上述第 2 项与第 4 项是 E2 接入新搜索能力时必须绕开的两个既有拒绝/回退点（是否保留、保留到何种程度属设计决策，不在本文给出结论）。

### 4.5 Accessibility Tap / SetText 能力

- **【源码已确认】** Tap 使用 gesture API，API 24 起可用，与 `minSdk = 24` 兼容；坐标以 `service.resources.displayMetrics` 校验，越界拒绝。
- **【源码已确认】** SetText 只作用于当前焦点输入框；若焦点不在输入框或节点不声明 `ACTION_SET_TEXT`，明确失败。
- **【源码已确认】** SetText 成功只表示动作被接受，**不证明文本已进入应用搜索框**，也不证明提交生效。
- **【源码已确认】** 项目没有“按 resourceId 定位输入框”的能力，也没有输入后校验文本的能力。

### 4.6 任务串行与并发边界

- **【源码已确认】** 正常任务之间串行：`CommandDispatcher.workerLoop()` 等待上一任务执行结束才取下一任务；`DefaultMacroExecutor` 逐步等待单动作返回。
- **【源码已确认】** `DefaultMacroExecutor`、`AndroidMacroActionExecutor`、`AccessibilityActionBridge`、`SuRootShellGateway` **本身没有跨调用全局锁**；直接调用这些端口不自动获得全设备互斥。
- **【源码已确认】** `/api/v1/dev/key-test` 绕过上述串行域，与正常链路共用同一 `MacroActionExecutor` 但无共享锁，可在搜索动作之间插入其他动作。
- 结论边界：**只能声明“正常 Dispatcher 任务之间串行”，不能声明“所有设备动作全局互斥”。**

### 4.7 Root 能力与限制

- **【源码已确认】** 三项接口能力（授权检查、命令存在检查、固定 argv 执行）足以表达搜索 Root 通道所需的全部前置检查，**不需要新增 gateway 接口**。
- **【源码已确认】** UID/SELinux 域探测没有公开接口方法，但探测命令就是固定 argv `runcon u:r:shell:s0 id`，可经既有 `execute()` 完成并校验输出。
- **【源码已确认】** 引用转义最坏可把单参数长度放大约 4 倍（全单引号值）；输出上限 4 KiB；不使用 API 26+ 超时 API。
- **【源码已确认】** 当前 Root 通道只用于按键注入；`am start` 从未经生产 gateway 执行。
- **【真机现象已观察】** 首次 Root 授权需在 TV 上应答 SuperSU 弹窗，而可用性检查超时 3 秒，首次请求可能返回 `ROOT_UNAVAILABLE`（`PROJECT_STATUS.md` 遗留问题记录）。
- **【独立测试已验证】** `runcon` 前缀在 T1（toybox）可用；缺失时明确报错、不静默回退。

### 4.8 长度与超时约束（现有来源）

| 约束 | 现有值 | 来源 |
|---|---|---|
| 原始 query 长度 | 64 UTF-16 | `CommandPolicy.maxQueryLength` |
| 任务整体超时 | 15 000 ms | `DispatcherConfig.executionTimeoutMs` |
| 单宏步数 | 20 | `PageConfigLimits.MAX_MACRO_STEPS` |
| 单文件页面配置 | 256 KiB | `PageConfigLimits.MAX_FILE_BYTES` |
| 每包页数 | 50 | `PageConfigLimits.MAX_PAGES_PER_PACKAGE` |
| `targets` 每集合目标数 / 目标名长度 | 100 / 64 | `PageConfigLimits.MAX_TARGET_KEYS`、`MAX_TARGET_KEY_LENGTH` |
| Root 可用性检查单项超时 | 3 s（授权、命令存在） | `SuRootShellGateway`、`SuMacroRootKeyInjector` |
| 全局动作间隔 | 默认 300 ms，范围 0～2000 ms | `MacroExecutionConfig` |

> 说明：以上均为**现有源码常量**。设计文档中出现的转换后长度、Extra 模板/最终值、URI、Root 命令总长等数值属于“第一版暂定安全值”，是设计侧参数，不是现有源码事实，本文不重复登记。

---

## 5. 拼音能力调查

### 5.1 现有库与封装

| 调查项 | 结论 | 证据 |
|---|---|---|
| 拼音库 | `pinyin4j`，坐标 `com.belerweb:pinyin4j`，版本 `2.5.1` | **【源码已确认】** `gradle/libs.versions.toml` |
| 模块依赖 | 仅 `:tv` 声明 `implementation(libs.pinyin4j)`；`:mobile` 未声明 | **【源码已确认】** `tv/build.gradle.kts` |
| 封装类 | `com.msd.voicecontroltvbymsd.parser.pinyin.PinyinMatcher` | **【源码已确认】** |
| 实际调用方 | `DefaultIntentParser`（默认构造 `PinyinMatcher()`）；`AppRegistry.resolve/resolvePinyin` 使用 `bestMatch` 做已知 App 名模糊匹配 | **【源码已确认】** |
| 公开方法 | `syllables(text)`、`pinyinString(text)`、`similarity(a,b)`、`syllableDistance(a,b)`、`bestMatch(text, candidates, threshold)` | **【源码已确认】** |

### 5.2 能力与现状逐项

| 项目 | 现状 | 证据 |
|---|---|---|
| 全拼转换 | **有**。`pinyinString(text)` = `syllables(text).joinToString("")`；无声调、小写、音节直接拼接 | **【源码已确认】** |
| 音节拆分 | **有**。`syllables(text)` 逐字符返回音节列表 | **【源码已确认】** |
| 首字母转换接口 | **没有专用公开方法**。只能由 `syllables()` 每项首字符自行派生；非汉字项也作为“音节”返回，无法从返回值区分汉字/非汉字 | **【源码已确认】** |
| 多音字 | 取 `PinyinHelper.toHanyuPinyinStringArray()` 结果的第一项，不做语义消歧；`PinyinConfig.maxReadingsPerChar` 当前实现为 1，字段仅为后续扩展保留 | **【源码已确认】** |
| 声调 | `HanyuPinyinToneType.WITHOUT_TONE` | **【源码已确认】** |
| `ü` 处理 | `HanyuPinyinVCharType.WITH_V`，输出 `v`（“女”→`nv`） | **【源码已确认】** |
| 大小写 | 输出格式为 `HanyuPinyinCaseType.LOWERCASE`；**非汉字字符也会被 `lowercaseChar()`**，`syllables("A-b")` 返回 `["a","-","b"]`，`pinyinString` 返回 `"a-b"` | **【源码已确认】**；行为由 `PinyinMatcherTest.nonHanziKeptAsIs` 固定 |
| 汉字范围 | 仅 `0x4E00..0x9FFF` 视为汉字；扩展 A/B、兼容区、`〇` 等按普通字符（小写原样）处理 | **【源码已确认】** |
| 数字 / 标点 / 特殊字符 | 保留原字符，各自作为单字符“音节”返回；不删除、不转义、不做中文数字转换 | **【源码已确认】** |
| 控制字符 | M4 封装层未统一拒绝，由调用方自行处理 | **【源码已确认】** |
| 长度限制 / 失败结果类型 | 封装层没有长度上限，也没有“转换失败”结果类型，只有 `List<String>` / `String` 返回 | **【源码已确认】** |
| 混合字符串 | 逐字符处理，汉字转拼音、非汉字小写保留；可行但英文大小写丢失 | **【源码已确认】** |

### 5.3 对后续设计的实际影响（只陈述差距，不给方案）

1. 需要“保留英文字母原始大小写”的搜索关键词转换时，**不能直接调用 `pinyinString()` 或对混合文本直接调用 `syllables()`**，因为两者都会把非汉字小写。
2. 需要“拼音首字母”输出时，现有封装**没有现成接口**，必须由音节首字符派生。
3. 需要“汉字才转、非汉字原样”的逐字符语义时，现有封装无法区分返回项是否来自汉字，只能由调用方先自行判定字符范围。
4. 现有封装没有失败类型与长度上限，搜索侧若需要错误码与防御性长度检查，必须自带。

**约束（不属于本文决策，属既有规则）**：M4 的 `PinyinMatcher` 语义、`DefaultIntentParser` 匹配顺序、`AppRegistry` 数据与阈值不得因搜索需求改动；M4 回归测试必须保持通过。本文不提出修改 M4 的建议。

---

## 6. 搜索相关应用的真实调查

### 6.1 央视频（`com.newtv.cboxtv`）

**【独立测试已验证 + 真机现象已观察】**（项目负责人 T1 实验，开发助手未复现；记录于原始设计文档 §2.8 与 `PROJECT_STATUS.md` 验证记录表）

测试命令：

```bash
adb shell su 0 runcon u:r:shell:s0 am start -n \
com.newtv.cboxtv/com.newtv.cboxtv.plugin.search.SearchActivity \
--es search_key xiyouji
```

| 调查项 | 结论 | 验证程度 |
|---|---|---|
| 真实包名 | `com.newtv.cboxtv` | **独立测试已验证**（命令实际启动成功） |
| 搜索 Activity | `com.newtv.cboxtv.plugin.search.SearchActivity` | **独立测试已验证** |
| 组件完整名 | `com.newtv.cboxtv/com.newtv.cboxtv.plugin.search.SearchActivity` | **独立测试已验证** |
| Intent Extra 名称 | `search_key`（string，值为搜索关键词） | **独立测试已验证**（命令实际生效） |
| 通过命令启动搜索 Activity | 已实际执行并通过 | **独立测试已验证**（`adb shell su 0 runcon ... am start`） |
| 关键词 `XYJ`（拼音首字母） | 能搜索到《西游记》 | **真机现象已观察**（人工观察结果页，非执行器自动判定） |
| 关键词 `xiyouji`（拼音全拼） | 能搜索到《西游记》 | **真机现象已观察**（人工观察结果页） |
| 关键词 `西游记`（中文原文） | **没有得到搜索结果** | **真机现象已观察**（原因未确定） |

**尚未验证（不得写成已通过）**：

| 事项 | 当前状态 |
|---|---|
| 普通 APP Context 的 `Context.startActivity()` 能否启动该 Activity | **尚未验证**（组件导出状态未知） |
| 项目生产 `SuRootShellGateway` 的 `su -c "<quoted argv>"` 能否执行同样的 `am start` | **尚未验证**（生产路径从未实测 `am start`） |
| 上述 `adb shell su 0 runcon ...` 与生产 `su -c ...` 是否等价 | **尚未验证**（未做对比测试） |
| 生产调用链（Loader → PageMatcher → HelperResolver → 搜索执行）能否成功 | **尚未验证**（该实验不经过本项目任何模块） |
| 中文原文无结果的原因（编码、Extra 期望格式、应用侧处理） | **尚未验证**（仅有现象，无根因） |

> 边界声明：以上“已验证”仅指**在 T1 上通过独立 adb/shell 命令启动 Activity 并传入 Extra 的行为**，不代表项目生产代码已实现或已验证该能力；也不构成“Enhanced Search 已能搜索央视频”的结论。

### 6.2 银河奇异果

**【尚未验证】** 银河奇异果的搜索能力**没有任何实测记录**。以下全部未知：

- 是否暴露可调用的搜索 Activity；
- 是否支持显式 Intent Extra；
- 是否支持 Deep Link；
- 搜索框能否由坐标聚焦；
- 键盘类型与键位坐标；
- 是否支持拼音/首字母输入；
- 提交按钮行为。

**包名相关事实（必须分开记录，不得合并）**：

| 事实 | 内容 | 证据 |
|---|---|---|
| 开发占位包名 | 文档与开发配置暂时统一使用 `com.qiyi.video` | **设计约定**（项目负责人决定），**不是已确认的真实安装包名** |
| `com.qiyi.video` 在 M4 中的含义 | `AppRegistry.DEFAULT_ENTRIES` 中 `com.qiyi.video` 的显示名是**“爱奇艺”**（`packageVerified = false`） | **源码已确认** |
| `com.gitvdemo.video` 是否在注册表 | 不在 7 条内置条目中 | **源码已确认** |
| T1 真机快照中的实际包名 | `docs/evidence/m5-a/snapshots/iqiyi_*.json`（开屏广告/升级弹窗/主页 3 份）的 `packageName` 均为 `com.gitvdemo.video`，采集于 2026-11-20 | **真机现象已观察**（归档证据，本轮未重新采集） |
| “银河奇异果”在 M4 的名称映射 | 没有对应的已验证包名映射；显式“银河奇异果搜索”可能解析到“爱奇艺”条目 | **源码已确认**（推断链基于注册表内容） |

因此：

1. `com.qiyi.video` **只是临时占位**，不代表银河奇异果已注册、已安装或已具备搜索能力；最终包名由项目负责人手动替换，开发侧不得自行猜测。
2. 占位替换时需要同步的位置（属后续实施事项，此处仅记录范围）：示例配置、`辅助器/<包名>/` 目录名、键盘档案 `packageName`、`intent.component` 前缀、`deepLink.packageName`、包名匹配示例与状态文档记录。
3. **不得把 `com.qiyi.video` 写成银河奇异果的真实包名，也不得反过来把 `com.gitvdemo.video` 写成“已确认的正式值”。** 见第 9 节差异 D-1。

### 6.3 其他应用

**【源码已确认】** 仓库没有 E0 应用搜索能力调查报告；除央视频外，没有任何第三方应用的搜索 Activity、Extra、Deep Link 或键盘布局记录。`AppRegistry` 内置 7 条条目全部 `packageVerified = false`，属待真机确认数据。

---

## 7. 已知技术限制与未验证事项

> 规则：本表只登记“调查发现但尚未解决或尚未验证”的事项。不把未验证写成缺陷，不把设计计划写成当前能力，不把其他阶段已解决的问题重复登记为未解决。

| 事项 | 当前已知事实 | 验证程度 | 后续注意事项 |
|---|---|---|---|
| 页面 Activity 标识缺失 | `PageSnapshot.activity` 恒为 `null`，Accessibility 不提供组件名；真实应用页面只能靠文字/节点条件区分 | 源码已确认 + 真机现象已观察 | 搜索页识别稳定性未知；不得伪造 Activity 值，也不得假设 Activity 匹配可用 |
| Search 子 Schema 未注册 | `REGISTERED_HELPER_SCHEMAS` 为空，任何非空 `helpers.search` 都返回 `HELPER_SCHEMA_UNAVAILABLE`；`MacroBuilder` 对已存在的专用 Search 定义恒定失败 `SEARCH_HELPER_UNSUPPORTED` | 源码已确认 | 当前不存在“通过真实 Loader 的合法搜索配置成功链”；测试不得伪造该成功路径 |
| 多页业务 Helper 成功链无测试 | Loader 测试只覆盖多页共存但 helpers 为空；HelperResolver 的 Search/Player/Target 成功用例使用单页手工 AST | 源码已确认 | 子 Schema 注册前无法构造合法多页业务 Helper 链路；不能声称“同包多页同类型 Helper 已验证” |
| 通用搜索不提交 | `genericSearch()` 只生成 `Tap + SetText`，不追加任何提交键，不消费 `queryFormat`/`submitKey`，不 trim query；入口要求恰好 1 个含“搜索”字样的可见可点控件 | 源码已确认 | 该行为是既有 M5-C 实现，不是 Enhanced Search 的能力；其结果语义仍为 `goalVerified=false` |
| `SearchMedia.targetPackage` 被拒 | `MacroTvCommandExecutor.buildSearch()` 在 `targetPackage != null` 时直接交 `MacroBuilder`，后者返回 `UNSUPPORTED_TARGET_PACKAGE`，不观察页面、不启动应用 | 源码已确认 | 当前“定向到指定应用搜索”完全不可用 |
| 宏步数上限 20 | `MAX_MACRO_STEPS = 20`；无 Delay 动作；执行器只有统一动作间隔 | 源码已确认 | 逐字符输入类序列无法装进单个宏，也无法表达分步等待差异 |
| key-test 旁路 | `/api/v1/dev/key-test` 绕过 Dispatcher 串行域，与正常链路共用 `MacroActionExecutor` 但无共享锁 | 源码已确认 | 只能声明“正常任务串行”，不能声明全设备互斥；该限制不阻塞后续阶段（属设计侧定性） |
| 生产 Root 路径未执行过 `am start` | gateway 只做过 `input keyevent` 注入；`su -c "<quoted argv>"` 与实测 `adb shell su 0 runcon ...` 是否等价未验证 | 尚未验证 | 需在生产 App 内链路实测；差异先报告，不擅自改现有 Root 实现 |
| Root 首次授权时序 | 可用性检查超时 3 s，首次需应答 SuperSU 弹窗，可能返回 `ROOT_UNAVAILABLE` | 真机现象已观察（`PROJECT_STATUS.md` 记录） | 授权检查链（授权 + 命令存在 + 域探测 + 执行）最坏串行接近整体超时预算；需实测耗时，不提前加动态超时 |
| `am` 对 `--el` / `--ef` 的支持 | Android 7.1 上未实测 long/float Extra | 尚未验证 | 不支持时应明确拒绝，不静默降级为 string |
| 点击入口后焦点就绪 | 点击“搜索”入口后焦点/页面加载是否在统一动作间隔内就绪未验证 | 尚未验证 | 现有实现无“等待条件成立”能力，等待只能靠固定间隔 |
| `DPAD_CENTER` 提交效果 | 提交键在真实应用搜索框上的行为未验证；现有 `genericSearch()` 根本不提交 | 尚未验证 | 不得仅凭按键注入退出码 0 认为提交生效 |
| 虚拟键盘档案 | 仓库无任何键盘坐标档案；`switchKey` 是否存在、切换动画时长、提交按钮行为全部未采集 | 尚未验证 | 无实测档案时不得创建正式资产；键位坐标只能人工采集 |
| 逐字符输入时序 | 长关键词的逐字符点击序列可能逼近或超过 15 s 整体超时 | 尚未验证（推算，未实测） | 需实测单次 Tap 耗时、切换等待、总耗时与失败位置 |
| 拼音输出大小写与键盘大小写 | 首字母转换若输出大写，而应用键盘只有小写键，实际输入与搜索是否大小写不敏感未验证 | 尚未验证 | 不能凭点击坐标成功就认为字符输入正确 |
| 拼音封装能力缺口 | 无首字母公开接口；非汉字被统一小写；无失败类型与长度上限 | 源码已确认 | 影响“保留英文大小写”的转换需求，见第 5.3 节 |
| 汉字范围局限 | 仅 `0x4E00..0x9FFF` 视为汉字，扩展区与兼容区不转换 | 源码已确认 | 属已知限制，不静默“修正”；不宜在文档中宣称全覆盖 |
| 央视频 APP 通道 | `Context.startActivity()` 能否启动 `SearchActivity` 未验证（组件导出状态未知） | 尚未验证 | 仅 Root `am start` 路径有独立测试证据 |
| 央视频中文关键词 | 中文原文“西游记”未得到搜索结果，原因未确定 | 真机现象已观察 | 不得据此断言应用不支持中文，也不得断言是编码问题 |
| 银河奇异果全部能力 | 无任何实测；占位包名 `com.qiyi.video` 非确认值 | 尚未验证 | 见第 6.2 节；替换包名前不得写正式资产 |
| “银河奇异果”名称映射 | `AppRegistry` 无该名称条目；`com.qiyi.video` 显示名为“爱奇艺”；显式目标搜索可能得到错误包名 | 源码已确认 | 不改注册表；该缺口需单独评估 |
| 真机包名与占位值差异 | M5-A 快照显示银河奇异果实际包名为 `com.gitvdemo.video`，与占位 `com.qiyi.video` 不同；原始设计文档把 `com.gitvdemo.video` 描述为“早前推测值” | 真机现象已观察（归档证据）+ 源码已确认（注册表） | 见第 9 节 D-1；替换最终值前不得把任一值写成已确认正式包名 |
| 正式资产缺失 | `tv/src/main/assets/` 不存在，无 `辅助器/`、`键盘/` 目录 | 源码已确认 | 任何示例配置都属合成示例，不得当作真实应用能力 |
| 搜索关键词日志 | 失败日志可能包含搜索词，隐私保留策略未定 | 尚未验证（策略未定） | 仅本地诊断、限长、不长期保存；发布前按隐私要求审查 |
| 长度/超时数值 | 转换后长度、Extra/URI/Root 命令总长等均为设计侧暂定值，未经真机校准 | 尚未验证 | 先记录实测数据再评审调整，不因单点失败放宽全部限制 |
| M4 解析发生在入队前 | `InputEventProcessor` 直接调用 Parser 并构造 `CommandRequest`，与早期文档“调度层调用 Parser”表述不同 | 源码已确认 | 属既有架构口径差异，不属 E1 范围（`PROJECT_STATUS.md` 第 17 条） |

---

## 8. 调查事实与证据等级说明

本文统一使用以下五级标注。一项事实可以同时具备多个证据，但**必须写清验证范围**，不得因为某一层通过而推断另一层通过。

| 等级 | 含义 | 本文中的典型例子 |
|---|---|---|
| **源码已确认** | 通过当前项目源码（含测试与归档证据文件）直接核对，可定位到文件 | `RootShellGateway` 三方法、`MacroAction` 无 Delay、`REGISTERED_HELPER_SCHEMAS` 为空、`PinyinMatcher` 非汉字小写 |
| **独立测试已验证** | 通过 adb / shell / 独立测试验证，但**没有证明生产调用链可用** | T1 上 `adb shell su 0 runcon ... am start -n .../SearchActivity --es search_key ...` 启动成功 |
| **生产链路已验证** | 通过项目实际生产调用链验证 | 本文**没有任何一条**属于此等级；Root 按键注入的 T1 验证属 M5-D 范畴，且只覆盖 `input keyevent` |
| **真机现象已观察** | 在 T1 上观察到，但尚未充分确定实现原因 | `XYJ`/`xiyouji` 能搜到《西游记》、中文原文无结果、银河奇异果快照包名为 `com.gitvdemo.video`、首次 Root 授权超时 |
| **尚未验证** | 没有足够证据确认 | 普通 APP `startActivity()`、生产 `su -c` 路径、`am` 的 `--el`/`--ef`、`DPAD_CENTER` 提交效果、VK 键位与时序 |

补充约定：

- 原始设计文档中的“【源码事实】”对应本文“源码已确认”；“【已真机验证（央视频）】”在本文按行为拆分为“独立测试已验证（启动与 Extra 行为）+ 真机现象已观察（结果页）”；“【待真机确认】”对应“尚未验证”。
- **“搜索执行完成”不等于“搜索成功”**：即使动作全部发出且底层无错误，也只说明动作被接受，不能说明结果页出现目标影片。央视频的搜索结果是人工观察结论，不是执行器判定。
- 任何报告若写“搜索通过”，必须同时写明通过的是哪一层（配置加载 / 页面识别 / 关键词转换 / 动作执行 / 启动请求被接受 / 人工观察结果）。

---

## 9. 本轮定点核对记录与原文差异

### 9.1 核对范围

本轮只做定点核对（不做全项目复审、不重跑测试、不改代码），核对文件如下：

| 文件 | 核对内容 | 结果 |
|---|---|---|
| `automation/root/RootShellGateway.kt` | 接口方法、`RootShellAvailability` 枚举、`RootShellResult` 字段 | 与原文一致 |
| `automation/root/SuRootShellGateway.kt` | `shellQuote` 拼接、`su -c`、退出码标记、4 KiB 输出上限、轮询超时 + `destroy()` | 与原文一致 |
| `automation/executor/SuMacroRootKeyInjector.kt`（引用处） | 固定 argv、`ensureReady` 私有检查、生产装配位置 | 与原文一致（`AndroidMacroActionExecutor` 第 49 行） |
| `automation/helper/HelperResolver.kt` | 一次匹配、只读命中页、`definition=null` 语义、无跨页 | 与原文一致（构造参数表述见 D-2） |
| `automation/helper/PageMatcher.kt` | 0/1/多命中三态、ID 升序 | 与原文一致 |
| `automation/helper/PageConfigWhitelists.kt` | `REGISTERED_HELPER_SCHEMAS` 为空 | 与原文一致 |
| `automation/helper/PageConfigValidator.kt` | 根字段、`helpers` 四键、`NO_POSITIVE_MATCHER` | 与原文一致 |
| `automation/helper/PageConfigLimits.kt` | 50 页、256 KiB、`targets` 100/64、宏 20 步 | 与原文一致 |
| `automation/helper/PageConfigLoader.kt` | `reloadPackage`、失败保留旧副本 | 与原文一致 |
| `automation/macro/MacroBuilder.kt` | `buildSearchMedia` 分支、`genericSearch()` 两步且无提交键、两个拒绝点 | 与原文一致（调用点表述见 D-3） |
| `automation/macro/MacroAction.kt` | 8 种动作、无 Delay | 与原文一致 |
| `automation/macro/MacroLimits.kt` | `maxSteps` 上限来自 `PageConfigLimits` | 与原文一致 |
| `automation/executor/MacroTvCommandExecutor.kt` | `targetPackage != null` 直接交 MacroBuilder、观察一次、同一快照 | 与原文一致（含 D-3） |
| `automation/executor/AndroidMacroActionExecutor.kt` | gateway 便捷构造器内创建 | 与原文一致 |
| `automation/accessibility/AccessibilityServiceActionPerformer.kt` | `displayMetrics` 校验、越界判定、SetText 焦点输入框 + `ACTION_SET_TEXT` | 与原文一致 |
| `parser/pinyin/PinyinMatcher.kt` | 公开方法、汉字范围、多音字首读音、非汉字小写、`WITH_V`、`WITHOUT_TONE` | 与原文一致 |
| `parser/rules/AppRegistry.kt` | 7 条条目、`com.qiyi.video`=“爱奇艺”、无 `com.gitvdemo.video`、`packageVerified=false` | 与原文一致 |
| `dispatcher/CommandPolicy.kt`、`dispatcher/model/DispatcherConfig.kt` | `maxQueryLength=64`、`executionTimeoutMs=15000` | 与原文一致 |
| `app/AppContainer.kt`、`app/KeyTestCoordinator.kt`、`input/http/TvHttpServer.kt` | 共享 `MacroActionExecutor`、key-test 路径与独立 Mutex | 与原文一致 |
| `docs/evidence/m5-a/snapshots/*.json`、`docs/evidence/m5-a/README.md` | 银河奇异果快照 `packageName`、`activity=null`、采集日期 | 与原文**部分不一致**，见 D-1 |
| 目录核对 | `automation/search/`、`tv/src/main/assets/` 是否存在 | 均不存在，与原文一致 |

### 9.2 发现的差异

| 编号 | 原文记载 | 当前源码/证据表现 | 位置 | 处置 |
|---|---|---|---|---|
| **D-1** | 把 `com.gitvdemo.video` 描述为“早前被当作银河奇异果包名的**推测值**”（原文 §2.8、§11.1、E1-Q12、附录 B 均按此口径） | `docs/evidence/m5-a/snapshots/iqiyi_splash_ad.json`、`iqiyi_update_dialog.json`、`iqiyi_home.json` 的 `packageName` 均为 `com.gitvdemo.video`，采集于 2026-11-20 T1 真机；`docs/evidence/m5-a/README.md` 与 `PROJECT_STATUS.md` 遗留问题第 18 条同样记录“真机快照显示实际包名为 `com.gitvdemo.video`” | `docs/evidence/m5-a/`、`PROJECT_STATUS.md` 第 18 条 | **待确认差异**：两条记录的口径（“推测值” vs “真机实测值”）不能同时成立。本轮未重新采集/复核原始快照，因此仅登记差异，**不修改原文、不修改证据文件、不改变 `com.qiyi.video` 占位约定、也不推导新的包名结论**。需项目负责人确认快照来源应用是否确为银河奇异果后统一表述 |
| **D-2** | 原文 §2.5 将 `HelperResolver` 的请求写作 `HelperResolveRequest(HelperReference.Search, PageSnapshot, requiresPageSnapshot=true)` | 源码为具名参数 `HelperResolveRequest(helper, loadResult, packageConfig, snapshot, requiresPageSnapshot)`，还要求包级加载结果与包配置 | `automation/helper/HelperResolver.kt`、`HelperResolveRequest.kt` | 属**简化表述**，不构成事实错误；本文第 2.3 节按源码完整字段记录 |
| **D-3** | 原文 §2.1 表述 `MacroTvCommandExecutor` 在 `targetPackage == null` 时“观察一次页面、加载一次包级配置、解析 Search 辅助器并构建宏”；对快照不可用的中间分支未展开 | 源码在快照不可用时仍会调用 `MacroBuilder`，并把 `HelperResolveResult.PageMatchFailed(SnapshotUnusable)` 作为 `searchHelper` 传入，由 MacroBuilder 转成失败结果 | `automation/executor/MacroTvCommandExecutor.kt`（第 58～76 行） | 属**细节省略**，失败语义与原文结论一致；本文不展开该分支，只在需要时引用源码位置 |

### 9.3 无法确认的事实

以下事项本轮**无法确认**，本文不做任何推测，均保留为待确认：

1. 银河奇异果的真实安装包名（`com.qiyi.video` 为占位值；`com.gitvdemo.video` 的来源应用身份需 D-1 确认后才有结论）。
2. 央视频搜索 Activity 的导出状态与 `Context.startActivity()` 可用性。
3. 生产 `SuRootShellGateway` 执行 `am start` 的实际行为。
4. 中文原文关键词在央视频无结果的具体原因。
5. 银河奇异果及其余应用的全部搜索能力（Activity、Extra、Deep Link、键盘布局、提交行为）。
6. 所有长度/超时/动作数暂定值在 T1 上的实际可行性。

---

## 10. 与其他文档的关系

| 文档 | 关系 |
|---|---|
| [`M5_E1_Enhanced_Search_Design.md`](M5_E1_Enhanced_Search_Design.md) | 本文的事实来源；原文件**未被修改、未移动、未重命名**。原文中的架构决策、Schema、执行流程、测试矩阵与修订历史不在本文范围 |
| `M5_E1_Enhanced_Search_Design_V2.md` | 尚未创建；设计决策与契约以该文件为准，本文只提供事实输入 |
| [`M5_Architecture.md`](M5_Architecture.md)、[`M5_Schema_v1.md`](M5_Schema_v1.md) | 现有架构与冻结 Schema 的权威描述；本文只引用与搜索相关的事实，不改写其内容 |
| [`PROJECT_STATUS.md`](PROJECT_STATUS.md) | 动态状态唯一入口；本文不写入进度、不改动该文件 |
| `AGENTS.md`、`AndroidTV_VoiceAssistant_DevelopmentSpec.md` | 长期约束文档；本文不修改，只按其中规则记录事实边界 |
| `docs/evidence/m5-a/`、`docs/evidence/m5-d4-rootkey/` | 真机证据归档；本文引用但不修改 |

**本次任务边界声明**：本次只新建本文档；未修改任何生产代码、测试代码、`AGENTS.md`、开发大纲、`PROJECT_STATUS.md` 或原始 E1 设计文档；未创建另外三份拆分文档；未运行 Gradle 构建、单元测试或 lint；未连接 T1。
