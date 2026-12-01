# M5-E1：Enhanced Search 架构与配置设计（V2）

> 阶段：M5-E1（Enhanced Search 设计）
> 日期：2026-12-01
> 文档性质：M5-E1 **主设计文档**；E2～E7 的实施以本文件为主要设计依据
> 状态：待项目负责人冻结评审；**未实现任何代码，E2 未开始**
> 目标设备：斐讯 T1，Android 7.1.2 / API 25；最低兼容 Android 7.0 / API 24
> 依据：`AGENTS.md`、[AndroidTV_VoiceAssistant_DevelopmentSpec.md](AndroidTV_VoiceAssistant_DevelopmentSpec.md)、
> [M5_Architecture.md](M5_Architecture.md)、[M5_Development_Plan.md](M5_Development_Plan.md)、
> [M5-E_Plan.md](M5-E_Plan.md)、[M5_Schema_v1.md](M5_Schema_v1.md)、
> [M5_E1_Source_Investigation.md](M5_E1_Source_Investigation.md)、当前真实源码
>
> **本版最重要的一处修订**：重新加入「当前页面没有专用 Search Helper 时的**内置通用搜索**分支」。
> 该分支是独立的内置基础能力，**不属于四种专用搜索方式、不属于跨页面 Helper 继承、也不是专用搜索失败后的自动回退**。
> 这是对旧版第四轮「无 Search Helper 一律失败、不调用 `MacroBuilder.genericSearch()`」决策的明确修订（原因见 §0.3）。
>
> **本文与旧版的关系**：[M5_E1_Enhanced_Search_Design.md](M5_E1_Enhanced_Search_Design.md) 保留为历史记录，
> **不修改、不删除、不再作为 E2～E7 的实施依据**。两者冲突时以本文件为准。
>
> **第二轮定点修订（配置状态调用顺序统一）**：把 `CONFIG_MISSING` / `CONFIG_INVALID` / `CONFIG_LOADED` 三种
> 配置加载状态下的**实际调用顺序**写进全文每一个相关位置（§0.4、§3.2、§5.2、§5.3、§5.4、§5.5、§5.9、§14.2、§15、§16）。
> 唯一权威顺序是：**观察一次 → 解析目标包 → 前台包一致性检查 → 加载配置一次 → 按加载状态分支**；
> 只有 `CONFIG_LOADED` 才调用 `HelperResolver`（其内部执行恰好一次 `PageMatcher`），
> `CONFIG_MISSING` 与 `CONFIG_INVALID` **既不调用 `HelperResolver`，也不执行 `PageMatcher`**。
> 本轮只统一调用顺序与表述一致性，不改变 §0.3 的能力修订结论，也不改变任何已冻结契约
> （四种 method、页面级 Helper 原则、通道不降级、两条 `GENERIC` 路径不合并等）。

---

## 0. 文档说明与设计结论

### 0.1 文档职责与引用关系

| 文档 | 唯一职责 | 本文如何使用 |
|---|---|---|
| 本文件 `M5_E1_Enhanced_Search_Design_V2.md` | Enhanced Search 的目标、架构、配置契约、执行规则、阶段边界 | E2～E7 实施与评审依据 |
| [M5_E1_Source_Investigation.md](M5_E1_Source_Investigation.md) | 现有源码与真机**事实**（不含设计决策） | 事实来源；本文只引用与设计直接相关的结论 |
| `M5_E_Test_Plan.md`（**尚未创建**） | 完整测试矩阵、用例编号、T1 操作步骤 | 本文只给验收方向，不复述用例 |
| `M5_E1_Change_History.md`（**尚未创建**） | 逐轮修订记录与决策变更原因 | 本文只保留必要的一处修订说明（§0.3） |

本文可以引用上述文档，但**不依赖它们才能理解核心架构与实施规则**。

### 0.2 证据标签

| 标签 | 含义 |
|---|---|
| **【源码事实】** | 本次在仓库源码/测试/证据文件中直接核对到的行为，可定位到文件 |
| **【已确定设计】** | 已确定、本文据此冻结的契约；E2 起按此实现 |
| **【设计判断】** | 为填补已确定设计之外的缺口而提出的最小方案，需评审通过后实施 |
| **【待真机确认】** | 当前没有 T1 实测证据，必须后续采集；不得写成已实现/已验证 |
| **【第一版暂定安全值】** | 第一版初始长度/数量/超时边界，**不是永久架构契约**，E2～E7 用真机测试校准（§13） |

### 0.3 对旧版第四轮决策的修订（本版唯一实质变更）

旧版第四轮的结论是：当前页没有 `helpers.search` 时一律 `SEARCH_CONFIG_MISSING`，
`MacroBuilder.genericSearch()` 保留代码但不得再作为 SearchMedia 的路径。本版**撤销该结论**，理由如下：

1. **通用能力不等于专用配置。** 页面级辅助器原则要禁止的是「借用其他页面的专用能力」，
   而内置通用搜索不读取任何页面的 `helpers`，因此不违反该原则。
2. **"没有专用配置就没有专用能力"被误读成"没有专用配置就一律失败"。** 前者是能力边界，后者是能力缺失；
   把两者等同，会让所有尚未编写页面 JSON 的普通应用完全失去搜索能力，与 M5-E「配置驱动、渐进适配」的目标冲突。
3. **旧版担心的是「静默回退掩盖配置错误」，该风险可以用更精确的规则消除**，不需要取消整个能力：
   配置无效、页面未匹配、页面冲突、专用执行失败都**不进入**通用分支（§5.3 决策矩阵）。
4. **通用搜索有真实的能力上限**，必须写成独立分支而不是第五种 method：它不消费 `queryFormat`、
   不提交搜索、不验证结果、只认「唯一一个含"搜索"字样的可见可点控件」。把它塞进 `method` 枚举会
   让配置作者误以为它能被配置、能被调参。

因此本版把搜索能力明确分成两类（§5.1）：
**A. 专用配置搜索**（四种 method）与 **B. 内置通用搜索**（无配置、无 method、无参数）。

**未改变的部分**：四种 method 及其执行方式、页面级辅助器原则、`EXPLICIT_INTENT`/`DEEP_LINK` 仍需页面匹配、
不适用字段严格拒绝、Root 复用既有三方法、`DPAD_CENTER` 专用提交键、非 T9 直接字符键盘、
坐标与 Tap 同源、全部长度/超时数值、央视频实测事实、银河奇异果占位包名约定。

### 0.4 设计结论摘要（完整决策见 §16.1）

1. Enhanced Search 只做四件事：选能力 → 转关键词 → 执行 → 报结果；**不判断是否搜到、是否播放**（§3.1、§12.3）。
2. 搜索能力分两类：专用配置搜索（四 method）与内置通用搜索；**通用搜索不是第五种 method**（§5.1）。
3. 一次任务只做一次页面快照、一次目标包解析、一次前台包一致性检查、一次配置加载、**一次路由决策**；
   配置加载后**立即按状态分支**：`CONFIG_MISSING` → `GENERIC`、`CONFIG_INVALID` → `FAIL`，两者**都不调用
   `HelperResolver`、都不执行 `PageMatcher`**；只有 `CONFIG_LOADED` 才调用 `HelperResolver` 一次，由它内部执行
   **恰好一次** `PageMatcher`（§3.2、§5.2、§5.3、§5.4）。
4. 路由三值：`DEDICATED` / `GENERIC` / `FAIL`；触发依据是**配置状态，不是执行结果**（§5.3、§5.9）。
5. 通用搜索**有且只有两个触发入口**，且二者是两条**不同路径**：包级配置缺失（`CONFIG_MISSING`，**不调用
   `HelperResolver`、不经过 `PageMatcher`**）与本页唯一命中但未声明 `helpers.search`（`Matched(def=null)`，
   **已经过 `HelperResolver` 与一次 `PageMatcher`**）；其余一律失败（§5.5）。
6. 通用搜索复用 `MacroBuilder` 既有能力，固定不提交、固定不转换关键词（§5.6、§5.8）。
7. 目标包必须等于当前前台包；**任何情况都不自动启动或操作另一个应用**（§5.7）。
8. 四种 method 都必须先完成页面匹配（在 `CONFIG_LOADED` 之后、唯一命中的那一页）；Root 只是 Intent/DeepLink 通道，不互相降级（§6、§10.1）。
9. 成功语义固定 `goalVerified=false`、`searchResultVerified=false`（§12.3）。
10. 关键源码事实：`helpers.search` 子 Schema 未注册、`PageSnapshot.activity` 恒 `null`、`pinyin4j` 无首字母接口（§2.2、§2.7、§2.8）。

---

## 1. 目标、范围与非目标

### 1.1 目标

1. 统一入口在**配置加载成功且页面唯一命中**时读取**该页面**的 Search 配置；当前页确定没有专用 Search 时按明确规则使用内置通用搜索（§5.5）。
2. 支持四种确定搜索方式与内置通用搜索分支，两条路径的触发条件、能力边界互不重叠。
3. 支持关键词三种转换（原文/拼音首字母/拼音全拼），仅作用于专用配置路径。
4. 支持 APP 与 ROOT 两种 Intent 执行通道，通道不自动切换。
5. 配置驱动：不在 Kotlin 中为单个应用硬编码 Activity、Extra、键盘坐标。
6. 失败原因可区分、可定位；不自动回退、不自动重试、不判断搜索成功。
7. 为 E2～E7 定义可执行的阶段边界与验收方向。

### 1.2 非目标（明确排除）

- 修改 M4 `IntentParser`、`VoiceIntent`、`SearchMedia` 结构、`AppRegistry`、`PinyinMatcher` 现有行为。
- 修改 M5-A 页面观察模型、M5-B Schema v1 核心字段 / Loader 选源 / PageMatcher 匹配语义。
- 重构 M5-C `HelperResolver`、`MacroBuilder` 宏机制；重构 M5-D `DefaultMacroExecutor` / `MacroActionExecutor` / `AndroidMacroActionExecutor`。
- 修改已验收的 Root 按键、音量、返回、主页路径；修改 SELinux 模式或加宽策略。
- 搜索结果识别、结果页判定、选片、选集、播放、播放状态验证。
- OCR / 截图识别 / 视觉识别 / `uiautomator dump` 作为运行时观察。
- **T9 九宫格多击、候选词选择、预测输入、中文 IME 候选栏**（`VIRTUAL_KEYBOARD` 第一版只支持直接字符键盘）。
- 自动推断/切换键盘布局、OCR 识别键位、多档案自动回退。
- 候选策略列表、失败后自动尝试另一方式、失败后自动切通用搜索。
- 手机伴侣键盘坐标采集工具 / 专用 Skill / 坐标拾取器。
- 在 E1 阶段新增正式 `辅助器/` 或 `键盘/` 资产（本文件只给格式与合成示例）。

### 1.3 术语

| 术语 | 含义 |
|---|---|
| 专用配置搜索 | 由当前页 `helpers.search` 决定，`method` 四选一 |
| 内置通用搜索 | 确定当前页没有专用 Search 时使用的基础能力；无配置、无 method、无参数 |
| 搜索路由（route） | `DEDICATED` / `GENERIC` / `FAIL`；**不是** method |
| 搜索方式（method） | `GENERAL` / `EXPLICIT_INTENT` / `DEEP_LINK` / `VIRTUAL_KEYBOARD` |
| 执行通道（execution） | `APP` / `ROOT`；仅对 Intent / Deep Link 有效 |
| 关键词转换（queryFormat） | `ORIGINAL` / `PINYIN_INITIALS` / `PINYIN_FULL`；仅专用配置路径使用 |
| 键盘档案 | 独立 JSON，描述某应用虚拟键盘的归一化按键坐标（仅直接字符键） |
| 配置状态（configState） | `DEDICATED_PRESENT` / `PAGE_HELPER_ABSENT` / `PACKAGE_CONFIG_MISSING` / `CONFIG_INVALID` / `PAGE_UNMATCHED` / `PAGE_CONFLICT`；`PACKAGE_CONFIG_MISSING` 与 `CONFIG_INVALID` 由**配置加载器直接得出**（此时不调用 `HelperResolver`），其余由 `HelperResolver`（`CONFIG_LOADED` 之后）得出（§5.2、§5.3） |
| 搜索执行完成 | 已按固定顺序发出动作/启动请求，底层无明确错误；**不等于搜到结果** |
| 页面级辅助器原则 | 同应用多页面各自独立声明 helpers；禁止跨页借用、扫描、继承、覆盖、合并、默认回退 |
| Targets 集合 | `helpers.targets` 每页一个对象，内部按原始目标名可含多个目标定义，名称唯一 |

---

## 2. 必要的现有架构与源码事实

> 本节只保留**直接影响设计**的事实。完整清单与文件位置见 [M5_E1_Source_Investigation.md](M5_E1_Source_Investigation.md)。

### 2.1 处理链路（搜索相关部分）

```text
输入来源 → 统一输入事件 → InputEventProcessor（校验 + M4 解析）
  → CommandDispatcher（队列/串行/整体 15s 超时）
  → MacroTvCommandExecutor（SearchMedia 唯一编排点）
  → MacroBuilder / MacroExecutor / MacroActionExecutor
      ├─ Accessibility（Tap / SetText / PressKey / Back / Home）
      ├─ Android 原生（音量 / LaunchApp）
      └─ Root（SuMacroRootKeyInjector 按键注入；RootShellGateway）
```

- **【源码事实】** `InputEventProcessor.process()` 依次做校验 → `parser.parse()` → `dispatcher.submit()`：解析在入队前完成，调度层不反向调用 Parser（与 `AGENTS.md` §4 一致）。搜索模块不参与这一层。
- **【源码事实】** `MacroTvCommandExecutor` 是 SearchMedia 唯一已有的编排点；`HelperResolver` 只做提取；`MacroBuilder` 只构建；`MacroExecutor` 只按顺序执行。

### 2.2 配置、校验与匹配

| 事实 | 说明 |
|---|---|
| 页面配置根字段只允许 `schemaVersion/page/helpers/macros`，未知字段拒绝 | 单页校验 |
| `helpers` 只允许 `targets/search/player/numbering` | 四键白名单 |
| 每个页面必须有正向匹配条件（`activity` 非空或 `containsAny/containsAll/nodeConditions` 至少一个非空） | 否则 `NO_POSITIVE_MATCHER` |
| `REGISTERED_HELPER_SCHEMAS` 当前为空 | 任何非空 `helpers.search` 都被拒绝为 `HELPER_SCHEMA_UNAVAILABLE` |
| 默认/用户配置按 `(packageName, page.id)` **整文件**选源替换，不做字段级合并 | 每包原子发布，失败保留旧完整副本 |
| `PageMatcher` 对同包全部页面一次求值：0 命中 `Unmatched`、1 命中 `Matched`、多命中 `Conflict` | 无优先级消解 |
| 结构上限：单文件 256 KiB、每包 50 页、`targets` 每集合 100 项、目标名 1～64、宏 20 步 | 既有常量 |

- **【源码事实】** 配置链路已具备"同应用多页面、每页独立 helpers"的容器与数据边界（`PackagePageConfig.pages`/`page(pageId)`）；但**结构支持 ≠ 业务可用**——除空容器外所有业务 Helper 子 Schema 未注册。

### 2.3 `HelperResolver` 的结果语义（必须逐项区分）

| 结果 | 触发 | 语义 |
|---|---|---|
| `NotFound` | Loader `CONFIG_MISSING`（**本版路由不取此路径**，见下方第 2 条） | 该包**没有**任何页面配置 |
| `InvalidConfig` | Loader `CONFIG_INVALID`（**本版路由不取此路径**） | 配置存在但无效或加载失败 |
| `UnsupportedConfig` | `CONFIG_INVALID` 且原因含 `HELPER_SCHEMA_UNAVAILABLE`（**本版路由下退化为配置加载期的原因码**） | 辅助器结构在本版本未注册 |
| `Matched(page, definition=null)` | 页面唯一命中，该页无请求的辅助器 | **当前页没有**该专用能力 |
| `Matched(page, definition!=null)` | 页面唯一命中，该页有该辅助器 | 使用当前页专用配置 |
| `PageMatchFailed` | 零命中 / 冲突 / 快照不可用 / 包名不一致 | 未能唯一确定当前页 |
| `SnapshotNotRequired` / `Error` | 调用方未要求快照 / 不可归类异常 | 不得视为成功或配置缺失 |

- **【源码事实】** `NotFound` 与 `Matched(definition=null)` 是两种不同状态，**不得归并**；本文用 `configState` 区分它们（§5.3），而不是合并成"没有专用配置"。
- **【已确定设计】** 本版路由**不通过调用 `HelperResolver` 去发现"整包没有配置"**：包级 `CONFIG_MISSING` 在配置加载后直接分流到 `GENERIC`，
  此时**不调用 `HelperResolver`**、`PageMatcher` 也不执行（§5.3 第 5 行、§5.4）。`CONFIG_INVALID` 同理：直接失败，不调用 `HelperResolver`。
  因此 `NotFound` / `InvalidConfig` / `UnsupportedConfig` 这三个结果在**本版路由的正常路径下不会被实际取到**，它们只保留为
  `HelperResolver` 自身契约的既有语义（`NotFound` 用于理解"整包无配置"这一事实的来源；`InvalidConfig`/`UnsupportedConfig`
  在 `CONFIG_LOADED` 之后若被防御性返回，一律按 `FAIL SEARCH_CONFIG_INVALID` 处理，不得进入 `GENERIC`）。
- `NotFound` **绝不表示**"页面已匹配、但该页没有 `Search Helper`"——后者只能由 `Matched(definition=null)` 表达。

### 2.4 `MacroBuilder` 现状（含两个旧拒绝点）

**【源码事实】** 当前行为：

1. 拒绝空白 query、ISO 控制字符。
2. **拒绝非空 `targetPackage`（`UNSUPPORTED_TARGET_PACKAGE`），且在观察页面之前**。
3. 依赖调用方传入 `searchHelper`，缺失即 `SEARCH_CONTEXT_MISSING`。
4. `NotFound` 与 `Matched(definition=null)` → 进入 `genericSearch()`（**既有代码行为**；本版路由下 `NotFound`
   不会在搜索流程中出现，因为 `CONFIG_MISSING` 根本不调用 `HelperResolver`，见 §2.3、§5.3 第 5 行）。
5. `Matched(definition!=null)` → 恒定失败 `SEARCH_HELPER_UNSUPPORTED`（子 Schema 未注册），不回退通用入口。
6. `genericSearch()`：从可见、启用、自身或祖先可点击、bounds 可算中心的节点中找 `text`/`contentDescription` trim 后**包含字面量"搜索"**的控件，必须**恰好 1 个**，否则 `SEARCH_ENTRY_NOT_FOUND` / `SEARCH_ENTRY_AMBIGUOUS`；成功只生成 `Tap(入口中心) → SetText(完整 query)` **两步**，**不追加任何提交键**，不消费 `queryFormat` 或任何提交配置，不 trim/改写 query；快照不可用或包名不一致明确失败。

**【源码事实】** 因此当前代码在 `targetPackage == null` 时**已经**能为 `NotFound` / `Matched(definition=null)` 构建通用搜索宏；
但 `targetPackage != null` 时在观察页面前就失败。**"通用搜索可用于显式目标包（且等于前台包）"是本版新增的适用范围，不是既有能力。**

### 2.5 动作与执行能力

| 事实 | 影响 |
|---|---|
| `MacroAction` 只有 `Tap/SetText/PressKey/Back/Home/SetVolume/AdjustVolume/LaunchApp`，**没有 Delay** | 无法表达分步等待 |
| 宏最多 20 步、构建后不可变、失败不返回部分宏 | 逐字符输入可能超出 20 步 |
| `DefaultMacroExecutor` 顺序执行、动作间读一次全局间隔、失败即停、取消透传、不重试/不重新观察 | 搜索复用该语义 |
| 成功固定 `goalVerified=false`、`macroOutcome=actions_completed` | 结果语义唯一来源 |
| 全局动作间隔默认 300ms，范围 0～2000ms | 搜索步骤节奏 |

### 2.6 Root 端口

- **【源码事实】** `RootShellGateway` 只有三项能力：`checkAvailability()`（`AVAILABLE/DENIED/SU_NOT_FOUND/UNKNOWN`）、`hasCommand(name)`、`execute(argv, timeoutMs)`。
- **【源码事实】** `SuRootShellGateway` 把 argv 逐项 `shellQuote` 拼成单条命令，再 `ProcessBuilder("su","-c",command)`；追加退出码标记 `__MSD_ROOT_EXIT=$?`；输出上限 4 KiB；超时轮询 `exitValue()` 后 `destroy()`。
- **【源码事实】** 引用转义最坏可把单参数放大约 4 倍（全单引号值）。
- **【源码事实】** 生产装配中 gateway 实例在 `AndroidMacroActionExecutor` 便捷构造器内部创建；Root 通道目前**只用于按键注入**，`am start` 从未经生产 gateway 执行。

### 2.7 拼音封装

- **【源码事实】** `pinyin4j 2.5.1`，仅 `:tv` 依赖，封装为 `parser/pinyin/PinyinMatcher`。
- **【源码事实】** 有 `syllables()`/`pinyinString()`；**没有**首字母公开方法；非汉字也会被 `lowercaseChar()`；仅 `0x4E00..0x9FFF` 视为汉字；无长度上限、无失败结果类型。

### 2.8 页面快照

- **【源码事实】** `PageSnapshot` 含 `packageName/nodes/stable/recognitionError/observedAtMs/source/confidence`；`activity` 可空且当前**恒为 null**。
- **【源码事实】** `AccessibilityPageObserver.observe()` 在 IO 线程取纯数据快照，失败以 `recognitionError` 表达，不抛异常。
- **【真机现象已观察】** `uiautomator dump` 会压制无障碍服务约 1 秒，不得作为运行时并行观察手段。

### 2.9 应用调查结论（只保留影响设计的事实）

**央视频** — 【独立测试已验证 + 真机现象已观察，项目负责人提供，本轮未复现】

| 项 | 值 |
|---|---|
| 真实包名 | `com.newtv.cboxtv` |
| 搜索 Activity | `com.newtv.cboxtv.plugin.search.SearchActivity` |
| Extra | `search_key`（string） |
| 关键词 `XYJ` / `xiyouji` | 能搜到《西游记》（**人工观察**） |
| 关键词 `西游记` | **没有**得到搜索结果（原因未确定） |

**尚未验证**：普通 APP `Context.startActivity()`、生产 `su -c` 路径与实测 `adb shell su 0 runcon ...` 的等价性、配置驱动 Intent 完整链、中文无结果的根因。

**银河奇异果** — 【待真机确认】搜索能力无任何实测记录。开发占位包名暂用 `com.qiyi.video`（**临时占位、非确认值**，由项目负责人手动替换；不修改 M4 `AppRegistry`，该条目显示名为"爱奇艺"）。

- **【证据不一致，待人工确认】** `docs/evidence/m5-a/snapshots/iqiyi_*.json`（T1 真机 2026-11-20）记录的 `packageName` 是 `com.gitvdemo.video`，与占位值 `com.qiyi.video` **不能同时成立**。本文件按项目负责人指定继续使用 `com.qiyi.video` 作占位，**不据此推断真实包名**，也不把它写成已验证值；差异登记为 E1-Q12，进入 E6 前必须由项目负责人确认最终包名。

---

## 3. Enhanced Search 总体架构

### 3.1 定位

Enhanced Search 位于**调度层与单动作执行能力之间**，是 `SearchMedia` 的搜索业务实现。

负责：
1. 按一次页面快照与一次配置加载状态，决定本次搜索走**专用配置**还是**内置通用**分支
   （先按配置加载状态分支，页面匹配只在 `CONFIG_LOADED` 之后发生）。
2. 转换搜索关键词（仅专用配置路径）。
3. 按确定的 method 执行固定步骤；或按通用分支执行固定两步。
4. 返回结构化结果与可区分的失败原因。

不负责：NL 意图解析、队列/确认/取消、底层 Tap/SetText/PressKey/Intent/Root 实现、结果页判定、选片/选集/播放。

### 3.2 分层与路由图

```text
M4 SearchMedia(query, targetPackage?)
        │
        ▼
CommandDispatcher（队列/串行/15s 整体超时，保持不变）
        │
        ▼
MacroTvCommandExecutor（既有编排点；E2 在此接入新路由）
        │
        ├─① PageObserver.observe()                         一次
        ├─② 目标包 = action.targetPackage ?: snapshot.packageName
        │      └─ 前台包一致性检查：显式包 ≠ 快照包 → 直接失败（不启动、不切换、不观察其他应用）
        └─③ PageConfigLoader.reloadPackage(目标包)           一次
              └─ 立即按配置加载状态分流（**唯一分流点**；本步的两个非 LOADED 分支都不做任何页面匹配）
                 ├─ CONFIG_INVALID ─▶ **不调用 HelperResolver**，**不执行 PageMatcher**
                 │                     └─ 路由 = FAIL（SEARCH_CONFIG_INVALID）
                 ├─ CONFIG_MISSING ─▶ **不调用 HelperResolver**，**不执行 PageMatcher**
                 │                     └─ 路由 = GENERIC（configState = PACKAGE_CONFIG_MISSING）
                 └─ CONFIG_LOADED  ─▶ ④ HelperResolver.resolve(Search, 同一快照) 一次
                                        （内部恰好一次 PageMatcher；本图唯一的解析入口）
                                          ├─ PageMatchFailed(Unmatched/Conflict/快照/包名) ─▶ 路由 = FAIL
                                          ├─ 防御性 InvalidConfig / UnsupportedConfig ─▶ 路由 = FAIL
                                          ├─ Matched(definition = null) ─▶ 路由 = GENERIC
                                          │                                configState = PAGE_HELPER_ABSENT
                                          └─ Matched(definition != null) ─▶ 路由 = DEDICATED
                 │
                 ▼（以上分支已定出唯一路由，交统一入口）
        EnhancedSearchCoordinator（新，统一入口 / 路由 / 结果映射 / 日志）
                 │
                 ├─ 路由 = FAIL ─────────────▶ 明确失败（配置无效/未匹配/冲突/快照不可用/目标包不符）
                 │
                 ├─ 路由 = DEDICATED ────────▶ SearchConfigParser（类型化当前页 Search）
                 │        ├─ GENERAL            → GeneralSearchExecutor
                 │        │                        Tap(entry) → SetText(converted) → [submit] PressKey(DPAD_CENTER)
                 │        ├─ EXPLICIT_INTENT    → ExplicitIntentSearchExecutor
                 │        │                        └─ SearchLaunchChannel：APP startActivity / ROOT am start -n
                 │        ├─ DEEP_LINK          → DeepLinkSearchExecutor
                 │        │                        └─ SearchLaunchChannel：APP ACTION_VIEW / ROOT am start -a VIEW -d
                 │        └─ VIRTUAL_KEYBOARD   → VirtualKeyboardSearchExecutor
                 │                                 Tap(entry) → [Tap(switch)] → [wait] → Tap(key)… → [Tap(submit)]
                 │
                 └─ 路由 = GENERIC ──────────▶ GenericSearchBranch（无配置、无 method、无参数）
                          ├─ 入口：场景 A（`CONFIG_MISSING`，**未调用 HelperResolver**）
                          │      或 场景 B（`Matched(def=null)`，**已调用一次 HelperResolver**）
                          ├─ 关键词：原文，不做 queryFormat 转换
                          ├─ MacroBuilder 通用入口：快照内恰好 1 个可见"搜索"入口
                          │     0 个 → SEARCH_ENTRY_NOT_FOUND；≥2 个 → SEARCH_ENTRY_AMBIGUOUS
                          │     1 个 → Macro[Tap(入口中心), SetText(query)]（固定 2 步，无提交键）
                          └─ MacroExecutor 顺序执行（既有语义）
```

- `DEDICATED` / `GENERIC` 是**互斥**的两条能力路径，由图在**执行前**一次性确定（§5.4）。
- `GENERIC` 不是 `DEDICATED` 任何分支的后续步骤，图中不存在从专用执行失败指向通用搜索的箭头。
- `PageMatcher` 只在 `CONFIG_LOADED` 之后执行一次；`CONFIG_MISSING` 的通路从配置加载**直接**进入 `GENERIC`，
  图中不存在从该状态指向页面匹配的箭头。`GENERIC` 的两个入口都不是"页面匹配失败"。
- `HelperResolver` 在图中只有一个入口（`③` 的 `CONFIG_LOADED` 分支，标号 `④`）：调用次数为 **0 或 1 次**；
  `PageMatcher` 同理（`CONFIG_MISSING` / `CONFIG_INVALID` 为 0 次，`CONFIG_LOADED` 为 1 次）。
  本图编号与 §5.4（①观测 ②目标包 ③加载 ④解析）及 §15（第 1～4 步）完全对齐。

### 3.3 关键边界

- **【已确定设计】** 单次任务：不重新观察、不重新匹配、不重新生成步骤、不自动重试、不切换方式、不切换通道。
- **【已确定设计】** 不改写用户意图：M4 输出什么就执行什么；搜索只在当前页面执行，不自动启动影视应用（`LaunchApp` 是另一意图）。
- **【已确定设计】** 路由由**配置状态**决定，不由执行结果决定；这是"通用搜索不是失败回退"的结构性保证（§5.9）。
- **【已确定设计】** 专用配置优先：当前页有 `helpers.search` 时**只**按它执行，不可能落到通用分支。
- **【已确定设计】** 页面匹配与 Helper 解析都是**有条件的前置步骤**：`CONFIG_MISSING` 与 `CONFIG_INVALID` 在页面匹配**之前**
  就已分流，且**都不调用 `HelperResolver`**；只有 `CONFIG_LOADED` 才需要"唯一匹配 + 本页 Helper"。
  因此 `GENERIC` 有两个入口，但**都不是**"页面匹配失败后的兜底"。

### 3.4 复用清单

| 复用对象 | 用途 | 是否改动 |
|---|---|---|
| `PageObserver` / `PageSnapshot` | 唯一页面观察 | 不改 |
| `PageConfigLoader` / `PageConfigSnapshot` | 配置选源与原子发布 | 不改 |
| `PageMatcher` | 唯一页面匹配 | 不改 |
| `HelperResolver` | 提取当前页 Search AST | 不改 |
| `MacroBuilder.genericSearch()` 逻辑 | 通用分支的入口发现与 `Tap+SetText` 构建 | **仅新增一个公开入口，函数体不变**（§14.2） |
| `MacroExecutor` / `MacroActionExecutor` | 顺序执行 / 单动作 | 不改 |
| `RootShellGateway` | Root 通道 | 不改 |
| `CommandDispatcher` | 串行域与整体超时 | 不改 |

---

## 4. 页面级 Search Helper 配置原则

### 4.1 八条原则（适用于全部辅助对象）

1. 一个应用包目录下**可以有多份**页面配置。
2. 每份页面 JSON **独立声明自己的 `helpers`**。
3. 同一应用的不同页面**可以分别声明**同类型辅助对象（`search`/`targets`/`player`/`numbering` 及未来类型），配置与执行方式可不同。
4. 每个页面内部，每种辅助对象**暂时最多一个**。
5. 当前页面匹配成功后，**只读取该页面自己的**辅助对象配置。
6. 当前页面没有声明某种辅助对象时，**该页面就没有该专用辅助能力**。
7. 不同页面的同类型辅助对象可以使用不同配置、参数和执行方式。
8. 第一版**不设计**应用级默认配置、跨页面继承、覆盖或自动合并机制。

### 4.2 `targets` 是集合，不是单个目标

- `helpers.targets` 是**每页一个集合对象**；集合内部按 M4 保留的原始目标名可声明**多个**目标定义，名称必须唯一。
- 现有上限沿用 M5-B：每集合 100 项、键 1～64 字符；按原始目标名精确、区分大小写匹配，不提供别名或通配。
- **"每页每种辅助对象最多一个"不代表"每页只能有一个 target"。**
- 同一页面重复同键由 `StrictJsonParser` 报 `JSON_DUPLICATE_KEY`。

### 4.3 配置选源 ≠ 辅助器继承

| 概念 | 规则 | 允许 |
|---|---|---|
| 跨页面继承/覆盖/字段合并 | 不同 `page.id` 的 helpers 永不互相继承、覆盖或合并 | 禁止 |
| 应用级默认 Helper | 不存在应用级 Search/Targets/Player/Numbering 默认对象 | 禁止 |
| 当前页缺少 Helper 时借用其他页 | 只读唯一命中页；缺失即"该页无此专用能力" | 禁止 |
| 同页默认 → 用户整文件替换 | 用户同键文件完整替换默认同键页，不继承其字段 | 允许（M5-B 既有选源） |
| 用户文件损坏/校验失败 | 不回退默认同页；该包本次更新失败并保留旧副本 | M5-B 既有行为 |

- 本节不修改 `PageConfigLoader` 的选源、原子发布、旧副本保留语义。
- **不因为当前页面没有 Search Helper 就从其他页面或应用级默认"补一个 Search"。**

### 4.4 与通用搜索分支的关系

- "当前页没有专用 Search 能力"**不等于**"没有搜索能力"：后者由内置通用搜索承担（§5），它不是任何页面的配置。
- 通用分支**不读取任何 `helpers`**，因此不构成跨页借用，也不破坏 §4.1 第 5/6/8 条。
- 若某个页面需要与通用分支不同的行为（提交、拼音、指定入口坐标），正确做法是**在该页显式声明 `helpers.search`**，而不是给通用分支加参数。

---

## 5. Search 配置选择与内置通用搜索分支

> 本章是本次修订的核心。任何流程图、错误码表、阶段任务都不得与本章冲突。

### 5.1 两类搜索能力

| 维度 | A. 专用配置搜索 | B. 内置通用搜索 |
|---|---|---|
| 配置来源 | 当前页 `helpers.search` | **无配置** |
| 是否 method | 是，四选一 | **不是**；不进入 `method` 枚举 |
| 是否需要页面 JSON | 是 | 否 |
| 是否需要页面唯一匹配 | 是（四种 method 都必须，且在 `CONFIG_LOADED` 之后） | 场景 A 不需要（未调用 `HelperResolver`）；场景 B 需要一次唯一匹配（由 `HelperResolver` 内部完成） |
| 是否转换关键词 | 是（`queryFormat`） | **否**，固定原文 |
| 是否可提交 | `GENERAL`/`VIRTUAL_KEYBOARD` 可配 `submit` | **否**，固定不提交 |
| 入口来源 | 配置的 `entry` 坐标，或 Intent/DeepLink | 快照内唯一"搜索"控件 |
| 触发条件 | 当前页有 `helpers.search` | 场景 A：整包无配置（`CONFIG_MISSING`，**不调用 `HelperResolver`**、不做页面匹配）；场景 B：本页未声明 `helpers.search`（`Matched(def=null)`，已调用 `HelperResolver` 一次）（§5.5） |
| 失败是否切换 | 否 | 否 |

**两类能力不是五种可配置 method。** 内置通用搜索**不应**被写入 `helpers.search.method`，也不应被伪装成某种配置值（如 `"GENERIC"`/`"AUTO"`）。

### 5.2 路由输入

路由使用四类输入，其中第 ④ 类是**条件输入**——只有配置加载状态为 `CONFIG_LOADED` 时才存在。
**`GENERIC` 不需要先取得 `HelperResolver` 结果**：

| 输入 | 产生方式 | 每次请求是否都存在 | 参与路由的时机 |
|---|---|---|---|
| ① 页面快照可用性（`packageName` 非空、`stable=true`、`recognitionError == null`） | `PageObserver.observe()`，一次 | 是 | 最先判定；不可用即 `FAIL` |
| ② 目标包解析结果 + 前台包一致性（§5.7） | 由 `targetPackage` 与 `snapshot.packageName` 解析，一次 | 是 | 早于配置加载；未解析/不一致/未安装即 `FAIL` |
| ③ 包级配置加载状态（`CONFIG_MISSING` / `CONFIG_INVALID` / `CONFIG_LOADED`） | `PageConfigLoader.reloadPackage()`，一次 | 是 | **唯一分支点**：决定是否需要第 ④ 项 |
| ④ `HelperResolver` 对 `HelperReference.Search` 的解析结果（含其内部那次 `PageMatcher`） | `HelperResolver.resolve(...)` | **否**：仅 `CONFIG_LOADED` 时产生 | 只在 `CONFIG_LOADED` 之后参与路由 |

三种配置加载状态下的输入与去向：

- `CONFIG_MISSING`：**不产生第 ④ 项**（不调用 `HelperResolver`、不执行 `PageMatcher`），直接 `GENERIC`，
  `configState = PACKAGE_CONFIG_MISSING`。
- `CONFIG_INVALID`：**不产生第 ④ 项**（不调用 `HelperResolver`、不执行 `PageMatcher`），直接 `FAIL`
  （`SEARCH_CONFIG_INVALID`，带原因码）。
- `CONFIG_LOADED`：调用 `HelperResolver` 一次（其内部 `PageMatcher` 恰好一次），把该结果作为第 ④ 项交给路由判断。

判断顺序固定为：**快照 → 目标包与前台一致性 → 加载状态 →（仅在 `CONFIG_LOADED` 时）页面匹配结果 → 路由**。
不存在"先页面匹配、再看配置状态"的顺序，也不存在为了取得第 ④ 项而对 `CONFIG_MISSING` / `CONFIG_INVALID`
强行调用 `HelperResolver` 的做法（§5.4、§5.5）。

路由**不使用任何执行结果**（§5.9）。

### 5.3 路由决策矩阵（唯一权威）

| # | 判定阶段 | 观察与配置状态 | `HelperResolver` 结果（仅 `CONFIG_LOADED` 的行填写） | `configState` | 路由 | 结果 |
|---|---|---|---|---|---|---|
| 1 | ① 快照 | 快照不可用（null/包名缺失/不稳定/识别错误） | **不调用** | — | `FAIL` | `SEARCH_PAGE_SNAPSHOT_UNAVAILABLE` |
| 2 | ② 目标包 | 无显式目标包且快照无包名 | **不调用** | — | `FAIL` | `SEARCH_TARGET_PACKAGE_UNRESOLVED` |
| 3 | ② 前台一致性 | 显式目标包 ≠ 快照包名 | **不调用** | — | `FAIL` | `SEARCH_TARGET_NOT_FOREGROUND`（**不启动目标应用**） |
| 4 | ② 安装检查 | 目标包未安装 | **不调用** | — | `FAIL` | `SEARCH_TARGET_NOT_INSTALLED` |
| 5 | ③ 配置加载 | 包级配置缺失（`CONFIG_MISSING`） | **不调用**（无页面匹配） | `PACKAGE_CONFIG_MISSING` | **`GENERIC`** | 通用分支结果 |
| 6 | ③ 配置加载 | 包级配置无效（`CONFIG_INVALID`） | **不调用**（无页面匹配） | `CONFIG_INVALID` | `FAIL` | `SEARCH_CONFIG_INVALID`（带原因码） |
| 7 | ③ 配置加载 | 无效原因为 `HELPER_SCHEMA_UNAVAILABLE`（辅助器结构未注册） | **不调用**（与第 6 行同一分支） | `CONFIG_INVALID` | `FAIL` | `SEARCH_CONFIG_INVALID`（`reason=HELPER_SCHEMA_UNAVAILABLE`） |
| 8 | ④ `CONFIG_LOADED` 后 | 页面零命中 | `PageMatchFailed(Unmatched)` | `PAGE_UNMATCHED` | `FAIL` | `SEARCH_PAGE_NOT_MATCHED` |
| 9 | ④ `CONFIG_LOADED` 后 | 页面冲突 | `PageMatchFailed(Conflict)` | `PAGE_CONFLICT` | `FAIL` | `SEARCH_PAGE_CONFLICT` |
| 10 | ④ `CONFIG_LOADED` 后 | 快照不可用/包名不一致（Resolver 视角） | `PageMatchFailed(...)` | — | `FAIL` | `SEARCH_PAGE_SNAPSHOT_UNAVAILABLE` / `SEARCH_TARGET_NOT_FOREGROUND` |
| 11 | ④ `CONFIG_LOADED` 后 | 唯一命中，本页无 `helpers.search` | `Matched(def=null)` | `PAGE_HELPER_ABSENT` | **`GENERIC`** | 通用分支结果 |
| 12 | ④ `CONFIG_LOADED` 后 | 唯一命中，本页有 `helpers.search` | `Matched(def!=null)` | `DEDICATED_PRESENT` | `DEDICATED` | 按 method 执行 |
| 13 | 执行 | 专用执行失败（任意 method） | — | `DEDICATED_PRESENT` | **不改变** | 专用失败码；**不进入通用** |
| 14 | 执行 | 通用执行失败 | — | 同第 5/11 行 | **不改变** | 通用失败码；**不回查专用** |

**调用顺序由"判定阶段"列唯一确定**：

- 第 1～4 行在配置加载**之前**判定，此时 `HelperResolver` 与 `PageMatcher` 都**尚未调用**。
- 第 5～7 行是**配置加载的直接分支结果**，都在页面匹配**之前**结束：**不调用 `HelperResolver`、不执行 `PageMatcher`**。
- 第 8～12 行只可能在 `CONFIG_LOADED` 成立后出现：此时才调用 `HelperResolver` **一次**，其内部 `PageMatcher` **恰好一次**。

**第 5 行不是 Resolver 结果**：`CONFIG_MISSING` 由配置加载器**直接**给出，`HelperResolver` 在本行**不被调用**。
`NotFound` 只是"该包没有任何页面配置"在 `HelperResolver` 层的等价说法（§2.3），**不得**把本行写成
"调用 `HelperResolver` 得到 `NotFound`"。第 6/7 行同理：`CONFIG_INVALID` 及 `HELPER_SCHEMA_UNAVAILABLE` 原因码
都来自配置加载，不需要也不允许为此调用 `HelperResolver`。

**路由值的计算位置**：配置状态分支只决定 `configState` 与"是否调用 `HelperResolver`"；`GENERIC` / `DEDICATED` / `FAIL`
的最终取值统一由 `EnhancedSearchCoordinator.route(loadResult, resolution?)` **判定一次**。非 `CONFIG_LOADED` 时
`resolution` 传 `null`，coordinator **不读取该参数、也不会因此去调用 `HelperResolver` 或 `PageMatcher`**。

补充规则：

- `SnapshotNotRequired` / `Error` 不得被解释为"没有专用配置"：前者表示调用方没有要求快照（本流程恒要求），后者是解析异常，一律 `FAIL`。
- **没有专用 Search Helper 是允许进入通用搜索的正常情况**，不是错误。
- **专用配置无效不是通用搜索的触发条件；专用搜索执行失败也不是通用搜索的触发条件。**
- `NotFound`（该包无任何页面配置）在语义上等价于 `CONFIG_MISSING`，对应第 5 行；它**不表示**"页面已匹配但缺 `Search Helper`"，
  后者只由 `Matched(def=null)`（第 11 行）表达。两者对应的 `configState`（`PACKAGE_CONFIG_MISSING` / `PAGE_HELPER_ABSENT`）**永不合并**。
  **本版路由不通过调用 `HelperResolver` 取得 `NotFound`**：第 5 行的结论直接来自配置加载状态。
- 若 `CONFIG_LOADED` 之后 `HelperResolver` 仍防御性返回 `InvalidConfig` / `UnsupportedConfig`（理论上不应出现），
  一律 `FAIL SEARCH_CONFIG_INVALID`，**不得**被解释为"没有专用配置"而进入 `GENERIC`。
- `PageMatchFailed` 的任何形态（未匹配/冲突/快照不可用/包名不一致）都**不是**通用搜索的触发条件。

### 5.4 路由流程图（含全部分支）

```text
SearchMedia(query, targetPackage?)
        │
        ▼
① observe() 一次 ────── 快照不可用 ──▶ FAIL SEARCH_PAGE_SNAPSHOT_UNAVAILABLE（不进入通用搜索）
        │ 快照可用
        ▼
② 目标包 = targetPackage ?: snapshot.packageName
        ├── 无包名 ───────────────▶ FAIL SEARCH_TARGET_PACKAGE_UNRESOLVED
        ├── 显式包 ≠ 前台包 ──────▶ FAIL SEARCH_TARGET_NOT_FOREGROUND（不启动目标应用、不观察其他应用）
        ├── 未安装 ───────────────▶ FAIL SEARCH_TARGET_NOT_INSTALLED
        │ 包名一致且已安装 —— 前台包一致性检查通过
        ▼
③ PageConfigLoader.reloadPackage(目标包) 一次
        │
        │  ── 配置加载状态分流（唯一分流点）：三选一，只有 CONFIG_LOADED 会进入页面匹配
        │
        ├──── CONFIG_INVALID ───────────────────▶ FAIL SEARCH_CONFIG_INVALID
        │                                        不调用 HelperResolver ／ 不执行 PageMatcher
        │
        ├──── CONFIG_MISSING ───────────────────▶ 路由 = GENERIC
        │                                        configState = PACKAGE_CONFIG_MISSING
        │                                        不调用 HelperResolver ／ 不执行 PageMatcher
        │                                        （直接跳到下方 GENERIC）
        │
        └──── CONFIG_LOADED
                 │
                 ▼
        ④ HelperResolver.resolve(Search, 同一快照) 一次（内部恰好一次 PageMatcher）
                 │
                 ├── PageMatchFailed(Unmatched) ▶ FAIL SEARCH_PAGE_NOT_MATCHED（不进入通用搜索）
                 ├── PageMatchFailed(Conflict) ─▶ FAIL SEARCH_PAGE_CONFLICT（不进入通用搜索）
                 ├── PageMatchFailed(快照/包名) ▶ FAIL 对应快照或包名错误（不进入通用搜索）
                 ├── 防御性 InvalidConfig/UnsupportedConfig ▶ FAIL SEARCH_CONFIG_INVALID（不进入通用搜索）
                 │
                 ├── Matched(definition = null) ─▶ 路由 = GENERIC
                 │                                 configState = PAGE_HELPER_ABSENT
                 │
                 └── Matched(definition != null) ▶ 路由 = DEDICATED

路由在上图全部分支结束后**一次确定**，执行期不再改变
        │
        ├── route = FAIL（①②③④ 的失败分支）──▶ 上报失败码，不进入任何执行分支
        │
        ├── route = GENERIC ──▶ 通用分支：无配置、无 method、无参数
        │        入口仅两个，且是两条不同路径：
        │          场景 A = CONFIG_MISSING（未调用 HelperResolver、未做页面匹配）
        │          场景 B = Matched(def=null)（已调用 HelperResolver、已完成一次唯一匹配）
        │        关键词 = 原文（不转换）
        │        MacroBuilder 通用入口：快照内恰好 1 个可见"搜索"入口
        │          ├ 0 个  → FAIL SEARCH_ENTRY_NOT_FOUND
        │          ├ ≥2 个 → FAIL SEARCH_ENTRY_AMBIGUOUS
        │          └ 1 个  → Macro[Tap(入口), SetText(原文)]（无提交键）
        │                     → MacroExecutor 顺序执行 → 结束并报告
        │        （通用失败不回查专用配置、不换用任何 method）
        │
        └── route = DEDICATED（仅 Matched(def!=null)）
                 │
                 ▼
        按本页 method 执行（四选一；执行前确定，执行期不变）
          ├ GENERAL          → Tap(entry) → SetText → [PressKey(DPAD_CENTER)]
          ├ EXPLICIT_INTENT  → APP startActivity / ROOT am start -n
          ├ DEEP_LINK        → APP ACTION_VIEW / ROOT am start -a VIEW -d
          └ VIRTUAL_KEYBOARD → Tap(entry) → [切键盘+wait] → 逐字符 Tap → [提交]
                 │
                 ├── 失败 → 专用失败码上报（不回通用、不换 method）
                 └── 成功 → EXECUTED（goalVerified = false）
```

- 图中 `CONFIG_MISSING` 与 `CONFIG_INVALID` 都在 `④` 之前结束，因此这两条路径**既没有调用 `HelperResolver`，也没有页面匹配**；
  通用搜索的两个入口都不是"页面匹配失败"，专用搜索也与通用分支互斥。
- 调用次数由本图唯一确定：观察 1 次、目标包解析 1 次、前台包一致性检查 1 次、配置加载 1 次、
  `HelperResolver` **0 或 1 次**、`PageMatcher` **0 或 1 次**（与 §5.3 矩阵的"判定阶段"列一一对应，也与 §15 的 E2 步骤一致）。

### 5.5 通用搜索的触发条件

通用搜索有**且只有两个**合法触发场景。两者都在"发出一条动作之前"确定，且**互不重叠、不合并**：
一条是"整包没有配置"（不经过 `HelperResolver`），另一条是"配置已加载且本页唯一命中但没有 Search Helper"
（已经过 `HelperResolver` 与一次 `PageMatcher`）。

**场景 A：整个目标应用没有页面配置（`CONFIG_MISSING`）**

条件（必须同时成立）：

1. 当前页面快照可用（`packageName` 非空、`stable=true`、`recognitionError == null`）。
2. 已明确目标包（显式 `targetPackage` 或 `snapshot.packageName`）。
3. 当前前台包与目标包满足一致性要求（§5.7）。
4. 包级配置加载结果为 `CONFIG_MISSING`（由 **Loader 直接返回**）。

处理：

- 直接进入内置通用搜索分支。
- **不调用 `HelperResolver`**（没有 `CONFIG_LOADED`，不存在解析输入，也不允许为取得 `NotFound` 而调用）。
- **不执行 `PageMatcher`**（本场景不产生页面匹配结果，也不需要页面匹配才能判断"没有专用 Search"）。
- 不要求目标应用预先存在任何页面配置。
- 不读取其他应用或页面的辅助器配置。

**场景 B：应用配置已加载，当前唯一匹配页面没有 Search Helper**

条件（必须同时成立）：

1. 当前页面快照可用。
2. 目标应用配置加载成功（`CONFIG_LOADED`）。
3. `PageMatcher` **唯一匹配**当前页面（该匹配由 `HelperResolver` 内部执行，恰好一次）。
4. `HelperResolver` 返回当前页面的 `Matched(definition = null)`，即该页面未声明 `helpers.search`。

处理：

- 该路径**已经调用过** `HelperResolver` 一次，并**已经执行过**一次 `PageMatcher`（唯一匹配成功）；结论直接来自该结果。
- 进入内置通用搜索分支。
- 不从其他页面借用 Search Helper。
- 不查找应用级默认 Search Helper（不存在该机制，§4.1 第 8 条）。
- **不执行第二次 `PageMatcher`**（本场景只允许那一次唯一匹配），**不再调用 `HelperResolver`**。

**不允许（反面清单，穷尽）**：

1. 包级配置无效或辅助器结构未注册（`CONFIG_INVALID` / `UnsupportedConfig` 原因码）。
2. 页面上零命中（`Unmatched`）。
3. 页面多命中冲突（`Conflict`）。
4. 快照不可用、包名缺失、`stable=false`、`recognitionError != null`。
5. 显式目标包与当前前台包不一致。
6. 目标包未安装。
7. 当前页有 `helpers.search`，无论其 method 是什么、执行是否成功。
8. 上一次搜索失败（含专用搜索的任何失败码）。

**三种"看起来像没有配置"的状态必须区分**：

| 状态 | 准确含义 | `HelperResolver` 是否被调用 | `PageMatcher` 是否执行 | 是否触发通用搜索 |
|---|---|---|---|---|
| `CONFIG_MISSING`（`HelperResolver` 层等价于 `NotFound`） | **整个目标应用**没有任何页面配置 | **否** | **否** | 是（场景 A，**不经过页面匹配**） |
| `Matched(definition = null)` | 配置已加载，页面唯一命中，但该页未声明 `helpers.search` | 是（1 次） | 是（1 次，唯一匹配） | 是（场景 B） |
| `PageMatchFailed(Unmatched)` | 配置已加载，但**没有任何页面**匹配当前页面 | 是（1 次） | 是（1 次，零命中） | **否**，`FAIL` |

- `NotFound` **不得**被读成"页面已匹配、只是缺 Search Helper"——该含义只属于 `Matched(definition = null)`。
- `CONFIG_MISSING` **不得**被读成"当前页面配置缺少 Search Helper"——它表示整包无配置，与"哪个页面"无关。
- 场景 A 与场景 B 的 `configState` 分别是 `PACKAGE_CONFIG_MISSING` 与 `PAGE_HELPER_ABSENT`，**永不合并**（§5.10）；
  二者的调用历史也不同（A 未调用 `HelperResolver`、B 已调用），**不得**写成同一个 `NotFound` 状态。

**术语澄清（`NotFound` 只属于 `HelperResolver` 层）**：`PageMatcher` 的结果只有 `Unmatched` / `Matched` / `Conflict`（§2.2），
**不产生 `NotFound`**。因此"页面未匹配"在本文件中一律写作 `PageMatchFailed(Unmatched)`，它属于**失败**；
而 `NotFound` 只用于 `HelperResolver` 层，语义上等价于 `CONFIG_MISSING`（"整包无配置"）。
**本版路由不从 `NotFound` 进入场景 A**：`CONFIG_MISSING` 由配置加载器直接判定，`HelperResolver` 在该状态**不被调用**（§5.2、§5.3 第 5 行）。
若其他文档或口头表述用"PageMatcher NotFound"指页面未匹配，应按 `Unmatched`（失败）理解，不得与场景 A 混淆（登记 E1-Q13）。

判据统一为一句：**能否仅凭「配置加载状态」（`CONFIG_MISSING`），或在 `CONFIG_LOADED` 后凭唯一页面匹配结果，确定
「当前页面不存在适用的专用 Search 配置」**。能确定则允许通用；不能确定则失败。

- 场景 A 成立是因为该包**没有任何页面**声明 Search，当前页必然没有，因此无需页面匹配；
- 场景 B 成立是因为配置已加载且页面唯一命中，直接读到的定义就是 `null`；
- 反面清单第 8 种不成立是因为触发条件是配置状态，不是执行历史。

### 5.6 通用搜索执行原则

1. 复用 M5-C `MacroBuilder` 的通用入口发现与 `Tap + SetText` 构建能力，**不重新实现节点扫描**（实现方式见 §14.2）。
2. 只依据当前页面快照查找可见的通用"搜索"入口；命中规则沿用既有实现：可见、启用、自身或祖先可点击、bounds 可算中心、`text`/`contentDescription` trim 后包含字面量"搜索"（区分大小写）。
3. 必须**恰好 1 个**候选：0 个 → `SEARCH_ENTRY_NOT_FOUND`；≥2 个 → `SEARCH_ENTRY_AMBIGUOUS`（不猜、不按面积/位置挑选）。
4. 使用既有 `Tap` 与 `SetText` 动作能力，经既有 `MacroExecutor` 执行。
5. 不引入应用专用坐标、应用专用键盘配置、应用专用 Intent 参数。
6. 不从其他页面借用 Search Helper；不读取任何 `helpers`。
7. 不自动尝试四种专用 method；不因通用失败而改用专用。
8. 不将专用配置执行失败作为触发条件；不因 `CONFIG_INVALID` 降级为通用。
9. 不修改 M4 `IntentParser` 与 `AppRegistry`。
10. 不把通用搜索逻辑塞入 `AndroidMacroActionExecutor`；它不感知搜索语义。
11. 场景 A（`CONFIG_MISSING`）**不调用 `HelperResolver`、不执行 `PageMatcher`**；场景 B 直接复用 `HelperResolver` 已完成的那一次唯一匹配结果，**不追加解析、不追加匹配、不换页面重试**。
12. 通用分支不会因为"找不到入口"（`SEARCH_ENTRY_NOT_FOUND` / `SEARCH_ENTRY_AMBIGUOUS`）而改走专用搜索。

### 5.7 `SearchMedia.targetPackage` 的处理

| 情况 | 规则 |
|---|---|
| `targetPackage == null` | 使用 `snapshot.packageName`；缺失 → `SEARCH_TARGET_PACKAGE_UNRESOLVED` |
| `targetPackage != null` 且等于 `snapshot.packageName` | 允许继续；两种路由都适用 |
| `targetPackage != null` 且≠ `snapshot.packageName` | `SEARCH_TARGET_NOT_FOREGROUND`；**不启动、不切换、不观察其他应用** |
| 目标包未安装 | `SEARCH_TARGET_NOT_INSTALLED`；不加载配置、不执行 |

**关于 `MacroBuilder` 对非空 `targetPackage` 的旧拒绝行为（`UNSUPPORTED_TARGET_PACKAGE`）**：

- 该拒绝的原始语义是"本构建不支持**在指定应用内**搜索"，因为 `MacroBuilder` 不观察页面、无法确认指定应用是否在前台。
- 本版**不修改** `buildSearchMedia()` 的这条规则：它对其余调用方仍然有效，且 M5-C 的测试与语义保持不变。
- 新路由在进入通用分支**之前**已经证明"目标包 == 当前前台包"（§5.3 第 3 行），这一前置条件正是旧拒绝所缺少的安全性来源。
  因此新路由不再经过 `buildSearchMedia()`，而是调用通用入口并把已解析的目标包作为**包名一致性二次校验参数**传入（§14.2）。
- **明确禁止的替代做法**：为了绕开旧拒绝而把 `action.targetPackage` 改写为 `null` 再交给旧入口。那会改写用户意图并丢掉包名校验，本版不采用。
- 以上处理**不涉及 M4**：M4 仍输出原始 `targetPackage`，解析与校验规则不变。

### 5.8 通用搜索的成功语义与提交策略

**成功语义**（沿用既有宏执行语义）：

- 找到入口并成功发出 `Tap`/`SetText`，**不等于**搜索结果已出现。
- 不验证搜索结果、不判断影片是否存在、不判断是否进入播放页。
- 不声称 `goalVerified=true`；结果固定 `goalVerified=false`、`searchResultVerified=false`。
- `SetText` 成功只表示无障碍动作被接受，不表示文本进入了应用搜索框。

**提交策略**：**第一版通用分支不提交搜索。**

| 理由 | 说明 |
|---|---|
| 无配置可依据 | 通用分支没有任何 JSON 来决定是否需要提交、用哪个键 |
| 既有行为如此 | `genericSearch()` 固定 `Tap + SetText` 两步，不追加任何按键 |
| 副作用风险 | 在焦点不确定时注入 `DPAD_CENTER`/`ENTER` 可能触发无关动作 |
| 效果未验证 | `DPAD_CENTER` 在真实应用搜索框上的提交效果**未实测**（§16.2 E1-Q4） |

- `DPAD_CENTER`、`ENTER` 或其他按键**都不是**通用分支的必选或默认提交动作。
- 专用 `GENERAL` 的提交由 `submit=true` 显式控制（固定 `DPAD_CENTER`）；`VIRTUAL_KEYBOARD` 的提交由键盘档案 `submitButton` 控制。二者与通用分支无关。
- 若未来确需通用分支提交，必须作为**独立设计评审**（明确触发条件、按键、失败语义），不得在 E2 顺手加入。

**能力上限（必须如实告知使用者）**：通用分支要求"点击入口后，焦点落在真正可编辑、声明 `ACTION_SET_TEXT` 的输入控件"。
按 M5-D3 的 T1 记录，央视频与银河奇异果的搜索框均**不是**可编辑无障碍控件，因此通用分支在这两个真实应用上**很可能在 `SetText` 阶段失败**。
通用分支的定位是"低成本、窄适用面的基础能力"，不是两个目标应用的最终方案；它们需要专用配置（Intent/VK/GENERAL）。

**失败码映射（通用分支）**：通用分支复用既有构建与执行，其底层错误必须收敛为统一搜索语义，不得把 `MACRO_*` 直接抛给上游。

| 底层来源 | 底层码 | 上报的搜索错误码 |
|---|---|---|
| `MacroBuilder` | `SEARCH_ENTRY_NOT_FOUND` | `SEARCH_ENTRY_NOT_FOUND` |
| `MacroBuilder` | `SEARCH_ENTRY_AMBIGUOUS` | `SEARCH_ENTRY_AMBIGUOUS` |
| `MacroBuilder` | `SNAPSHOT_UNAVAILABLE` | `SEARCH_PAGE_SNAPSHOT_UNAVAILABLE` |
| `MacroBuilder` | `SNAPSHOT_PACKAGE_MISMATCH` | `SEARCH_TARGET_NOT_FOREGROUND` |
| `MacroBuilder` | `INVALID_SEARCH_TEXT` | `SEARCH_KEYWORD_INVALID` |
| `MacroBuilder` | `MACRO_VALIDATION_FAILED` | `SEARCH_EXECUTION_ERROR`（details 带 `macroValidationError`） |
| 宏执行（第 1 步 Tap） | 动作失败 | `SEARCH_ENTRY_TAP_FAILED` |
| 宏执行（第 2 步 SetText） | 动作失败 | `SEARCH_SET_TEXT_FAILED` |
| 任务取消 / 整体超时 | — | 保持 `CANCELLED` / `TIMEOUT`，不改写为搜索错误 |

- 映射只做"换名字"，不改变成功/失败判定，不触发重试或换路。
- 通用分支的失败码与专用分支同名同义，上层无需区分来源即可记录；`route=GENERIC` 保留来源。
- 表中的快照/包名两行属**防御路径**：路由已要求快照可用且包名一致，此处仅覆盖参数传递不一致或检查间状态变化，不构成第二条触发路径。

### 5.9 为什么通用搜索不是"失败回退"

| 判据 | 本版设计 |
|---|---|
| 触发依据 | 只看**配置状态**（`CONFIG_MISSING` 或 `Matched(def=null)`），不看任何执行结果 |
| 决策时机 | 在**发出任何动作之前**一次确定，执行期不可改变 |
| 决策位置 | 配置加载后先分流：`CONFIG_MISSING` 不调用 `HelperResolver`、不做页面匹配即入 `GENERIC`；`CONFIG_INVALID` 不调用 `HelperResolver`、不做页面匹配即 `FAIL`；只有 `CONFIG_LOADED` 才做唯一匹配 |
| 调用次数 | 观察 1 次、目标包解析 1 次、前台一致性检查 1 次、配置加载 1 次、`HelperResolver` **0 或 1 次**、`PageMatcher` **0 或 1 次**（§5.3、§5.4、§15） |
| 分支互斥 | 路由是一个三值 `when`，`GENERIC` 与 `DEDICATED` 不可能同时成立 |
| 失败路径 | 专用分支的任何失败码直接上报，代码中没有"失败 → 再试通用"的转移 |
| 反向路径 | 通用失败也不回查专用配置 |
| 配置错误 | `CONFIG_INVALID` 一律 `FAIL`，通用搜索不接在配置错误之后 |
| 页面未匹配 | `PageMatchFailed` 一律 `FAIL`，不被当作"没有专用配置" |

一句话：**通用搜索是"没有专用配置时的默认能力选择"，不是"专用配置不好用时的补救措施"。**

### 5.10 关于旧版 `SEARCH_CONFIG_MISSING`

旧版把它作为"当前页没有 `helpers.search`"的**终止错误码**。本版取消该用法：

- 配置缺失现在是**路由条件**（`configState = PACKAGE_CONFIG_MISSING | PAGE_HELPER_ABSENT`），不是失败。
- 因此 SearchMedia 路由**不再返回** `SEARCH_CONFIG_MISSING`；E2 不得再引入该终止码，避免"既允许通用、又报配置缺失"的双口径。
- 需要"配置缺失"这一事实时，从结果字段 `configState` 读取，并在失败消息中附带（例如"该应用没有页面配置，且未找到通用搜索入口"）。
- 保留的区分：`PACKAGE_CONFIG_MISSING`（整个包没有配置，**不调用 `HelperResolver`、入口不经过页面匹配**）与 `PAGE_HELPER_ABSENT`（有配置且页面唯一命中，但当前页没声明）**永不合并**。

---

## 6. 四种专用搜索方式

四种 method 均为**确定方式**，每个页面的 Search Helper 只选择一种；不同页面可选不同 method。
**不存在候选策略列表，不存在自动尝试其他 method，不存在通道自动降级。**

**四种 method 的页面级前提不因通用搜索的存在而放宽**：`CONFIG_MISSING` 场景 A 不执行页面匹配，只说明"该包没有配置可匹配"，
**不意味着**专用搜索不需要页面唯一匹配。只要某个页面要使用专用搜索，仍必须先 `CONFIG_LOADED` → 页面唯一命中 → 读到该页 `helpers.search`
（§5.3 第 12 行、§7.1）。

### 6.1 GENERAL（必须由当前页显式声明）

**适用**：搜索框可通过坐标点按聚焦，聚焦后标准 `ACTION_SET_TEXT` 可写入。

**前置**：快照可用且包名一致；页面唯一命中且本页有 `method=GENERAL`；`entry` 合法；转换后关键词非空且 ≤128。

```text
1. Tap(entryX, entryY)                     // 点击搜索输入区，聚焦
2. SetText(convertedKeyword)               // 复用既有 Accessibility SetText
3. [submit == true] PressKey(DPAD_CENTER)  // 电视遥控器"确定"键；submit=false 跳过
```

- 提交键固定 `DPAD_CENTER`（KEYCODE_DPAD_CENTER=23），**不是** `ENTER`（KEYCODE_ENTER=66）。复用既有 `PressKey` 定义与 D4 已验证的 Root 路由，不为搜索新增按键枚举。
- `entry` 为归一化坐标，基准是**可点击控件中心**，换算来源与 Tap 完全一致（§9.3）。
- 步骤在**执行前一次性构建**，步骤间不观察页面；间隔用全局动作间隔。
- 任一步明确失败 → 停止并返回失败（`SEARCH_ENTRY_TAP_FAILED` / `SEARCH_SET_TEXT_FAILED` / `SEARCH_SUBMIT_FAILED`）；不跳过、不重试、不清空。
- `submit=false` 时成功仅表示"关键词已发出输入动作"，不表示已提交搜索。
- **【待真机确认】** 点击 `entry` 后焦点是否立即落入输入框；300ms 是否足够。E1 不新增"等待页面条件"字段。

### 6.2 EXPLICIT_INTENT

**适用**：应用暴露可通过 `ComponentName` 启动的搜索 Activity，并接受 Extra 关键词。

**前置**：

- `intent.component` 合法且属于目标包命名空间；`extras` 结构合法，至少一个 string extra 含 `{keyword}`；`execution` 为 `APP`/`ROOT`。
- **必须先完成页面观察与唯一匹配**，并从当前页取得 `method=EXPLICIT_INTENT` 的配置；显式 `targetPackage` 若存在必须等于当前页包名。
- 当前页**不需要**存在搜索入口，也不要求是搜索页；但页面未命中、冲突或本页未配置 Search 均失败。

```text
APP 通道：
1. 校验 component → ComponentName(targetPackage, componentClass)
2. Intent().setComponent(component).addFlags(FLAG_ACTIVITY_NEW_TASK)
3. 逐项按 type putExtra(key, typedValue)
4. Context.startActivity(intent)
5. ActivityNotFoundException / SecurityException / 其他异常 → 明确失败

ROOT 通道：
1. 校验 component、extra key、typed value
2. 固定 argv：runcon u:r:shell:s0 am start -n <pkg>/<cls> [--es/--ei/--el/--ez/--ef key value] …
3. 前提检查见 §10.2（授权 → hasCommand("am") → runcon id 域探测）
4. execute(argv, 5000ms)；检查 timedOut / exitCode / 输出失败特征
5. 退出码 0 且无失败特征 → 启动请求被接受（不验证页面）
```

- `execution=APP` 失败不得改用 ROOT；`execution=ROOT` 失败不得改用 APP。
- 成功的唯一含义：`startActivity` 未抛异常，或 `am start` 被系统 shell 接受且返回 0 无错误特征。**不是搜索成功。**
- `Warning: Activity not started, intent has been delivered to currently running top-most instance.` 视为启动请求已接受，不重试；`Error: Activity not started` / `does not exist` / `Permission Denial` / `Exception` / `AVC: denied` 视为失败。
- 不点击任何坐标；`entry`/`submit`/`deepLink`/`keyboardProfile` 不适用于本方式，出现即被 Validator 拒绝。

### 6.3 DEEP_LINK

**适用**：应用暴露搜索 Deep Link URI，可通过 `ACTION_VIEW` 携带关键词。

**前置**：`uriTemplate` 含字面量 `{keyword}`、为带 scheme 的绝对 URI、≤2048；`execution` 为 `APP`/`ROOT`；`packageName` 省略用 `targetPackage`，显式必须相等；**必须先完成页面观察与唯一匹配**。

```text
1. convertedKeyword = SearchKeywordConverter.convert(query, queryFormat)
2. encodedKeyword   = Uri.encode(convertedKeyword)
3. uri = uriTemplate.replace("{keyword}", encodedKeyword)     // 全部替换
4. 校验最终 uri：scheme 存在、长度 ≤4096、无控制字符
5. 校验 packageName 省略或 == targetPackage；不等即失败
6. APP : Intent(ACTION_VIEW, uri).addFlags(NEW_TASK).setPackage(targetPackage) → startActivity
   ROOT: runcon u:r:shell:s0 am start -a android.intent.action.VIEW -d <uri> -p <targetPackage>
7. 成功 = 启动请求被接受；不检查搜索页/结果页
```

- 只对替换值编码，不对模板静态部分二次编码；模板中的 `?`/`&`/`=`/`#` 由配置作者负责。
- **第一版禁止借 Search 配置跨应用启动**：`packageName` 不一致在加载期由 Validator 拒绝（`SEARCH_CONFIG_INVALID` + 原因码 `INVALID_SEARCH_DEEP_LINK_PACKAGE`），运行时再用 `SEARCH_DEEP_LINK_PACKAGE_MISMATCH` 防御。
- URI 非法（无 scheme、超长、控制字符、编码异常）→ `SEARCH_DEEP_LINK_URI_INVALID`，不启动。

### 6.4 VIRTUAL_KEYBOARD（第一版：直接字符键盘，不是 T9）

**适用**：搜索框无可编辑无障碍控件，但应用自带可点击的**直接字符键盘**（26 键或其它"一字符一按键"布局，含数字键）。

**前置**：本页 `method=VIRTUAL_KEYBOARD`；页面唯一命中；`keyboardProfile` 存在且 `profile.packageName == targetPackage`；`entry` 合法；`submit=true` 时档案必须有 `submitButton`；转换后关键词 ≤32（**第一版暂定安全值**）。

**预检（输入前一次性完成，零点击）**：

- 每个字符都能在档案 `keys` 中找到（大小写回退规则见 §9.5）；缺任一 → `SEARCH_KEYBOARD_KEY_MISSING`。
- 坐标全部为 `0.0～1.0` 有限数值；显示宽高可取得；动作总数 ≤40。

```text
1. Tap(entry)                               // 打开/聚焦搜索输入区
2. [profile.switchKey != null] Tap(switch)  // 切换到应用自带键盘
3. [switch 后] wait(profile.switchWaitMs ?: globalDelay)
4. 逐字符：Tap(keyCenter(char))；字符间 wait(globalDelay)
5. [submit == true] Tap(profile.submitButton)
```

| 第一版支持 | 第一版不支持 |
|---|---|
| 26 键或其它直接字符键盘（每字符独立键位） | T9 九宫格多击（同一键位重复点击） |
| 字母 `a-z`/`A-Z`、数字 `0-9` | T9 候选词选择、候选序号 |
| 切换键、提交按钮 | 预测输入、联想、自动补全 |
| 输入前一次性全字符检查 | 中文输入法候选栏 |
| 点击失败立即停止 | 自动推断/切换布局、OCR 识别键位 |
| 坐标来自 T1 采集档案 | 输入后验证文本、删除/清空键、多档案回退 |

- `submitButton` 是**应用虚拟键盘上的"确定/搜索"按钮**，不是 Android 系统 `ENTER`，也不是 `DPAD_CENTER`。
- 任一 Tap 明确失败 → 立即停止，`SEARCH_KEY_TAP_FAILED`（带 `charIndex/char/keyX/keyY`）；不重试、不跳过、不换布局。
- 若应用只有 T9 且无法切到直接字符键盘：**第一版明确报告暂不支持**，正确做法是该页不声明 `VIRTUAL_KEYBOARD`；强行配置时按实际情形失败，details 标注 `keyboardLayoutUnsupported=t9`。
- **【待真机确认】** 拼音首字母结果可能含大写；若档案只有小写键，点击后应用实际输入大小写、搜索是否大小写不敏感，只能在 T1 实测（§9.5），不得凭推断写死。

---

## 7. Search Helper Schema

### 7.1 载体与结构要求

1. Search 是**页面级**辅助对象，位于真实页面 JSON 的 `helpers.search`。
2. 每个页面最多一个 Search Helper。
3. 同一应用不同页面可以分别声明 Search Helper，可选不同 method。
4. 每个 method 的字段必须严格区分；**不适用字段出现即拒绝**，不静默忽略。
5. 未知字段拒绝；必填字段缺失拒绝；重复键由 `StrictJsonParser` 拒绝。
6. 不允许应用级默认 Search Helper。
7. 不允许通过继承、合并或跨页查找补全 Search 配置。
8. Search 不新增独立版本号，受页面配置 `schemaVersion=1` 约束。

### 7.2 字段表

| 字段 | 类型 | 必填 | 默认 | 适用 method | 语义与校验 |
|---|---|---:|---|---|---|
| `method` | string enum | 是 | — | 全部 | `GENERAL`/`EXPLICIT_INTENT`/`DEEP_LINK`/`VIRTUAL_KEYBOARD`；大小写敏感；未知值 `UNSUPPORTED_SEARCH_METHOD` |
| `queryFormat` | string enum | 否 | `ORIGINAL` | 全部 | `ORIGINAL`/`PINYIN_INITIALS`/`PINYIN_FULL`；未知值 `UNSUPPORTED_SEARCH_QUERY_FORMAT` |
| `execution` | string enum | 否 | `APP` | 仅 Intent/DeepLink | `APP`/`ROOT`；其他方式出现即拒绝 |
| `entry` | object | 条件 | — | `GENERAL`/`VIRTUAL_KEYBOARD` | 必填；`{x,y}` 归一化坐标；其他方式出现即拒绝 |
| `submit` | boolean | 否 | `false` | `GENERAL`/`VIRTUAL_KEYBOARD` | GENERAL：`true` 时 SetText 后 `PressKey(DPAD_CENTER)`；VK：`true` 时点击档案 `submitButton`；其他方式出现即拒绝 |
| `intent` | object | 条件 | — | `EXPLICIT_INTENT` | 必填；其他方式出现即拒绝 |
| `deepLink` | object | 条件 | — | `DEEP_LINK` | 必填；其他方式出现即拒绝 |
| `keyboardProfile` | string | 条件 | — | `VIRTUAL_KEYBOARD` | 必填；`^[a-z][a-z0-9_]{0,63}$`，与文件名主干一致；其他方式出现即拒绝 |

**method 适用字段矩阵（允许 = 可出现；禁止 = 出现即校验失败）**

| method | `method` | `queryFormat` | `execution` | `entry` | `submit` | `intent` | `deepLink` | `keyboardProfile` |
|---|---|---|---|---|---|---|---|---|
| `GENERAL` | 必填 | 可 | 禁止 | **必填** | 可 | 禁止 | 禁止 | 禁止 |
| `EXPLICIT_INTENT` | 必填 | 可 | 可 | 禁止 | 禁止 | **必填** | 禁止 | 禁止 |
| `DEEP_LINK` | 必填 | 可 | 可 | 禁止 | 禁止 | 禁止 | **必填** | 禁止 |
| `VIRTUAL_KEYBOARD` | 必填 | 可 | 禁止 | **必填** | 可 | 禁止 | 禁止 | **必填** |

### 7.3 `entry`

| 字段 | 类型 | 必填 | 约束 |
|---|---|---:|---|
| `x` | number | 是 | 有限数值，`0.0 ≤ x ≤ 1.0`（归一化宽度） |
| `y` | number | 是 | 有限数值，`0.0 ≤ y ≤ 1.0`（归一化高度） |

原点为当前显示区域左上角，`x` 向右、`y` 向下；基准是**可点击控件中心**；固定全屏归一化空间，无 `space` 字段；运行时用实际显示宽高换算并裁剪到屏幕内（§9.3）；**不根据图片估算，必须真机采集**。

### 7.4 `intent` 与 `extras`

| 字段 | 类型 | 必填 | 约束 |
|---|---|---:|---|
| `component` | string | 是 | Activity **全限定类名**；1～255；必须以配置所属包名 + `.` 为前缀；不得含 `/`、空白、控制字符、shell 元字符 |
| `extras` | array | 是 | 1～16 项；至少一项 string extra 的值包含 `{keyword}` |

| extra 字段 | 类型 | 必填 | 约束 |
|---|---|---:|---|
| `key` | string | 是 | 1～128；`^[A-Za-z][A-Za-z0-9_.-]*$`；同一 extras 内不重复 |
| `type` | string enum | 是 | `string`/`int`/`long`/`boolean`/`float` |
| `value` | string | 是 | JSON 中必须是字符串；模板 1～256、非空白、无 ISO 控制字符；按 `type` 严格解析（执行时转换）；string 替换后最终值 1～512（超出失败，不截断） |

- `{keyword}` 只允许出现在 `type=string` 的 `value` 中；可整值或嵌入固定文本；出现次数不限，执行时全部替换。
- 非 string 的 `value` 必须是字面量严格表示：`int`/`long` 十进制整数（拒绝小数/科学计数法/空白/前导 `+`）；`boolean` 仅 `true`/`false`；`float` 有限十进制（拒绝 `NaN`/`Infinity`/十六进制/后缀 `f/F/d/D`）。
- 转换失败 → `SEARCH_EXTRA_TYPE_CONVERSION_FAILED`（带 key/type/path），不跳过该 extra。
- 不开放 `uri`/`component`/`bundle`/`array` 等复杂类型。

### 7.5 `deepLink`

| 字段 | 类型 | 必填 | 约束 |
|---|---|---:|---|
| `uriTemplate` | string | 是 | 1～2048；必须含字面量 `{keyword}`；带 scheme 的绝对 URI；无空白/控制字符 |
| `packageName` | string | 否 | 合法包名，1～255；省略时用 `targetPackage`；显式必须与 `targetPackage` 完全相等 |

- 最终 URI（替换 + 编码后）≤4096；Root `-d` 参数同一上限。
- `ACTION_VIEW`；`packageName` 解析后一律 `setPackage`；APP 加 `FLAG_ACTIVITY_NEW_TASK`。

### 7.6 四个代表性示例（合成应用，非真实资产）

> 同一合成包 `com.example.tv` 的四个**真实页面**各自声明 Search，互不冲突。均省略 `activity`（真实快照 `activity` 恒为 null），示例文字不代表真实应用已验证。

```json
{ "schemaVersion": 1,
  "page": { "id": "home", "name": "首页",
            "recognition": { "containsAll": ["首页", "搜索"] } },
  "helpers": { "search": { "method": "GENERAL", "queryFormat": "PINYIN_FULL",
                           "entry": { "x": 0.5, "y": 0.18 }, "submit": true } },
  "macros": {} }
```

```json
{ "schemaVersion": 1,
  "page": { "id": "history", "name": "历史记录",
            "recognition": { "containsAll": ["历史记录", "搜索"] } },
  "helpers": { "search": { "method": "EXPLICIT_INTENT", "queryFormat": "PINYIN_INITIALS",
                           "execution": "APP",
                           "intent": { "component": "com.example.tv.SearchActivity",
                                       "extras": [ { "key": "search_key", "type": "string", "value": "{keyword}" },
                                                   { "key": "search_from", "type": "string", "value": "voice" } ] } } },
  "macros": {} }
```

```json
{ "schemaVersion": 1,
  "page": { "id": "category", "name": "分类页",
            "recognition": { "containsAll": ["分类", "搜索"] } },
  "helpers": { "search": { "method": "DEEP_LINK", "queryFormat": "PINYIN_FULL",
                           "execution": "APP",
                           "deepLink": { "uriTemplate": "exampletv://search?keyword={keyword}",
                                         "packageName": "com.example.tv" } } },
  "macros": {} }
```

```json
{ "schemaVersion": 1,
  "page": { "id": "vk_search", "name": "虚拟键盘搜索页",
            "recognition": { "containsAll": ["搜索", "键盘"] } },
  "helpers": { "search": { "method": "VIRTUAL_KEYBOARD", "queryFormat": "PINYIN_INITIALS",
                           "entry": { "x": 0.5, "y": 0.18 },
                           "keyboardProfile": "example_t26", "submit": true } },
  "macros": {} }
```

- `EXPLICIT_INTENT` 的 `ROOT` 变体只把 `execution` 改为 `"ROOT"`，其余字段不变；不再单独给示例。
- `DEEP_LINK` 示例刻意声明在普通**分类页**而非搜索页：说明 Intent/DeepLink 不依赖当前页的搜索 UI，但仍要求该页被唯一匹配。
- `VIRTUAL_KEYBOARD` 引用的独立档案见 §9.2，坐标为占位值，必须 T1 实采后替换。
- 示例不代表"同一应用只能有一种搜索方式"：四个页面各自独立，`PageMatcher` 未命中的页面配置不参与本次任务。

### 7.7 校验职责边界（单一权威）

| 阶段 | 职责 | 不负责 |
|---|---|---|
| `PageConfigValidator`（加载期） | 结构、必填、类型、枚举、未知字段、method 专属/不适用字段、静态长度、component/deepLink 静态约束 | 页面匹配、执行、键盘档案独立文件校验、运行时动态值 |
| `SearchConfigParser`（类型化） | 把 `HelperResolver` 已提取的**当前页** Search AST 映射为类型化 `SearchHelperConfig`；允许必要防御性检查 | 页面匹配、扫描其他页面、应用级定位、第二套完整 Schema 校验 |
| 运行时（coordinator/executors） | `{keyword}` 替换后长度、URI 编码与最终长度、Extra 类型转换、argv/命令总长、执行前安全检查 | 重复静态 Schema 校验、跨页定位、自动回退 |

- 同一非法配置不得由 Validator 与 Parser 各写一套不同错误口径；防御性检查不得演化成第二套校验器。

---

## 8. 搜索关键词转换

> 仅用于**专用配置路径**。内置通用搜索**固定使用原文**，不转换（§5.6）。

### 8.1 三种格式

| 值 | 语义 | 示例（西游记） | 使用方 |
|---|---|---|---|
| `ORIGINAL` | 原样（不 trim、不改大小写、不删标点） | `西游记` | 四种 method |
| `PINYIN_INITIALS` | 汉字转拼音首字母并大写；非汉字原样 | `XYJ` | 四种 method |
| `PINYIN_FULL` | 汉字转无声调全拼小写；非汉字原样 | `xiyouji` | 四种 method |

- `queryFormat` 表示**送入目标应用的关键词格式**，不是输入方式，不能根据输入框能力反推。
- 转换一次即最终值；不因执行失败重新转换或换格式。

### 8.2 转换规则

1. 逐 `Char` 处理（BMP；代理对按两个 Char）。
2. **汉字判断**与 M4 一致：仅 `'\u4E00'..'\u9FFF'`。扩展 A/B、兼容区、`〇` 按非汉字原样保留（已知限制，不静默"修正"）。
3. 汉字全拼：`PinyinMatcher.syllables(单字).first()`；无音节或返回仍为原字 → `SEARCH_PINYIN_CONVERSION_FAILED`；多音字取 `pinyin4j` 首个读音；无声调；`ü → v`。
4. 汉字首字母：取上述音节首字符并大写（`zh/ch/sh → Z/C/S`）；只对汉字生成。
5. **非汉字原样保留**：ASCII 字母、数字、标点、空白、符号、emoji 均不转换、不改大小写、不删除、不插分隔符。
6. 不做声调处理、多音字消歧、同音替换、简繁转换。
7. `Char.isISOControl()` 的输入在转换前拒绝 → `SEARCH_KEYWORD_INVALID`（不进入 pinyin4j）。
8. 转换后为空或全空白 → `SEARCH_KEYWORD_EMPTY`。
9. 长度：原始 ≤64（调度层）；转换后统一 ≤128；VK 另限 ≤32（**第一版暂定安全值**）；超限动作前失败、不截断。
10. 不 trim：保留用户空格/标点；纯空格在转换层拒绝。

### 8.3 示例

| 原始 | `ORIGINAL` | `PINYIN_INITIALS` | `PINYIN_FULL` |
|---|---|---|---|
| 西游记 | 西游记 | `XYJ` | `xiyouji` |
| 电影2026 | 电影2026 | `DY2026` | `dianying2026` |
| ABC西游记 | ABC西游记 | `ABCXYJ` | `ABCxiyouji` |
| A-B 西游记 | A-B 西游记 | `A-B XYJ` | `A-B xiyouji` |

> 上表为规则演算，不是 M4 现有测试用例。标点/空格原样保留；VK 遇到 `-`/空格/中文标点会报缺键。

### 8.4 与现有拼音封装的关系

| 需求 | 现有封装 | 处置 |
|---|---|---|
| 无声调全拼 | 有（`pinyinString`） | 复用依赖与音节能力 |
| 拼音首字母 | **无公开方法** | 由 `syllables()` 首字符派生，写在 E3 转换器内 |
| 保留英文大小写 | **不满足**（非汉字统一小写） | 逐字符判断，汉字才交给 pinyin4j |
| 失败类型 / 长度上限 | **无** | 由搜索模块自带错误码与长度检查 |

**选定方案 A（E3 实施）**：在 `automation/search/` 新增薄转换器 `DefaultSearchKeywordConverter`（实现 `SearchKeywordConverter` 接口），逐字符判断，仅汉字调用 `PinyinMatcher.syllables(单字)`，非汉字原样追加；首字母取音节首字符大写。

- 不新增第二套拼音库（禁止 TinyPinyin/HanLP 等）；不修改 `PinyinMatcher` 语义、`DefaultIntentParser` 匹配顺序、`AppRegistry` 数据与阈值；M4 回归测试必须保持通过。
- 依赖方向 `automation/search` → `parser/pinyin/PinyinMatcher`（只读复用），M4 不反向依赖搜索模块。
- 备选方案 B（给 `PinyinMatcher` 增加新纯函数）属于修改 M4，E1 不采用，需项目负责人批准并补 M4 回归。

---

## 9. 虚拟键盘与坐标规则

### 9.1 档案组织与加载

```text
APK 默认：tv/src/main/assets/键盘/<profileId>.json
用户覆盖：<TV filesDir>/键盘/<profileId>.json
```

- `<profileId>` 匹配 `^[a-z][a-z0-9_]{0,63}$`，与文件主干一致。
- 用户同 ID 文件**整文件覆盖**默认；用户文件损坏/校验失败**不得**回退默认，本次加载明确失败。
- 先用 `StrictJsonParser` 严格解析，再做 Keyboard Schema 校验；单文件 ≤256 KiB；未知字段拒绝。
- 键盘档案是**独立 Store**，不改变 `PageConfigLoader` 的页面扫描；**不得**放进 `辅助器/<pkg>/` 根目录以免被当作页面配置。

### 9.2 档案 Schema

| 字段 | 类型 | 必填 | 校验 |
|---|---|---:|---|
| `schemaVersion` | integer | 是 | 必须为 JSON 整数 `1`（`"1"`/`1.0`/`true` 拒绝） |
| `packageName` | string | 是 | 合法包名，1～255；必须与目标包精确相等 |
| `layoutName` | string | 是 | trim 后 1～64；可为中文 |
| `referenceWidth` / `referenceHeight` | integer | 是 | 1～10000；仅记录采集基准，不参与运行时换算 |
| `switchKey` | object | 否 | `{x,y}` 归一化点 |
| `switchWaitMs` | integer | 否 | 0～5000（暂定值）；仅当 `switchKey` 存在时合法 |
| `submitButton` | object | 否 | `{x,y}`；`submit=true` 时必填 |
| `keys` | object | 是 | 1～64 个键；键名 `^[A-Za-z0-9]$`；值为 `{x,y}` |

示例（**坐标全为占位，必须 T1 实采后替换**）：

```json
{ "schemaVersion": 1, "packageName": "com.example.tv",
  "layoutName": "Example TV 26 键（占位）",
  "referenceWidth": 1920, "referenceHeight": 1080,
  "switchKey": { "x": 0.5, "y": 0.72 }, "switchWaitMs": 800,
  "submitButton": { "x": 0.92, "y": 0.72 },
  "keys": { "a": { "x": 0.10, "y": 0.45 }, "b": { "x": 0.18, "y": 0.55 },
            "c": { "x": 0.26, "y": 0.45 }, "x": { "x": 0.18, "y": 0.35 },
            "y": { "x": 0.26, "y": 0.35 }, "j": { "x": 0.66, "y": 0.55 },
            "0": { "x": 0.10, "y": 0.80 }, "2": { "x": 0.18, "y": 0.80 } } }
```

- `keys` 键名被限制为单个 ASCII 字母/数字，本身**无法表达 T9 的"一键多字符 + 多击次数"**——这是"不是 T9"在 Schema 层的体现。
- 档案必须能明确表达**实际可用**的字符键；应用键盘上不存在的字符不得登记；只有小写键时只登记小写。
- 不接受 `deleteKey`/`clearKey`/`spaceKey`/`candidateBar`/`t9MultiTapMs` 等未确定字段。

### 9.3 坐标换算（尺寸来源唯一）

**【源码事实】** `AccessibilityServiceActionPerformer.tap()` 使用 `service.resources.displayMetrics` 校验坐标（非负 + 越界判定），这是**全项目唯一屏幕尺寸口径**。

```text
displayWidthPixels, displayHeightPixels = 与 Tap 相同的 service.resources.displayMetrics
screenX = round(normalizedX * displayWidthPixels).coerceIn(0, displayWidthPixels - 1)
screenY = round(normalizedY * displayHeightPixels).coerceIn(0, displayHeightPixels - 1)
```

- 档案与 `entry` 仍只用 0～1 归一化坐标；运行时用上述宽高换算。
- **不建立第二套尺寸体系**：不使用 `Display.getRealMetrics`、不使用 API 30 `WindowMetrics`、不读 `referenceWidth/Height` 换算、不从节点 bounds 反推屏幕尺寸、不做 Insets/状态栏/导航栏补偿。
- 换算结果裁剪到 `[0, dim-1]`，不会出现"换算通过但 Tap 判越界"。`displayMetrics` 不可用（≤0）→ `SEARCH_DISPLAY_METRICS_UNAVAILABLE`，零点击，不退回默认 1920×1080。
- 若未来 Tap 更换尺寸来源，增强搜索**跟随复用**，不允许两套坐标标准。
- `SearchDisplayMetricsProvider` 是**极薄只读端口**，生产实现只有一种（读同一服务实例的 `displayMetrics`），存在目的仅为测试注入；不是"尺寸来源选择器"，无 `getRealMetrics` 实现、无 fallback 链。

### 9.4 等待规则

1. 每次点击之间用全局动作间隔（默认 300ms，0～2000ms）。
2. `switchWaitMs`（0～5000ms）**优先于**全局间隔，且**只作用于**切换键点击后、第一个字符前。
3. 其他位置（入口后、字符间、提交前）一律用全局间隔。
4. 所有等待是固定 `delay()`，不等待"键盘出现/文本变化/结果出现"，等待后不重新观察页面。
5. 一次搜索开始时读取一次全局间隔快照；档案在本次搜索开始时加载一次。
6. 等待计入 Dispatcher 整体 15s 超时；取消时 `delay()` 必须可取消；**不使用阻塞 `Thread.sleep`**。

### 9.5 字符查找

1. 转换后关键词逐 `Char` 拆分（v1 不支持 emoji 键）。
2. 先按原字符精确查 `keys`。
3. 未找到且为 ASCII 字母 → 尝试相反大小写。
4. 仍未找到 → `SEARCH_KEYBOARD_KEY_MISSING`（带字符与下标），**零点击失败**。
5. 预检完成全部字符查找；任一缺失则不执行任何点击，不产生半截关键词。
6. 不跳过缺失字符、不用空格替代、不猜坐标、不换布局、不切换 T9/26 键。
7. 同一字符只允许一个坐标（重复键由严格 JSON 检查拒绝）。
8. **【待真机确认】** 档案只有小写键而关键词含大写（如 `XYJ`）时，点击小写键后应用实际输入大小写、搜索是否大小写不敏感，必须 T1 实测；执行器不验证输入框文本。

### 9.6 失败、取消与部分输入

- 缺键、档案缺失/无效、包名不匹配、提交按钮缺失：均在点击前失败。
- 任一 Tap 失败 → 停止，`SEARCH_KEY_TAP_FAILED`，details 含 `charIndex/char/keyX/keyY/underlyingError`；不重试、不退格、不清空。
- 执行中取消/整体超时 → 已发出的点击可能已造成部分输入；结果按 `CANCELLED`/`TIMEOUT` 报告，details 标 `partialInputPossible=true`，不自动清理。
- 不验证输入框文本、键盘是否展开、搜索是否提交。

### 9.7 坐标采集要求（人工，非 E1 工具）

- 坐标**只能通过 T1 实采获得**，**不得**根据截图或图片目测估算。
- 采集对象至少覆盖：入口、切换键、每个字符键、提交键；每项必须留下可复核证据（截图 + 分辨率 + 点击结果）。
- 自绘键盘没有可用节点时按人工逐键采集处理；有节点时取其中心。
- 未实测的坐标一律标 TODO，**不得作为正式资产**。

> 具体采集步骤、记录表格式与判定方法归 `M5_E_Test_Plan.md`，本节只保留设计侧约束。

---

## 10. Root 执行安全设计

### 10.1 定位

Root **不是**搜索方式，只是 `EXPLICIT_INTENT` / `DEEP_LINK` 的执行通道；`method` 枚举中没有 `ROOT`。
`execution=APP` 失败不得改用 ROOT；`execution=ROOT` 失败不得改用 APP。

### 10.2 复用既有三项接口（不新增接口）

| 检查 | 调用 | 失败映射 |
|---|---|---|
| 授权 | `checkAvailability()` | `DENIED` → `SEARCH_ROOT_PERMISSION_DENIED`；`SU_NOT_FOUND`/`UNKNOWN` → `SEARCH_ROOT_UNAVAILABLE` |
| 命令存在 | `hasCommand("am")` | `SEARCH_ROOT_COMMAND_NOT_FOUND` |
| uid / SELinux 域 | `execute(["runcon","u:r:shell:s0","id"], 探测超时)`，要求 stdout 含 `uid=0` 且域为 `u:r:shell:s0` | 按 stderr 特征 → `SEARCH_ROOT_SELINUX_DENIED` / `SEARCH_ROOT_COMMAND_NOT_FOUND`；无 `uid=0` → `SEARCH_ROOT_PERMISSION_DENIED` |

- 三项能力均为**已存在**的接口方法，E2 **不新增任何 gateway 接口**，不建第二套 gateway，不在搜索模块重复实现 shell 引用与命令执行。
- 探测通过后可缓存（与按键注入器 `verified` 缓存策略一致：成功缓存、失败清除重检）；两侧判定规则不得漂移。
- **【待真机确认】** 检查链三项超时（各 3s）+ 命令 5s 最坏串行 ≈14s，接近 Dispatcher 15s 上限（§16.2 E1-Q5）。

### 10.3 固定形态与禁止项

```text
runcon u:r:shell:s0 am start -n <targetPackage>/<componentClass> [typed extras]
runcon u:r:shell:s0 am start -a android.intent.action.VIEW -d <uri> -p <resolvedPackageName>
```

- 程序固定 `runcon`/`am`/`start`；Extra 选项只允许 `--es/--ei/--el/--ez/--ef`。
- argv 逐元素原样交给 `RootShellGateway.execute()`，**不预拼接、不预加引号**，由 gateway 统一 `shellQuote`。
- 搜索侧唯一 Root 入口是 `RootSearchIntentLauncher`；coordinator、各 executor、UI/HTTP 层**不得**直接调用 gateway。
- 禁止：`sh`、`-c`、`input`、`pm`、`settings`、`cmd`、`rm`、`chmod`、`setenforce`、`mount`、`sendevent`、`uinput`、重定向、管道、`;`、`&&`、`||`、`$()`、反引号。
- JSON 中不存在 `shell`/`command`/`args`/`argv`/`script` 字段，出现即 `UNKNOWN_FIELD`。
- 不修改 SELinux 模式、不 `setenforce`、不加宽 `allow`、不扩大权限范围、不 `--user` 切换、不 `-f` 强启。

### 10.4 长度与校验

| 对象 | 规则 |
|---|---|
| targetPackage | 合法包名，≤255；必须属于已加载包配置且已安装 |
| component | 全限定类名，≤255；以 targetPackage + `.` 开头；无 `/`、空白、控制字符、shell 元字符 |
| extra key | 1～128；`^[A-Za-z][A-Za-z0-9_.-]*$`；不重复 |
| extra value | 模板 1～256；string 最终值 1～512；无 ISO 控制字符；按 type 严格解析 |
| URI | 模板 ≤2048；最终 ≤4096；已编码；无控制字符 |
| extras 数 | ≤16 |
| argv 数 | ≤64 |
| 单参数长度 | 任一最终 argv 元素 ≤4096，并满足字段更严上限（string Extra ≤512、key ≤128、component/package ≤255、URI ≤4096） |
| 命令总长 | 引用拼接后（含退出码标记）≤16384；超出在调用 gateway **之前**失败（`SEARCH_ROOT_COMMAND_TOO_LONG`） |

- 命令总长由 8192 上调为 16384 的原因：字段全合法的最坏组合（16 个 string extras × (`--es` + key ≤128 + value ≤512 + 分隔符) + `-n` 参数（包名 + `/` + 组件 ≤511）+ 固定头部 + 退出码标记 ≈ 1.1 万）已超过旧值。
- 病态值（value 内大量单引号触发 ~4 倍转义放大）可能触发该上限——这是执行期资源安全边界，不是字段口径矛盾；触发时明确失败、不截断、不放宽字段上限。
- 总长检查在搜索启动器内、调用 gateway 之前进行；预估复用 gateway 同一引用规则做**纯长度计算**，不拼接执行命令。
- 非法值不得"截断后执行"。

### 10.5 执行与结果判定

- 超时固定 **5000ms**，不新增无限等待、不重试。
- `timedOut` → `SEARCH_ROOT_TIMEOUT`；`exitCode != 0` 按 stderr 特征映射（AVC → `SEARCH_ROOT_SELINUX_DENIED`；permission denied → `SEARCH_ROOT_PERMISSION_DENIED`；not found → `SEARCH_ROOT_COMMAND_NOT_FOUND`；killed/137 → `SEARCH_ROOT_COMMAND_FAILED`；无退出码标记 → `SEARCH_ROOT_COMMAND_FAILED`（`exit_status_unknown`））。
- `exitCode == 0` 仍需扫描输出：`AVC: denied` → SELinux 拒绝；`NullPointerException`/`DeadObjectException`/`FATAL EXCEPTION`/`Killed` → 命令失败；`Error:`/`Exception`/`Permission Denial`/`does not exist` → `SEARCH_INTENT_LAUNCH_FAILED`；`Warning: Activity not started…top-most instance` → 启动请求被接受（不判失败）。
- 退出码 0 不等于用户目标达成；输出无错误特征也不等于搜索结果出现。
- 首次 Root 授权需在 TV 应答 SuperSU 弹窗，3s 可用性检查可能返回 `ROOT_UNAVAILABLE`；不通过重试或延长等待掩盖，用户需先完成授权。

### 10.6 已验证 / 未验证分界

| 事项 | 状态 |
|---|---|
| `RootShellGateway` 三方法、`su -c` + 引用 + 退出码标记 + 4 KiB + 轮询超时 | **源码已确认** |
| `runcon u:r:shell:s0 input keyevent` 按键注入（DPAD_UP/DOWN/LEFT/RIGHT/CENTER） | **T1 已验证**（M5-D4） |
| 央视频 `am start` + `--es search_key`（经 `su 0 runcon` 通道） | **独立测试已验证 + 真机现象已观察** |
| 生产 `SuRootShellGateway`（`su -c`）执行 `am start` | **尚未验证** |
| `su -c` 与 `su 0 runcon` 等价性 | **尚未验证** |
| `am` 对 `--el`/`--ef` 的支持（Android 7.1） | **尚未验证** |

**不得**声称现有 Root 通道已通过 T1 搜索验证；E2 必须经生产 App 内链路复测（§15）。
复测的具体操作步骤、输入组合与判定标准归 `M5_E_Test_Plan.md`；本节只界定"能否声称已验证"。

---

## 11. 执行、等待、串行与取消

### 11.1 动作执行复用

| 路径 | 构建 | 执行 | 原因 |
|---|---|---|---|
| 专用 `GENERAL` / `VIRTUAL_KEYBOARD` | `SearchActionRunner` 生成步骤序列 | 经 `MacroActionExecutor` 逐步执行 | 需要 `switchWaitMs`（宏无法表达）与 >20 步（VK 32 字符） |
| 专用 `EXPLICIT_INTENT` / `DEEP_LINK` | `SearchLaunchChannel` | APP `startActivity` / ROOT `am start` | 不产生设备动作序列 |
| 内置通用 | `MacroBuilder` 通用入口 | `MacroExecutor`（既有 2 步宏） | 完全复用既有构建与执行，不新增机制 |

- **【已确定设计】** 不新增 `MacroAction` 类型（不加 Delay），不修改 `DefaultMacroExecutor` 语义。
- **【已确定设计】** `SearchActionRunner` 与 `DefaultMacroExecutor` 共用同一 `MacroActionExecutor` 与同一 `MacroExecutionConfigSource`，不建立第二套动作队列或第二套间隔实现。
- 通用分支的宏只有 2 步，仍经 `Macro.create` 校验（非空、≤20 步、参数合法）。

### 11.2 串行域（准确表述）

- **【已确定设计】** 搜索动作全部经既有 `MacroActionExecutor` 逐个发出，由 `MacroTvCommandExecutor.execute()` 在正常 Dispatcher worker 协程内**同步等待**整个序列完成；不得 `launch`/`async`、另建 worker 或第二队列逃逸该串行域。
- **【源码事实】** `CommandDispatcher.workerLoop()` 等上一任务结束才取下一任务；正常语音任务 A 的搜索未结束时，任务 B 不会开始。
- **【源码事实】** `DefaultMacroExecutor`/`AndroidMacroActionExecutor`/`AccessibilityActionBridge`/`SuRootShellGateway` 本身**没有跨调用全局锁**。
- **【源码事实】** `/api/v1/dev/key-test` 绕过 Dispatcher，`KeyTestCoordinator.executionMutex` 只保护自身请求，与正常链路共用 `MacroActionExecutor` 但无共享锁，可在搜索步骤之间插入其他设备动作。
- **【已确定设计】** 该旁路是**第一版接受的已知开发工具并发限制**：不修改 M5-D、不新增第二套队列、不新增共享锁，也不作为 E2 阻塞条件。
- 允许声明的准确边界：**正常 Dispatcher 任务之间串行 ≠ 所有设备动作全局互斥。**

### 11.3 等待

- 等待一律是可取消的协程 `delay()`，不使用阻塞 `Thread.sleep`。
- 全局间隔在一次执行开始时读取**一次**快照，执行中设置变化不改变本次节奏。
- 等待计入 Dispatcher 整体 15s 超时；不盲目重试、不跳过失败步骤、不自动重新观察页面。

### 11.4 取消与超时

- 取消从 Dispatcher 任务协程透传到每个等待与动作；`CancellationException` 必须继续抛出，不得吞掉转成普通失败。
- 整体超时由 Dispatcher 决定，**E1 不延长**。
- 超时/取消时已发出的动作可能已产生部分输入或已启动页面；结果按 `CANCELLED`/`TIMEOUT` 报告并标记 `partialInputPossible`，不自动清理。

### 11.5 非闭环硬约束

- 不在每步动作后重新观察页面；不判断最终页面是否符合预期；不自动重试；不动态切换操作方式；不自动升级执行能力。
- 不引入"观察 → 动作 → 再观察 → 验证"的持续闭环。
- 固定 `delay` 只表示时间间隔，**不表示等待页面条件成立**。

---

## 12. 错误处理与结果语义

### 12.1 结果模型

```kotlin
// 示意，不是已实现代码
data class SearchExecutionResult(
    val success: Boolean,
    val route: SearchRoute,          // DEDICATED / GENERIC
    val configState: SearchConfigState,
    val errorCode: String? = null,
    val message: String,
    val method: String? = null,      // 仅 DEDICATED
    val targetPackage: String? = null,
    val queryFormat: String? = null, // 仅 DEDICATED
    val originalQuery: String = "",
    val convertedQuery: String? = null,
    val stepCount: Int = 0,
    val executedStepCount: Int? = null,
    val details: Map<String, String> = emptyMap()
)
```

- `route` 与 `configState` 是**必备字段**：它们让"配置缺失走了通用分支"这类事实可被查询，而不是被合并进错误码。
- 成功映射 `ExecutionResult.success`，details 固定：`searchRoute`、`searchConfigState`、`searchMethod`（专用时）、`searchQueryFormat`、`searchOriginalQuery`、`searchConvertedQuery`、`searchStepCount`、`searchSubmitted`、`goalVerified="false"`、`searchResultVerified="false"`。
- 失败映射 `ExecutionResult.failure`，details 加 `searchStage`（`resolve_config`/`page_match`/`route`/`convert`/`entry`/`input`/`submit`/`launch`/`root`）+ `searchError` + 底层错误。
- 不新增上游任务状态，不修改 `CommandDispatcher` 职责；`CANCELLED`/`TIMEOUT` 仍由任务状态表达。

### 12.2 错误码（分组）

| 分类 | 错误码 | 触发 |
|---|---|---|
| 目标 | `SEARCH_TARGET_PACKAGE_UNRESOLVED` | 无显式目标包且快照无包名 |
| 目标 | `SEARCH_TARGET_NOT_FOREGROUND` | 显式目标包 ≠ 当前前台包 |
| 目标 | `SEARCH_TARGET_NOT_INSTALLED` | 目标包未安装 |
| 配置 | `SEARCH_CONFIG_INVALID` | Loader/Validator 判定无效；details 带原因码 |
| 页面 | `SEARCH_PAGE_SNAPSHOT_UNAVAILABLE` | 快照不可用/不稳定/识别错误/包名缺失 |
| 页面 | `SEARCH_PAGE_NOT_MATCHED` | 当前应用页面零命中 |
| 页面 | `SEARCH_PAGE_CONFLICT` | 多个页面同时命中 |
| 关键词 | `SEARCH_KEYWORD_EMPTY` / `SEARCH_KEYWORD_INVALID` / `SEARCH_KEYWORD_TOO_LONG` | 空/控制字符/超长 |
| 关键词 | `SEARCH_PINYIN_CONVERSION_FAILED` | 某汉字无音节 |
| 入口 | `SEARCH_ENTRY_TAP_FAILED` | 专用 GENERAL/VK 或通用分支点击搜索入口失败 |
| **通用** | `SEARCH_ENTRY_NOT_FOUND` | 通用分支快照内 0 个"搜索"候选 |
| **通用** | `SEARCH_ENTRY_AMBIGUOUS` | 通用分支 ≥2 个候选，拒绝挑选 |
| 输入 | `SEARCH_SET_TEXT_FAILED` | SetText 明确失败（含通用分支） |
| 提交 | `SEARCH_SUBMIT_FAILED` | `DPAD_CENTER` 或 VK 提交按钮点击失败 |
| 键盘 | `SEARCH_KEYBOARD_PROFILE_NOT_FOUND` / `_INVALID` / `_PACKAGE_MISMATCH` | 档案缺失/无效/包名不符 |
| 键盘 | `SEARCH_KEYBOARD_KEY_MISSING` / `SEARCH_KEYBOARD_SUBMIT_KEY_MISSING` | 缺键/缺提交按钮 |
| 键盘 | `SEARCH_KEY_TAP_FAILED` / `SEARCH_DISPLAY_METRICS_UNAVAILABLE` | 点击失败/尺寸不可用 |
| Intent | `SEARCH_COMPONENT_INVALID` / `SEARCH_COMPONENT_OUTSIDE_PACKAGE` | 组件非法/不属于目标包 |
| Intent | `SEARCH_EXTRA_INVALID` / `SEARCH_EXTRA_KEY_INVALID` / `SEARCH_EXTRA_DUPLICATE_KEY` | extras 结构/key 非法/重复 |
| Intent | `SEARCH_EXTRA_TYPE_CONVERSION_FAILED` / `SEARCH_PLACEHOLDER_TYPE_INVALID` / `SEARCH_INTENT_KEYWORD_EXTRA_MISSING` | 类型转换/占位符类型/无关键词 Extra |
| Intent | `SEARCH_INTENT_LAUNCH_FAILED` | 启动请求明确失败 |
| DeepLink | `SEARCH_DEEP_LINK_URI_INVALID` / `SEARCH_DEEP_LINK_PACKAGE_MISMATCH` | URI 非法/包名不一致 |
| Root | `SEARCH_ROOT_UNAVAILABLE` / `_PERMISSION_DENIED` / `_COMMAND_NOT_FOUND` / `_SELINUX_DENIED` / `_TIMEOUT` / `_COMMAND_TOO_LONG` / `_COMMAND_FAILED` | 见 §10 |
| 上限 | `SEARCH_ACTION_LIMIT_EXCEEDED` | 搜索步骤数超 40 |
| 通用 | `SEARCH_EXECUTION_ERROR` | 未归类异常（不得吞掉取消） |

- **本版不再产生 `SEARCH_CONFIG_MISSING`**（见 §5.10）；"配置缺失"通过 `configState` 表达。
- `SEARCH_PAGE_NOT_MATCHED` / `SEARCH_PAGE_CONFLICT` **只在 `CONFIG_LOADED` 路径上可能产生**：`CONFIG_MISSING` 未做页面匹配，
  不可能报"页面未匹配"；`CONFIG_INVALID` 在页面匹配之前已按配置错误失败。
- 与既有 `ErrorCodes` 的关系：`ROOT_*` 已存在，但搜索运行时统一用 `SEARCH_ROOT_*` 作为 `searchError`，底层 details 保留 `rootStatus`/`rootExitCode`/`rootStderr`；不得两套并存。

### 12.3 执行完成 ≠ 搜索成功

| 概念 | 本模块是否判断 |
|---|---|
| 搜索动作已执行 | 是（动作按顺序发出、底层无明确错误） |
| 搜索已提交 | 只记录"已发送"（专用 `submit=true` 时）；通用分支固定不提交 |
| 搜索结果已出现 | **否** |
| 找到目标影片 | **否** |
| 已进入播放页/正在播放 | **否** |

- 成功消息必须带 `goal not verified` 语义；details 固定 `goalVerified=false`、`searchResultVerified=false`。
- 不得把 `EXECUTED` 或 `success=true` 解释为"搜索成功/已找到/已播放"。
- T1 人工观察可作为业务证据，但不得写成执行器自动判定，不得接入生产逻辑。

### 12.4 日志与隐私

- 沿用 `android.util.Log`，固定 TAG（如 `EnhancedSearch`），key=value；字段含 `time/eventId/commandId/module/stage/event/durationMs/resultCode`；`taskId` 当前无来源，记录 `unavailable` 并保留 `commandId`，不得伪造。
- 必记业务字段：`targetPackage`、`route`、`configState`、`method`（专用时）、`queryFormat`、`originalQuery`、`convertedQuery`、`stepIndex/stepName`、耗时、失败原因。
- 记录 `originalQuery`/`convertedQuery` 的**目的**是诊断"转换是否符合预期/是否因转换导致搜不到"；范围仅限 `SearchMedia.query` 与转换输出，**不扩展到完整语音文本/ASR transcript**。
- 不记录：Root 凭据、SuperSU 内容、配对 Token、Cookie、Authorization、完整 Extra 值集合、完整 URI（只记 `extraCount`/key/type/`uriScheme`/`uriLength`）、失败时的 Root 命令全文（只记固定程序、component、退出码、stderr 摘要 ≤200 字符）。
- 日志值做长度上限与 ISO 控制字符清洗，不换行输出；不长期保存搜索词到文件/诊断包。
- 正式发布环境的搜索词脱敏（掩码/截断/哈希）需另行评审，本轮不做脱敏管线。

---

## 13. 长度限制与暂定安全值

### 13.1 性质声明

下表全部数值是**第一版初始安全边界**，用于让 E2～E7 有明确、可复现的失败边界，**不是永久架构契约**：

- 大部分未经过 T1 验证；E2～E7 通过实测验证合理性。
- 调整前**必须先记录实测数据**（实际耗时、实际长度、失败位置、失败码），再评审最小调整方案。
- **不允许因某个测试暂时失败就自动放宽全部限制**；每次调整要指明调整项、依据、影响的配置。
- 调整属设计变更，须在阶段报告与本文件登记；不得在代码里悄悄改常量而不留记录。
- 不截断：任何超限都是失败，不是裁剪后继续。

### 13.2 汇总表

| 上限 | 值 | 校验时机 | 主要校准阶段 |
|---|---:|---|---|
| 原始 query | 64 UTF-16 | 调度层（既有，不改） | E2 复核 |
| 转换后关键词（专用 Intent/DeepLink/GENERAL） | 128 UTF-16 | 执行前 | E3/E2 |
| 转换后关键词（VK） | 32 UTF-16 | 执行前（零点击） | E4 |
| Extra 模板值 / string 替换后最终值 | 256 / 512 字符 | 加载期 / 执行期 | E2 |
| Extra 数量 | 16 | 加载期 | E2 |
| URI 模板 / 最终 URI | 2048 / 4096 字符 | 加载期 / 执行期 | E2 |
| 搜索动作步数 | 40 | 构建后执行前 | E2/E4 |
| 单宏步数（既有 `MAX_MACRO_STEPS`） | 20 | 构建期 | 既有 |
| Root 单参数长度 | ≤4096 UTF-16 + 字段更严上限 | 构造 argv 后、调用 gateway 前 | E2 |
| Root 命令总长（引用拼接后含退出码标记） | 16384 字符 | 调用 gateway 前 | E2 |
| Root 命令超时 | 5000 ms | 每次 Root 执行 | E2 |
| Root 检查链单项超时 | 各 3000 ms | 每次检查 | E2 |
| 整体任务超时 | 15000 ms | 任务级（既有 Dispatcher） | E2/E4 只记录，不延长 |
| 键盘档案 `keys` / `layoutName` | 64 项 / 64 字符 | 加载期 | E4 |
| `referenceWidth/Height` | 1～10000 | 加载期 | E4 |
| `switchWaitMs` | 0～5000 ms | 加载期 | E4 |
| argv 元素数 | 64 | 构造后 | E2 |
| 全局动作间隔 | 默认 300 ms，0～2000 ms | 执行开始读一次 | 既有 |

### 13.3 同一限制的双阶段口径

- Extra `value` 对所有 type 均限 1～256、非空白、无 ISO 控制字符；只有 `string` 可含 `{keyword}`；替换后最终值 1～512。
- Deep Link 模板 1～2048；替换并编码后最终 URI 1～4096；最终 URI 同时是 Root `-d` 的单参数，不存在第二套 argv URI 上限。
- Root 任一最终 argv 元素 ≤4096，同时满足字段更严上限（Extra ≤512、key ≤128、component/package ≤255、URI ≤4096）。
- Validator 校验加载期可确定的值；运行时在替换/转换/编码/argv 构造后**重新**校验最终值；两者不得各自发明不同数值，也不得靠截断"通过"。

### 13.4 VK 时序风险（待实测）

32 字符时动作序列可能是：入口 Tap + 切换 Tap + `switchWaitMs`（最高 5000ms）+ 32 次字符 Tap + 提交 Tap。按默认 300ms 间隔粗算字符间隔已 ≈9.6s，叠加后**可能逼近或超过 15000ms**。

- E4 必须实测并记录耗时数据（单次 Tap 耗时、整体耗时、失败位置与失败码类型）；测量方法与输入组合归 `M5_E_Test_Plan.md`。
- 若确不足：先记录数据，再评审最小调整方案（如按实测下调 VK 上限、或在 E4 任务书内调整 `switchWaitMs` 默认/上限），并登记。
- **不提前增加动态超时机制**（不做按字符数动态预算、不做执行中延长、不做分段超时链）；整体 15s 超时不由 E1 延长。

---

## 14. 模块职责与接口边界

### 14.1 新增组件（全部位于 `automation/search/`，均**尚未存在**）

| 组件 | 阶段 | 职责 | 不负责 |
|---|---|---|---|
| `EnhancedSearchCoordinator` | E2 | 统一入口；**路由决策**（DEDICATED/GENERIC/FAIL）；关键词转换调用；分发；结果与错误映射；日志。**路由输入为 `loadResult`（必选）与 `resolution`（仅 `CONFIG_LOADED` 时存在，其余状态为 null）** | 加载配置、调用 `HelperResolver`/`PageMatcher`、构建宏、重试、回退、结果识别 |
| `SearchConfigParser` | E2 | 把 `HelperResolver` 已提取的当前页 Search AST 映射为类型化 `SearchHelperConfig` | 页面匹配、扫描其他页面、完整 Schema 校验 |
| `GenericSearchBranch` | E2 | 通用分支：调用 `MacroBuilder` 通用入口构建 2 步宏 → 交 `MacroExecutor` 执行；不复制节点扫描 | 读取任何 `helpers`、关键词转换、提交、参数化 |
| `SearchKeywordConverter` / `DefaultSearchKeywordConverter` | E3 | 三种格式纯逻辑转换 | 搜索、点击、选输入法 |
| `GeneralSearchExecutor` | E2 | `Tap(entry)` → `SetText` → `[submit] PressKey(DPAD_CENTER)` | 判断搜索是否成功 |
| `ExplicitIntentSearchExecutor` | E2 | 构造类型化显式 Intent；APP/ROOT 启动 | 改写意图、自动切通道 |
| `DeepLinkSearchExecutor` | E2 | URI 编码、模板替换、`ACTION_VIEW` 启动 | 结果页识别 |
| `VirtualKeyboardSearchExecutor` | E4 | 档案解析、预检、逐字符 Tap、可选提交 | 识别输入是否生效、T9 |
| `SearchActionRunner` | E2/E4 | 以 `MacroActionExecutor` 顺序执行搜索步骤；全局间隔；失败即停；取消透传 | 观察页面、重试、回退、建第二队列 |
| `SearchLaunchChannel` / `AppSearchIntentLauncher` / `RootSearchIntentLauncher` | E2 | 最小平台抽象：APP `startActivity` / ROOT 固定 `am start` argv | 任意 Shell、通用命令执行 |
| `SearchDisplayMetricsProvider` | E2 | 极薄只读端口：返回与 Tap 同源的显示宽高；仅用于测试注入 | 第二套尺寸来源、Insets 补偿 |
| `KeyboardProfileStore` / `KeyboardProfileValidator` | E4 | 键盘档案读取、严格校验、用户覆盖 | 页面匹配、坐标自动采集 |

**命名纪律**：以上均为**计划新增**，不得在文档或报告中写成已存在类；`SearchConfigResolver`、`enhanced_search` 页面、包级 Search 定位器等旧概念**不再存在**，不得复活。

### 14.2 对既有代码的最小改动（两处集成 + 一处新增入口）

| 位置 | 改动 | 边界 |
|---|---|---|
| `PageConfigWhitelists` / `PageConfigValidator` | E2 注册 `search` 子 Schema 并做**单页**严格校验 | 不新增包级唯一性检查、不加特殊页排除、不改 `schemaVersion` |
| `MacroTvCommandExecutor` 的 SearchMedia 分支 | E2 改为：观察一次 → 解析目标包 → 前台包一致性检查 → 加载一次 → **按加载状态分流**（`CONFIG_INVALID`/`CONFIG_MISSING` 直接定路由且**不调用 `HelperResolver`**；仅 `CONFIG_LOADED` 调 `HelperResolver` 一次）→ 交 `EnhancedSearchCoordinator` | 不改其他动作分支、不改 `TvCommandExecutor` 契约；不对 `CONFIG_MISSING`/`CONFIG_INVALID` 调用 `HelperResolver` 或页面匹配 |
| `MacroBuilder` | 新增一个公开入口 `buildGenericSearch(query, snapshot, expectedPackage)`；函数体与现有私有 `genericSearch()` **完全相同**（仅可见性/入口名变化） | `buildSearchMedia()` 行为、`targetPackage` 拒绝、`SEARCH_HELPER_UNSUPPORTED`、既有测试全部保持不变；`genericSearch` 不被删除、不被重构 |

**（本节补充）配置状态 → 调用顺序的唯一权威**：`PageConfigLoader` 的返回值是**第一个也是唯一的分流依据**；
`HelperResolver` 与其内部的 `PageMatcher` 都在该分流**之后**、且**只在 `CONFIG_LOADED` 分支内**被调用：

```text
PageConfigLoader.reloadPackage(targetPackage)          // 1 次；唯一分流点
  ├─ CONFIG_MISSING → 只设置 configState = PACKAGE_CONFIG_MISSING，直接交 coordinator 定为 GENERIC
  │                    HelperResolver 未调用；PageMatcher 未执行
  ├─ CONFIG_INVALID → 只设置 configState = CONFIG_INVALID，直接交 coordinator 定为 FAIL
  │                    HelperResolver 未调用；PageMatcher 未执行
  └─ CONFIG_LOADED  → HelperResolver.resolve(...)      // 1 次；其内部 PageMatcher 1 次
                        → 交 coordinator 定为 GENERIC / DEDICATED / FAIL
```

- **禁止的写法**：先无条件 `helperResolver.resolve(...)`，再由 `coordinator` 依据 `loadResult` 决定是否采纳该结果。
  那会让 `CONFIG_MISSING` / `CONFIG_INVALID` 实际执行一次页面匹配（违反 §3.2、§5.4），并把"整包无配置"被迫表达成
  `HelperResolver` 的 `NotFound`，从而与 `Matched(definition=null)` 混淆（§2.3、§5.5）。
- **顺序责任归属**：分流发生在 `MacroTvCommandExecutor` 的接入点内（本表第 2 行）；`EnhancedSearchCoordinator`
  只接收 `loadResult` 与（条件存在的）`resolution` 做路由，**不自行调用** `PageConfigLoader`、`HelperResolver` 或 `PageMatcher`。
- §14.3 依赖图只表达依赖方向，**不表达调用先后**；调用先后由本段与 §15 决定，两处必须一致。

**为什么需要这一个入口**：通用分支必须与 M5-C 的入口发现规则**完全一致**，否则会出现两套"什么是搜索入口"的判断并逐渐漂移。
`genericSearch()` 当前为私有，新路由无法在不复制逻辑的前提下调用它；因此采用"仅公开入口、不改实现"的最小改动。

**明确否决的替代做法**：把 `action.targetPackage` 改写为 `null` 后复用旧入口——那会改写用户意图并丢掉包名一致性校验（§5.7）。

**若评审拒绝任何 M5-C 改动**：退路是在 `automation/search/` 实现 `GenericSearchBranch` 自己的入口发现，并**必须**附带一份等价性测试（同一快照下与 `MacroBuilder` 现有 2 步结果逐字段相同）+ 明确登记"两份判断可能漂移"的风险。本文件默认采用上表方案。

### 14.3 依赖方向

```text
app/AppContainer（唯一装配点）
  ├─ PageConfigLoader / PageMatcher / HelperResolver（既有）
  ├─ MacroBuilder（既有 + 1 个公开入口）
  ├─ MacroExecutor / MacroActionExecutor（既有）
  ├─ RootShellGateway（既有）
  ├─ EnhancedSearchCoordinator（新）
  │    ├─ SearchConfigParser
  │    ├─ SearchKeywordConverter（E3）
  │    ├─ GenericSearchBranch → MacroBuilder 通用入口 → MacroExecutor
  │    ├─ GeneralSearchExecutor / ExplicitIntentSearchExecutor
  │    ├─ DeepLinkSearchExecutor / VirtualKeyboardSearchExecutor
  │    ├─ SearchActionRunner → MacroActionExecutor
  │    └─ SearchLaunchChannel → App / Root launcher
  └─ MacroTvCommandExecutor（既有编排点）
```

- 新模块只依赖既有接口；`MacroTvCommandExecutor` 是唯一批准的集成点。
- 底层 `HelperResolver`/`MacroBuilder`/`DefaultMacroExecutor`/`AndroidMacroActionExecutor` **不反向依赖**搜索业务。
- 不引入 DI 框架，构造函数注入；搜索模块不直接读文件、不直接操作 `AccessibilityNodeInfo`。

### 14.4 API 24/25 兼容

| 能力 | API | 处理 |
|---|---|---|
| `dispatchGesture` / `GestureDescription` | 24 | 既有 D3 路径，`minSdk=24` 满足 |
| `ACTION_SET_TEXT` | 21 | 既有 SetText |
| `Intent.putExtra` / `ACTION_VIEW` / `Uri.encode` / `ComponentName` | 1 | 直接使用，无分支 |
| `startActivity` + `FLAG_ACTIVITY_NEW_TASK` | 1 | Application Context 必须加 |
| `Process.waitFor(timeout)` / `destroyForcibly()` | 26 | **禁止**；沿用轮询 `exitValue()` + `destroy()` |
| `resources.displayMetrics` | 1 | **唯一**尺寸来源 |
| `Display.getRealMetrics` / `WindowMetrics` | 17 / 30 | **不使用** |
| `Char.isISOControl()` / `lowercaseChar()` | Kotlin 标准库 | 可用 |

- 不抬高 `minSdk`；不为搜索引入 API 26+ 接口；不新增权限、不新增 `queries`、不新增 `exported` 组件。
- Android 10+ 后台启动限制、Android 11+ 包可见性不影响 T1（API 25），但**不得声称新系统已兼容**。

---

## 15. M5-E 阶段实施边界

> 阶段顺序与总体目标不变；本表只给目标、主要交付物、依赖与验收方向。详细测试步骤放 `M5_E_Test_Plan.md`。

| 阶段 | 目标与主要交付物 | 明确不做 | 依赖 / 验收方向 |
|---|---|---|---|
| **E0** | 应用搜索能力调查：央视频、银河奇异果的入口、Activity/Extra、可编辑性、键盘形态、提交方式、结果页特征 | 不改业务代码；不做大规模逆向 | 产出调查报告与未确定问题清单 |
| **E1** | 本文件：架构、配置契约、通用分支、执行规则、阶段边界 | 不实现代码；不创建正式资产 | 本文冻结评审通过 |
| **E2** | ① 注册 `helpers.search` 子 Schema + 单页严格校验；② `SearchConfigParser` / `EnhancedSearchCoordinator` 路由骨架；③ **内置通用搜索分支**（复用 `MacroBuilder` 通用入口 + `MacroExecutor`）；④ `GENERAL`（`DPAD_CENTER`、Tap 同源 displayMetrics）；⑤ `EXPLICIT_INTENT` APP/ROOT；⑥ `DEEP_LINK` APP/ROOT（可按任务书后移）；⑦ `MacroTvCommandExecutor` 旧拒绝点前接入，四种 method 与通用分支共用一次观察；⑧ 路由矩阵 JVM 测试（含"配置无效/执行失败不进入通用""`CONFIG_MISSING` 不做页面匹配"） | 不做 VK；不加拼音库；不改 M4/M5-A/B/C/D 语义；不做结果识别/选片/播放；不做正式多应用资产；不改造 key-test | 依赖 M5-D；`:tv` 全量回归；T1 验证生产 `su -c` 与 `su 0 runcon` 等价性、央视频 APP 通道、通用分支（含失败场景） |
| **E3** | `SearchKeywordConverter`：三种格式、复用 `PinyinMatcher.syllables`、长度/控制字符/失败码、与专用路径集成 | 第二套拼音库；改 `PinyinMatcher` 行为；多音字消歧/候选/纠错；VK 键位 | E2 配置模型稳定；M4 回归通过；词表测试 |
| **E4** | 键盘档案 Store/Validator（直接字符键）、assets + filesDir 覆盖、坐标换算（复用同源 provider）、`VIRTUAL_KEYBOARD` 预检/逐字符/提交、`switchWaitMs`、T1 时序与大小写实测 | T9 多击/候选/预测；删除/清空/空格/标点键；采集工具；自动布局识别/OCR；输入后验证；多档案回退；第二套尺寸来源 | E2/E3 完成；T1 坐标实采；32 字符时序数据 |
| **E5** | 正式 Search/Targets/Player 资产组织与校验、加载/覆盖/诊断、单应用配置评审 | 把应用规则写进 Kotlin；脚本/循环/优先级；结果识别自动判定 | E2/E4 稳定；Schema/Validator 评审；T1 采集 |
| **E6** | 银河奇异果完整流程：启动 → 识别 → 搜索 → 结果 → 选片 → 详情 → 选集 → 播放 → 实际播放验证（**进入前替换占位包名**） | 为单应用改通用引擎；把 `EXECUTED` 当业务成功；OCR；T9 临时扩展 | E5 + M5-G；T1 真实证据；包名已替换 |
| **E7** | 央视频搜索验证与跨应用复用；M5-E 最终验收 | 强制央视频选片/播放；为央视改通用执行器；未证实能力宣称 | E6；T1 真实证据；架构与质量验收 |

补充边界：

- E2 接入顺序（**本节是 E2 实施人员唯一需要照做的调用顺序**；保证最多一次观察、最多一次配置加载、
  仅 `CONFIG_LOADED` 时一次 `HelperResolver` 与一次 `PageMatcher`、一次路由）：

```text
1. snapshot = pageObserver.observe()                                  一次
     - 快照不可用 → FAIL SEARCH_PAGE_SNAPSHOT_UNAVAILABLE
2. targetPackage = action.targetPackage ?: snapshot.packageName
     - 缺失 → SEARCH_TARGET_PACKAGE_UNRESOLVED
     - 非空且 != snapshot.packageName → SEARCH_TARGET_NOT_FOREGROUND（不启动应用、不观察其他应用）
     - 未安装 → SEARCH_TARGET_NOT_INSTALLED
     （以上即"目标包解析 + 前台包一致性检查"，两者对所有搜索请求都执行一次）
3. loadResult = pageConfigLoader.reloadPackage(targetPackage)          一次
4. 根据 loadResult 分支（**唯一分流点**；分支本身早于任何 HelperResolver 调用）

     CONFIG_MISSING:
         不调用 HelperResolver
         不执行 PageMatcher
         route = coordinator.route(loadResult = CONFIG_MISSING, resolution = null, ...)   一次
             → GENERIC，configState = PACKAGE_CONFIG_MISSING
         → 直接跳到第 5 步的 GENERIC 分支

     CONFIG_INVALID:
         不调用 HelperResolver
         不执行 PageMatcher
         route = coordinator.route(loadResult = CONFIG_INVALID, resolution = null, ...)    一次
             → FAIL SEARCH_CONFIG_INVALID（带原因码，如 HELPER_SCHEMA_UNAVAILABLE）
         → 结束，不进入任何执行分支

     CONFIG_LOADED:
         resolution = helperResolver.resolve(Search, snapshot, packageConfig)   一次
             （HelperResolver 内部执行 PageMatcher 恰好一次）
         route = coordinator.route(loadResult = CONFIG_LOADED,
                                   resolution, snapshot, targetPackage)        一次
             - Matched(def=null)  → GENERIC（configState = PAGE_HELPER_ABSENT）
             - Matched(def!=null) → DEDICATED（SearchConfigParser 只类型化该 definition）
             - PageMatchFailed   → FAIL（未匹配/冲突/快照/包名）
             - 防御性 InvalidConfig / UnsupportedConfig → FAIL SEARCH_CONFIG_INVALID
5. 按 route 执行（GENERIC 或 DEDICATED）；执行后不再观察 / 匹配 / 解析 / 构建
```

- 第 3 步的返回值是**唯一分流点**，第 4 步的三种分支**互斥**：
  `CONFIG_MISSING` 与 `CONFIG_INVALID` 在第 4 步立即得到路由（`resolution = null`），**既不调用 `HelperResolver`
  也不执行 `PageMatcher`**；只有 `CONFIG_LOADED` 才继续调用 `HelperResolver` 一次，并据其页面匹配结果决定
  `GENERIC` / `DEDICATED` / `FAIL`。
- **不得**实现的旧流程：先无条件 `helperResolver.resolve(...)` 再让 `coordinator` 依 `loadResult` 决定是否采纳。
  该写法会让 `CONFIG_MISSING` 实际执行一次页面匹配，并使"整包无配置"被迫接受 `NotFound` 结论（§2.3、§5.5）。
- 三条分支的 `coordinator.route(...)` 都只调用**一次**，与 §0.4 第 3 条的"一次路由决策"对应；coordinator 是纯判定，
  **不回调 `PageConfigLoader` / `HelperResolver` / `PageMatcher`**（§14.2）。
- 通用分支的两个入口是**两条独立路径**：`CONFIG_MISSING`（第 4 步直接给出，未调用 `HelperResolver`）与
  `Matched(def=null)`（第 4 步 `CONFIG_LOADED` 分支的解析结果）。实现时不得共用一个"解析失败/无配置"的中间变量。

- E2 的 `DEEP_LINK` 可独立评审后并入；若任务书只做 Intent/Activity，字段仍保留，未实现字段必须被明确拒绝或标记未支持，不能静默忽略后声称支持。
- E5 才引入正式应用资产；E1～E4 的测试配置只放 `src/test/resources`，不打包进 APK。
- 每个阶段都要登记暂定安全值的实测数据（耗时、长度、动作数），只记录不擅自改值。
- 银河奇异果占位包名 `com.qiyi.video` 的替换责任在项目负责人；央视频真实包名/Activity/Extra 不受占位影响。
- E6/E7 的搜索结果识别、选片、选集、播放验证属后续业务模块，不是 Enhanced Search 的职责。

---

## 16. 最终设计决策摘要

### 16.1 决策清单

| 编号 | 决策 |
|---|---|
| D1 | 搜索能力分两类：专用配置搜索（四 method）与内置通用搜索；两者不是五种 method |
| D2 | 通用搜索由 `route=GENERIC` 表达，无配置、无 method、无参数，不写入 `method` 枚举 |
| D3 | 通用搜索只允许两个入口，且是两条不同路径：`PACKAGE_CONFIG_MISSING`（`CONFIG_MISSING`，**不调用 `HelperResolver`、不执行页面匹配**）与 `PAGE_HELPER_ABSENT`（`Matched(def=null)`，**已调用 `HelperResolver`、已完成一次唯一匹配**）；两者语义不同，永不合并 |
| D4 | 配置无效、页面零命中、页面冲突、快照不可用、目标包不符一律失败，**不进入**通用搜索 |
| D5 | 专用搜索执行失败不触发通用搜索；通用失败也不回查专用 |
| D6 | 通用搜索复用 `MacroBuilder` 通用入口（唯一可见"搜索"控件 → `Tap + SetText`），不复制实现、不参数化 |
| D7 | 通用搜索固定不提交、固定不转换关键词（原文） |
| D8 | 四种专用 method 都要求：有效快照 + 目标包解析 + 前台包一致性检查（三者对所有搜索请求都必需），并在 `CONFIG_LOADED` 后通过**一次唯一页面匹配**选定本页 `helpers.search`。`GENERIC` 的 `CONFIG_MISSING` 路径**不要求页面唯一匹配**（但仍要求有效快照、目标包明确、前台包一致）；`GENERIC` 的 `Matched(def=null)` 路径则要求配置加载成功并完成一次唯一匹配 |
| D9 | 页面级辅助器原则适用于 `search/targets/player/numbering`；`targets` 是每页一个集合，集合内可含多个目标 |
| D10 | 禁止跨页借用/继承/合并/默认补全；同页默认→用户整文件替换属 M5-B 既有选源，不是继承 |
| D11 | 目标包：null 用快照包名；非空必须等于快照包名；任何情况不自动启动其他应用 |
| D12 | 不适用字段严格拒绝；未知字段拒绝；method 专属字段必须完整合法 |
| D13 | `PageConfigValidator` 唯一权威结构校验；`SearchConfigParser` 只类型化；运行时只校验动态最终值 |
| D14 | Root 只是 Intent/DeepLink 通道，复用三项既有接口，固定 `am start` 形态，通道不互相降级 |
| D15 | 虚拟键盘第一版只支持直接字符键盘（非 T9）；缺一键零点击；点击失败即停 |
| D16 | 坐标尺寸唯一来源 `resources.displayMetrics`；不建第二套体系；不做 Insets 补偿 |
| D17 | 结果语义固定 `goalVerified=false`、`searchResultVerified=false`；`EXECUTED` ≠ 业务成功 |
| D18 | 正常 Dispatcher 任务串行 ≠ 全局设备互斥；key-test 旁路为第一版接受的开发工具限制 |
| D19 | `SEARCH_CONFIG_MISSING` 不再作为终止码；配置缺失由 `configState` 表达 |
| D20 | 全部长度/数量/超时为第一版暂定安全值，先记录实测再评审调整，不截断 |
| D21 | 调用顺序固定：观察 1 次 → 解析目标包 → 前台包一致性检查 → 加载配置 1 次 → **按加载状态分支**；`HelperResolver` 与 `PageMatcher` 只在 `CONFIG_LOADED` 之后各执行一次，`CONFIG_MISSING` 直接进入 `GENERIC`、`CONFIG_INVALID` 直接失败，两者**都不调用 `HelperResolver`、都不做页面匹配** |

### 16.2 尚未解决的设计问题

| 编号 | 问题 | 影响 | 处置 |
|---|---|---|---|
| E1-Q1 | 银河奇异果真实搜索能力（Activity/Extra/DeepLink/键盘/提交）无任何实测 | 无法写正式资产 | E6 前补 T1 调查；占位包名由项目负责人替换 |
| E1-Q2 | 生产 `su -c` 路径从未执行 `am start`；与 `su 0 runcon` 等价性未验证 | Root Intent 通道能否工作 | E2 经生产 App 内链路实测；差异先报告，不改现有 Root |
| E1-Q3 | 普通 APP `Context.startActivity()` 能否启动央视频 `SearchActivity`（导出状态未知） | APP 通道可行性 | E2 实测；失败则明确记录，不改组件导出 |
| E1-Q4 | `DPAD_CENTER` 在真实搜索框的提交效果、GENERAL 入口点击后焦点是否就绪 | GENERAL 可用性 | T1 采集；E1 不新增等待字段 |
| E1-Q5 | Root 检查链最坏 ≈14s 接近 15s 上限 | 首次搜索可能整体超时 | E2 实测各步耗时；必要时在任务书内调单项超时，不延长整体超时 |
| E1-Q6 | 通用搜索在两目标应用上很可能因搜索框不可编辑在 `SetText` 失败 | 通用分支适用面窄 | 如实登记；两应用改用专用配置；不因此放宽 `SetText` 安全检查 |
| E1-Q7 | `PageSnapshot.activity` 恒 null，搜索页识别只能靠文字/节点 | 识别稳定性未知 | 配置不强制 Activity；T1 采集文字特征；不伪造 Activity |
| E1-Q8 | 是否允许对 `MacroBuilder` 做"仅公开入口"的最小改动（§14.2） | 决定通用分支能否零复制复用 | E2 任务书确认；若拒绝，按 §14.2 退路执行并登记漂移风险 |
| E1-Q9 | 键盘档案根目录 `键盘/` 与独立 Store 未进入现有目录规范 | E4 实施路径 | E2/E4 评审确认；确认前不建正式目录 |
| E1-Q10 | 失败日志可能含搜索词，隐私保留策略未定 | 用户内容进入 Logcat | 仅本地诊断、限长、不长期保存；发布前按隐私要求审查 |
| E1-Q11 | 搜索词转换与「通用分支不转换」并存时，用户可能困惑为何拼音没生效 | 使用体验 | 由 `route=GENERIC` 与日志显式标注；不静默假装已转换 |
| E1-Q12 | 银河奇异果占位包名 `com.qiyi.video` 与 T1 快照记录 `com.gitvdemo.video` 冲突（§2.9） | 用错包名会导致配置挂到不存在的应用，E6 全流程失败 | 进入 E6 前由项目负责人确认最终值；确认后同步目录名、档案 `packageName`、`intent.component`、`deepLink.packageName` |
| E1-Q13 | 外部表述可能出现"PageMatcher NotFound"，但 `PageMatcher` 只有 `Unmatched`/`Matched`/`Conflict`；`NotFound` 是 `HelperResolver` 对 `CONFIG_MISSING` 的既有表达（§2.2、§2.3、§5.5 术语澄清） | 若把"页面未匹配"写成 `NotFound` 并当作通用搜索入口，会破坏"未匹配必须失败"的规则 | 本轮统一为：页面未匹配 = `Unmatched` → `FAIL`；`NotFound` = 整包无配置的既有语义，但本版路由**不调用 `HelperResolver` 去取该值**（场景 A 由配置加载状态直接判定）；措辞差异请项目负责人在评审时确认 |

### 16.3 交叉一致性自检

| 检查项 | 结论 |
|---|---|
| 同一应用不同页面可否声明不同 Search Helper / 不同 method | 可以（§4.1、§7.1） |
| 是否禁止跨页借用配置 | 是（§4.1、§4.3、§5.6） |
| Targets 集合与单个 target 是否区分 | 是（§4.2） |
| 通用搜索是否为独立内置能力、非第五种 method | 是（§5.1、§5.2） |
| 是否明确通用搜索的两个触发入口（`CONFIG_MISSING` / `Matched(def=null)`） | 是（§5.3 第 5/11 行、§5.5 场景 A/B） |
| `CONFIG_MISSING` 是否**不调用** `HelperResolver` | 是（§0.4 第 3 条、§3.2 `③`、§5.2 表格第 ③ 项、§5.3 第 5 行、§5.5 场景 A、§14.2 调用顺序段、§15 第 4 步） |
| `CONFIG_MISSING` 是否**不执行** `PageMatcher` | 是（同上；并与 §5.4 `③` 图、§16.1 D21 一致） |
| `CONFIG_INVALID` 是否**不调用** `HelperResolver` | 是（§0.4 第 3 条、§3.2 `③`、§5.2 表格第 ③ 项、§5.3 第 6/7 行、§14.2 调用顺序段、§15 第 4 步） |
| `CONFIG_INVALID` 是否**不执行** `PageMatcher` | 是（同上；§12.2 亦声明"页面错误只在 `CONFIG_LOADED` 路径产生"） |
| `CONFIG_LOADED` 是否**才**调用 `HelperResolver`（且只 1 次） | 是（§3.2 `④`、§5.2 表格第 ④ 项、§5.3 第 8～12 行、§5.4 `④`、§14.2、§15 第 4 步） |
| `CONFIG_LOADED` 时 `PageMatcher` 是否只执行 1 次 | 是（由 `HelperResolver` 内部执行，§5.4 `④`、§5.5 场景 B "不执行第二次"、§15 第 4 步） |
| `CONFIG_LOADED` 是否必须先过 `HelperResolver` + `PageMatcher` 才可路由 | 是（§5.2 表格第 ④ 项、§5.3 第 8～12 行、§5.4 `④`） |
| `Matched(definition = null)` 是否进入 `GENERIC` | 是（§5.3 第 11 行、§5.5 场景 B） |
| 两条 `GENERIC` 路径是否明确区分、未混写为同一状态 | 是：`CONFIG_MISSING`（未调用 `HelperResolver`，`PACKAGE_CONFIG_MISSING`）与 `Matched(def=null)`（已调用 `HelperResolver`、已完成一次唯一匹配，`PAGE_HELPER_ABSENT`）（§5.3 第 5/11 行、§5.5 三态表、§5.10、§15 第 4 步末条） |
| 页面未匹配（`Unmatched`）/ 页面冲突 / `CONFIG_INVALID` 是否明确失败 | 是（§5.3 第 6～10 行、§5.5 反面清单） |
| `NotFound` 是否被当作"当前页缺 Helper"或"页面未匹配" | 否：`NotFound` = 整包无配置，且本版路由**不通过调用 `HelperResolver` 取得该值**；页面未匹配由 `Unmatched` 表达并失败（§2.3、§5.5 术语澄清、E1-Q13） |
| 是否明确配置无效/专用失败不触发通用 | 是（§5.3 第 6/7/13 行、§5.9、§12.2） |
| 是否存在"每次搜索都必须执行一次 `PageMatcher`"的残留表述 | 否：全文已删除"最多一次页面匹配"这类笼统表述，改为"仅 `CONFIG_LOADED` 时一次"（§0.4 第 3 条、§3.2 尾部、§5.2、§5.3 判定阶段列、§5.4 尾部、§5.9 调用次数行、§14.2、§15） |
| 流程图、决策矩阵、伪代码、E2 接入步骤是否一致 | 是：四处的分支集合与顺序相同（观察 1 → 目标包 + 前台一致性 → 加载 1 → 状态分支 → [仅 LOADED] `HelperResolver` 1 / `PageMatcher` 1 → 路由），见 §3.2、§5.3、§5.4、§14.2、§15 |
| 是否明确通用搜索不跨页读 Helper | 是（§5.6 第 6 条） |
| 是否明确目标包安全限制 | 是（§5.7） |
| 四种 method 是否都依赖当前页配置选择 | 是（§6.1～§6.4、§7.1） |
| 是否存在自动尝试其他 method / 通道自动降级 | 否（§6 全章、§10.1） |
| 是否把计划新增类写成现有类 | 否（§14.1 明示"尚未存在"；§2 只写既有源码事实） |
| 是否要求修改 M4～M5-D 冻结语义 | 否（§14.2 两处集成 + 一个仅公开可见性的入口；M5-A～D 行为语义不变，该入口列为 E1-Q8 待确认） |
| 是否把独立命令验证写成生产链路验证 | 否（§2.9、§10.6 分级标注） |
| 是否重复源码调查内容 | 否（只保留影响设计的结论，其余引用 Source_Investigation） |
| 是否放入详细测试矩阵/修订史 | 否（归 `M5_E_Test_Plan.md`、`M5_E1_Change_History.md`） |
| 是否存在章节互相矛盾的规则 | 否（§0.3 已消除旧版"无 Helper 一律失败"与新版并存的可能；全文只有一个决策矩阵 §5.3） |

---

> **本次任务边界**：本轮只对本文件做定点修订（三种配置加载状态下的调用顺序统一 + 全文一致性）。
> 未修改生产代码、测试代码、`AGENTS.md`、开发大纲、`PROJECT_STATUS.md`、`AppRegistry`；
> 未修改 `M5_E1_Source_Investigation.md` 与旧版 `M5_E1_Enhanced_Search_Design.md`；
> 未创建 `M5_E_Test_Plan.md` 或 `M5_E1_Change_History.md`；未改变四种专用搜索方式、通用搜索定义与边界、
> E1-Q8 待定事项；未删除、移动或重命名任何文件；
> 未运行 Gradle 构建、单元测试或 lint；未连接 T1。**E2 未开始。**
