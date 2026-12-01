# M5-E1：Enhanced Search 架构与配置设计

> 阶段：M5-E1（Enhanced Search 设计）
> 日期：2026-11-30 初稿；2026-12-01 第一轮、第二轮修订；2026-12-01 第三轮修订（页面级辅助器统一原则与现有架构一致性复核）；**2026-12-01 第四轮修订（五项针对性修订：取消未配置 Search 的通用回退、Targets 集合结构、配置选源澄清、校验职责边界、按键测试旁路定性）**
> 状态：第四轮设计修订完成，待项目负责人冻结评审；**未实现代码**
> 文档性质：架构、配置契约与验证计划设计；**本阶段不实施代码，不提前开展 E2**
> 目标设备：斐讯 T1，Android 7.1.2 / API 25
> 最低兼容：Android 7.0 / API 24（`:tv` 与 `:mobile` 均为 `minSdk = 24`）
> 依据：`AGENTS.md`、[M5_Architecture.md](M5_Architecture.md)、[M5_Development_Plan.md](M5_Development_Plan.md)、
> [M5-E_Plan.md](M5-E_Plan.md)、[M5_Schema_v1.md](M5_Schema_v1.md)、M5-A～M5-D 现有设计/实施/验收资料、当前真实源码
> 状态口径：本文的“已确定设计”不等于“已实现”；“源码事实”只描述本次实际核对到的代码；
> “待真机确认”不得在后续报告中写成已验证。仓库没有独立的 M5-A 设计文档、M5-B 总体设计/最终验收报告或
> M5-C 总验收报告；本次只使用实际存在的对应资料，不虚构缺失文档内容。
>
> **第四轮修订范围（当前有效口径，2026-12-01）**：
> ① **彻底取消“当前页面未配置 Search 时回退通用搜索”的旧行为**：四种 method 一律先观察当前页面、唯一匹配页面并读取本页
> `helpers.search`；应用无可用页面配置、当前页无 `helpers.search`、页面零命中/冲突/快照错误、配置无效或专用搜索执行失败
> 均明确失败。`GENERAL` 是必须显式声明的 Search method，不是没有 Search 配置时的默认行为；`targetPackage == null` 也不得
> 启用旧通用搜索回退（§3.2/§4.6/§5.1/§11.4/§13.2/§14）。`MacroBuilder.genericSearch()` 作为 M5-C 已冻结实现可以保留、
> 不删除不重构，但 E2 的 SearchMedia 路由不得再把它作为缺少 Search Helper 时的替代路径。
> ② **澄清 Targets 的页面级结构**：每个页面只允许一个 `helpers.targets` 集合对象；该集合内部可按原始目标名包含多个目标定义，
> 集合内目标名必须唯一；不同页面各自声明自己的 Targets 集合，当前页只读当前页集合。不得把“每页每种辅助对象最多一个”
> 误读为“每页只能有一个 target”（§4.1/§13.2）。
> ③ **区分“禁止辅助器继承”与“M5-B 既有配置选源”**：同一页面的用户配置替换默认配置时仍按 `(packageName, page.id)`
> 整文件选源/替换，不做字段级合并；不同 page.id 之间不存在继承、覆盖或合并；不因某页没有 Search 就从同包其他页面或默认配置补入；
> 不修改 Loader 既有选源与原子发布语义（§4.1.1/§11.3）。
> ④ **明确校验职责边界**：`PageConfigValidator` 是 Search 配置结构校验的唯一权威入口；`SearchConfigParser` 只把
> `HelperResolver` 已从唯一命中页面提取的 Search JSON AST 转换为类型化 `SearchHelperConfig`，不重复实现完整 Schema Validator；
> 运行时执行阶段只校验替换、编码、类型转换后的动态结果（§3.3/§4.11/§11.3/§13.2）。
> ⑤ **按键测试旁路定性**：key-test 绕过正常 Dispatcher 串行域是已知的开发工具并发限制；第一版接受当前边界，
> 不作为 E2 开始的前置条件；不要求修改 M5-D，不新增第二套设备动作队列，不新增共享锁或其他复杂并发架构。
> 仍保留准确边界：**正常 Dispatcher 任务之间串行，不等于所有设备动作全局互斥**（§11.5/§14/§15/E1-Q19）。
>
> **第三轮修订范围（历史有效；其页面级原则继续有效，通用搜索回退已由第四轮取消）**：
> ① 取消旧的“每个应用唯一 Search Helper”与 `enhanced_search` 特殊配置载体，统一为“一个应用可有多份真实页面配置、
> 每页独立声明自己的 helpers、每页每种辅助对象暂时最多一个（第四轮补充：`targets` 是每页一个集合对象，集合内可含多个目标定义）”；该原则同时适用于 `search/targets/player/numbering`
> 及未来辅助对象（§4.1）；② 四种 method 都由一次 `PageMatcher` 命中的当前页面选择配置，`HelperResolver`
> 只读取该页 helpers；取消包级 Search 扫描、跨页回退和 `SearchConfigResolver`（§3/§5.1/§11.3/§11.4）；
> ③ `EXPLICIT_INTENT` / `DEEP_LINK` 只是不依赖页面 UI 执行，并非不依赖页面配置选择（§4.2/§5.3/§5.4）；
> ④ 保持 method 不适用字段严格拒绝，补充 Deep Link 目标包必须等于 `targetPackage`，统一 Validator 与运行时的
> 长度/Root 单参数/命令总长口径（§4.2/§4.5/§5.1/§7/§8.4）；⑤ Root 复用真实 `RootShellGateway` 三方法，
> 央视频实测与未验证项分开登记（§2.6/§2.8/§8）；⑥ 将串行保证准确限定为正常 `CommandDispatcher`
> 任务串行域，记录开发按键测试入口可绕过该域并交叉执行的真实风险（§11.5）；⑦ 坐标继续复用 Tap 的
> `service.resources.displayMetrics`；⑧ 测试计划新增多页面同类型 Helper、当前页隔离、禁止跨页回退、同页重复
> 以及其他 Helper 的结构测试（§13.2）。
>
> **被第三轮取代的旧决策**：第一轮曾引入 `enhanced_search` 特殊页、包级 Search 唯一性和非页面方法免匹配；
> 这些决策现已全部取消，不得再作为 E2 实施依据。第一轮仍有效的内容包括：不适用字段严格拒绝、Extra/URI/Root
> 长度统一、Root 既有接口复用、央视频实测记录和 `DPAD_CENTER` 提交键。第二轮仍有效的内容包括：暂定安全值
> 性质标注、直接字符键盘而非 T9、银河奇异果临时占位包名、坐标尺寸来源、日志隐私边界与 T1 六级验收口径。
> 第二轮曾把按键测试入口排除在检查范围外；第三轮已按最新评审要求完成实际源码核查并修正该表述。
> **第四轮进一步取消“当前页无 Search Helper 时调用 `MacroBuilder.genericSearch()`”的回退设计**，并澄清 Targets 集合结构、
> 同页默认/用户整文件选源、Validator 与 Parser 职责边界，以及把 key-test 旁路定性为第一版已知开发工具限制。
> 第四轮未改变四种 method、GENERAL/EXPLICIT_INTENT/DEEP_LINK/VIRTUAL_KEYBOARD 的执行方式、长度口径、Root 复用、
> `DPAD_CENTER`、非 T9 虚拟键盘、坐标来源、央视频实测事实与银河奇异果占位包名约定。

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
| **【第一版暂定安全值，待真机验证】** | 第一版给出的初始长度/数量/超时边界；**不是永久架构契约**，E2～E7 用真机测试校准，调整前先记录实测数据（§5.1） |

### 0.2 结论摘要

1. **【已确定设计】** Enhanced Search 是 M5-E 新增的**独立搜索业务模块**，只负责把搜索词按应用专用配置送入目标应用，不判断搜索结果是否出现、是否找到影片、是否进入播放页。
2. **【已确定设计】** 第一版只支持四种确定搜索方式：`GENERAL`、`EXPLICIT_INTENT`、`DEEP_LINK`、`VIRTUAL_KEYBOARD`。当前页面只选择本页声明的一种方式；不同页面可声明不同方式。每页每种辅助对象暂时最多一个（`targets` 是每页一个集合对象，集合内部可含多个目标定义），不设候选策略列表，不自动尝试其他方式，不盲目失败重试。
3. **【已确定设计】** Root 不是搜索方式，而是 `EXPLICIT_INTENT` / `DEEP_LINK` 的一种执行通道；搜索方式与执行通道分离。
4. **【源码事实】** 当前 `:tv` 已依赖 `com.belerweb:pinyin4j:2.5.1`，封装类为 `parser/pinyin/PinyinMatcher.kt`；可获取无声调全拼，但没有公开的“拼音首字母”方法，且对非汉字字符会统一小写。
5. **【源码事实】** 当前 Schema v1 的 `helpers.search` 尚未注册子 Schema；真实 Loader 对非空 `helpers.search` 返回 `HELPER_SCHEMA_UNAVAILABLE`，`MacroBuilder` 对专用 Search 辅助器明确失败，不回退通用入口。
6. **【源码事实（E2 前现状，不是 E2 目标行为）】** 当前 SearchMedia 通用路径为：一次页面观察 → `PageMatcher` 唯一命中 → 页面无 Search Helper 时按可见“搜索”控件构建 `Tap + SetText`。它默认不追加提交键，不消费 `queryFormat/submitKey`，且 `SearchMedia.targetPackage != null` 时明确失败。**第四轮已确定：E2 的 SearchMedia 路由不得再把这条 `genericSearch()` 路径作为“当前页缺少 Search Helper”时的替代路径**（§5.1/§11.4）。
7. **【已确定设计】** Enhanced Search 复用现有 `Tap`、`SetText`、`PressKey` 单动作执行能力，不重构 `MacroExecutor` / `MacroActionExecutor`，不把拼音、Intent、键盘坐标映射塞入 `AndroidMacroActionExecutor`。搜索序列必须位于正常 `CommandDispatcher` 任务串行域内；该域不覆盖开发按键测试旁路，不能宣称所有入口的全设备互斥（§11.5）。
8. **【已确定设计（第三轮修订）】** 四种 method 的 Search Helper 都放在真实页面 JSON 的 `helpers.search` 中。每次任务先由 `PageMatcher` 唯一识别当前页面，再由 `HelperResolver` 只读取该页配置；同应用不同页面可分别声明 Search，互不冲突。旧的 `enhanced_search` 特殊页、包级 Search 唯一性、包内扫描与跨页回退全部取消（§4.1/§11.3/§11.4）。
9. **【已确定设计（第一轮修订）】** Validator 对不适用字段**严格拒绝**：每个 method 的不适用字段出现即校验失败，不静默忽略；未知字段一律拒绝；method 专属字段必须完整、合法；配置错误不自动回退其他搜索方式、不静默使用通用搜索（§4.2）。
10. **【源码事实（第一轮修订核对）】** `RootShellGateway` 接口已提供三项能力：`checkAvailability()`（授权检查）、`hasCommand(name)`（命令存在检查）、`execute(argv, timeoutMs)`（固定 argv 执行）。搜索 Root 通道的必要检查**全部可通过既有接口完成，不需要新增接口**；UID/SELinux 域探测用与按键注入器相同的固定探测 argv 经 `execute()` 完成（§2.6/§8.1/§8.5）。
11. **【已确定设计（第二轮修订：明确不是 T9）】** 虚拟键盘第一版使用归一化坐标（0～1）、独立键盘档案 JSON、逐字符点击；**只支持“一个字符对应一个明确可点击坐标”的直接字符键盘（26 键或其他直接字符布局），不是 T9 九宫格方案**。输入前一次性检查全部字符都有对应按键，缺任一键立即失败且零点击；执行中点击失败立即停止，不重试、不跳过、不换布局。T9 多击、候选词选择、预测输入、中文 IME 候选栏、自动推断/切换布局、OCR 识别键位均不属于第一版（§5.5.1/§9.7）。
12. **【已有真机实测，非本轮复现】** 央视频（`com.newtv.cboxtv`）搜索 Activity 已经项目负责人 T1 实测：`com.newtv.cboxtv.plugin.search.SearchActivity` 可由 Root `am start --es search_key` 启动；`XYJ` 与 `xiyouji` 均能搜索到《西游记》（人工观察），中文原文《西游记》没有得到搜索结果。普通 APP `startActivity()`、生产 `su -c` 完整调用链、以及配置驱动的 Intent 执行是否成功均**尚未验证**（§2.8/§8.1）。
13. **【已确定设计（第一轮修订；第二轮补充性质标注）】** 统一长度口径：Extra 模板值 1～256 字符、`{keyword}` 替换后最终值 1～512 字符；URI 模板 ≤2048、替换并编码后最终 URI ≤4096（Root argv 的 URI 参数同一上限）；Root 命令总长（引用拼接后含退出码标记）≤16384（旧 8192 不足，已废弃）；提交键为 `DPAD_CENTER`（电视遥控器“确定”键），不是 `ENTER`（§4.4/§4.5/§5.2/§7.2/§7.4/§8.4）。**以上数值与原始 query 64、VK 转换后 32、搜索动作 40、Extras 16、Root 超时 5000ms、整体超时 15000ms 同属【第一版暂定安全值，待真机验证】：第一版初始安全边界，不是永久不可修改的架构契约，E2～E7 用真机测试验证合理性（§5.1）。**
14. **【源码事实】** 当前仓库不存在 `tv/src/main/assets/辅助器/` 或 `tv/src/main/assets/键盘/`；没有任何正式应用搜索配置或键盘坐标资产。除央视频外，银河奇异果等其余应用的真实搜索能力仍属**待真机调查**。
15. **【源码事实 + 已确定设计（第二轮修订）】** 坐标尺寸来源只有一处：`AccessibilityServiceActionPerformer.tap()` 使用 `service.resources.displayMetrics` 校验坐标；Enhanced Search 的归一化坐标换算**复用同一来源、同一服务实例**，经极薄的 `SearchDisplayMetricsProvider` 端口读取（生产实现只读该字段，接口存在的目的是可测试性）；**不使用 `Display.getRealMetrics` 等第二套尺寸体系，不做 Insets/状态栏/导航栏补偿**（§2.4/§3.3/§9.3）。
16. **【已确定设计（第二轮修订）】** 银河奇异果的开发占位包名临时统一为 `com.qiyi.video`；**该值是当前临时占位，不代表已确认银河奇异果实际安装包名**，后续由项目负责人手动替换为最终确认值。央视频真实包名 `com.newtv.cboxtv`、Activity `com.newtv.cboxtv.plugin.search.SearchActivity`、Extra `search_key` 及 M4 `AppRegistry` 源码事实均保持不变（§4.10/§15/附录 B）。
17. **【已确定设计（第四轮修订）】** SearchMedia 不再保留“当前页无 Search Helper 时使用 `MacroBuilder.genericSearch()`”的回退：无论 `targetPackage` 是否为空，当前页未声明 `helpers.search` 即 `SEARCH_CONFIG_MISSING`；`GENERAL` 是显式 method，不是缺省行为（§5.1/§11.4）。
18. **【源码事实 + 已确定设计（第四轮修订）】** `helpers.targets` 是每页一个集合对象，内部可含多个目标定义；现有 Schema 上限为每集合 100 项、键 1～64 字符，本轮不改结构。默认/用户配置只按 `(packageName, page.id)` 整文件选源，不构成跨页继承或字段合并（§4.1/§4.1.1）。
19. **【已知限制（第四轮修订）】** key-test 可绕过正常 Dispatcher 串行域；第一版接受该开发工具并发限制，不作为 E2 阻塞条件，不修改 M5-D，不新增共享 gate；但不得宣称“所有设备动作全局互斥”（§11.5/E1-Q19）。

---

## 1. 目标、范围与非目标

### 1.1 目标

在现有 M5-A～M5-D 架构之上增加应用专用搜索能力：

1. 统一入口读取**当前唯一命中页面**的 Search 辅助配置。
2. 支持四种确定搜索方式：`GENERAL`（通用搜索方式，必须由当前页显式声明）、显式 Intent、深链接、虚拟键盘。
3. 支持搜索关键词的三种转换：原文、拼音首字母、拼音全拼。
4. 支持普通应用权限（APP）与 Root 权限（ROOT）两种 Intent 执行通道。
5. 配置驱动，不在 Kotlin 中为单个应用硬编码搜索 Activity、Extra、键盘坐标。
6. 失败原因明确；不自动回退其他搜索方式、不自动重试、不判断搜索成功。
7. 为 E2～E7 定义可执行的阶段边界、测试计划和 T1 真机验证口径。

### 1.2 非目标与明确排除事项

以下内容**不属于 M5-E1**，也不得借 E1 文档提前实现：

- 修改 M4 `IntentParser`、`VoiceIntent`、`SearchMedia` 意图结构或解析行为。
- 修改 M5-A 页面观察模型、`AccessibilityPageObserver`、`PageSnapshot`/`PageNode`。
- 修改 M5-B 已冻结的 Schema v1 核心字段、Loader 选源/原子发布语义或 PageMatcher 匹配语义；E2 对 M5-B 的改动仅限于 §11.3 的 `search` 子 Schema 注册与单页严格校验。**不增加特殊页面、包级 Helper 唯一性检查或跨页查找。**
- 重构 M5-C `HelperResolver`、`MacroBuilder` 或现有 `Macro` 机制。
- 重构 M5-D `DefaultMacroExecutor`、`MacroActionExecutor`、`AndroidMacroActionExecutor`。
- 修改已验收的 Root 按键、音量、返回、主页路径。
- 修改 SELinux 模式、加宽 SELinux 策略、使用 `setenforce`、引入 `sendevent`/`uinput`。
- JSON 配置任意 Shell、任意类名、反射、插件、脚本或动态代码。
- 搜索结果识别、结果页判定、选片、选集、播放、播放状态验证。
- OCR、截图识别、视觉识别、uiautomator dump 作为运行时页面观察。
- **T9 九宫格多击输入、T9 候选词选择、预测输入、中文输入法候选栏选择**（`VIRTUAL_KEYBOARD` 第一版不是 T9 方案，只在“一字符一按键”的直接字符键盘上逐字符点击，§5.5.1）。
- **自动推断按键布局、自动切换多种键盘布局、通过 OCR 或截图识别键位**（键位只来自 T1 实测采集的键盘档案）。
- 自动多策略回退、候选策略列表、失败后自动尝试另一方式。
- 手机伴侣键盘坐标采集工具、专用采集 Skill、坐标拾取器。
- 为某一真实应用写死 Kotlin 搜索执行器。
- 在 E1 阶段新增正式 `辅助器/` 或键盘资产（E1 只给格式与占位示例）。

### 1.3 术语

| 术语 | 含义 |
|---|---|
| Search 辅助对象 | 某真实页面配置 JSON 中 `helpers.search` 对象，只描述该页面的搜索方式及参数 |
| 搜索方式（method） | `GENERAL` / `EXPLICIT_INTENT` / `DEEP_LINK` / `VIRTUAL_KEYBOARD` 四选一；不同页面可各选一种 |
| 执行通道（execution） | `APP` / `ROOT`；仅对 Intent / Deep Link 有效，不是搜索方式 |
| 关键词转换（queryFormat） | `ORIGINAL` / `PINYIN_INITIALS` / `PINYIN_FULL` |
| 键盘档案 | 独立 JSON，描述某应用虚拟键盘的归一化按键坐标与特殊按钮（第一版只描述“一字符一按键”的直接字符键） |
| 搜索执行完成 | 已按固定顺序发出输入/提交动作，底层无明确错误；**不等于搜到结果** |
| 第一版暂定安全值 | 第一版设计给出的初始长度/数量/超时边界；**不是永久架构契约**，E2～E7 用真机测试验证，调整前先记录测试数据（§5.1） |
| 配置选择阶段 | 一次页面快照 → 一次 `PageMatcher` → 取得唯一命中页 → `HelperResolver` 只读取该页对应 Helper；页面未命中、冲突、快照错误或本页未声明请求的 Helper 均明确失败 |
| Search 缺失 | 当前唯一命中页没有 `helpers.search`；SearchMedia 返回 `SEARCH_CONFIG_MISSING`，不得改用旧通用搜索或其他页面配置 |
| 旧通用搜索路径 | M5-C 的 `MacroBuilder.genericSearch()`（可保留、不删除不重构）；E2 的 SearchMedia 不再以它作为缺少本页 Search Helper 时的回退 |
| Targets 集合 | `helpers.targets` 是每页一个对象；集合内部按原始目标名可含多个目标定义，集合内名称唯一；不同页面集合互不影响 |
| 搜索执行阶段 | 使用配置选择阶段取得的本页 Search 配置，执行 GENERAL/VK 的 Tap/SetText/按键，或 EXPLICIT_INTENT/DEEP_LINK 的 APP/ROOT 启动请求；两种 Intent/Deep Link 方式也不要求本页存在搜索入口或本身是搜索页 |
| 页面级辅助对象原则 | 同应用多页面各自独立声明 helpers；禁止跨页借用、扫描、继承、覆盖、合并、默认配置和回退 |

---

## 2. 当前源码事实（本次调查基线）

本节只记录**已核对事实**。后续代码变动不自动改变本文结论。

### 2.1 输入 → 解析 → 调度 → 宏执行链路

| 事实 | 源码位置 |
|---|---|
| `TvAction.SearchMedia` 已携带 `query` 与可选 `targetPackage` | `automation/model/TvAction.kt` |
| 调度层已校验 `query` 非空白、长度 ≤ `CommandPolicy.maxQueryLength`（默认 64）、无 ISO 控制字符；`targetPackage` 非空时校验格式、长度与允许列表 | `dispatcher/CommandDecisionEngine.kt` |
| 默认执行超时为 15 秒 | `dispatcher/model/DispatcherConfig.kt` |
| `MacroTvCommandExecutor` 对非 SearchMedia 直接构建；对 `SearchMedia.targetPackage == null` 观察一次页面、加载一次包级配置、解析 Search 辅助器并构建宏；`targetPackage != null` 时直接交给 MacroBuilder 失败，不观察页面 | `automation/executor/MacroTvCommandExecutor.kt` |
| `SearchMedia.targetPackage != null` 时，当前 C3 明确失败 `UNSUPPORTED_TARGET_PACKAGE`，不观察页面、不启动应用 | `automation/macro/MacroBuilder.kt` |
| 当前生产装配使用真实 `AndroidMacroActionExecutor`；Mock 仅位于 `src/test` | `app/AppContainer.kt` |

### 2.2 当前 SearchMedia 通用路径（E2 前现状，不是 E2 目标行为）

**【源码事实（M5-C/M5-D 已冻结代码现状）】** `MacroBuilder.buildSearchMedia()` 当前行为：

1. 拒绝空白搜索文本、ISO 控制字符。
2. 拒绝非空 `targetPackage`（`UNSUPPORTED_TARGET_PACKAGE`）。
3. 依赖调用方传入 `MacroBuildContext.searchHelper`，缺失即失败 `SEARCH_CONTEXT_MISSING`。
4. `HelperResolveResult.NotFound` → 通用搜索入口；`Matched(definition == null)` → 通用搜索入口。
5. `Matched(definition != null)` → 始终失败 `SEARCH_HELPER_UNSUPPORTED`，因为 Schema v1 尚未注册 Search 子 Schema；**不回退通用入口**。
6. 配置无效 / 未注册 Helper 结构 → 失败，**不回退通用入口**。
7. 通用搜索入口从当前快照可见、启用、自身或祖先可点击、bounds 可计算中心的节点中，查找 `text`/`contentDescription` trim 后包含字面量“搜索”的控件；必须恰好 1 个，否则 `SEARCH_ENTRY_NOT_FOUND` / `SEARCH_ENTRY_AMBIGUOUS`。
8. 成功后固定生成 `Tap(入口中心) → SetText(完整 query)` 两步；**不追加任何提交键**（无 ENTER、无 DPAD_CENTER），不消费 `queryFormat`/`submitKey`，不 trim/改写 query。

> **第四轮修订说明**：以上第 4、5、6 条描述的是 M5-C/M5-D 现状，不是 E2 目标行为。E2 在 `MacroTvCommandExecutor` 的 SearchMedia 路由层先观察、匹配并读取当前页 Search；`NotFound` 与 `Matched(definition=null)` 一律返回 `SEARCH_CONFIG_MISSING`，**不得再调用 `genericSearch()`**。`genericSearch()` 本身可继续保留在 M5-C 代码中，不要求删除或重构（§11.4）。

### 2.3 Schema / Validator / Loader / PageMatcher

| 事实 | 源码位置 |
|---|---|
| 根字段只允许 `schemaVersion/page/helpers/macros` | `automation/helper/PageConfigValidator.kt` |
| `helpers` 只允许 `targets/search/player/numbering` | 同上 |
| **每个页面必须有正向匹配条件**：`activity` 非空或 `containsAny/containsAll/nodeConditions` 至少一个非空数组，否则报 `NO_POSITIVE_MATCHER`；空 `recognition` 只在配置了 `activity` 时合法 | 同上（`hasPositiveMatcher`）、`M5_Schema_v1.md` §5.1 |
| `page.id` 匹配 `^[a-z][a-z0-9_]{0,63}$`，且必须与文件名主干一致（`FILE_PAGE_ID_MISMATCH`）；包名只取自目录 | 同上、`M5_Schema_v1.md` §3 |
| **`PageConditionEvaluator` 对「无 activity 且无条件」的页面恒返回 true**（全部条件为空时逐项通过）——即空 `recognition` 若绕过 Validator 进入匹配，会被解释成匹配所有页面；当前由 Validator 的 `NO_POSITIVE_MATCHER` 在加载期拦截 | `automation/helper/PageConditionEvaluator.kt` |
| `PageMatcher` 对包内全部页面一次性求值：0 命中 `Unmatched`、1 命中 `Matched`、多命中 `Conflict`（ID 升序仅稳定输出）；无优先级消解 | `automation/helper/PageMatcher.kt` |
| `REGISTERED_HELPER_SCHEMAS` 当前为空；任何非空 `helpers.search` 都报 `HELPER_SCHEMA_UNAVAILABLE` | `automation/helper/PageConfigWhitelists.kt` |
| `PageConfigDocument.helpers` 仍是不可变 JSON AST，尚未建 Search 业务模型 | `automation/helper/PageConfigModel.kt` |
| 用户与默认配置按 `(packageName,page.id)` 整文件覆盖；每包原子发布；旧副本保留 | `automation/helper/PageConfigLoader.kt` |
| 每包 50 页上限、单文件 256 KiB 上限（页面配置与 Search Helper 共用该结构上限） | `automation/helper/PageConfigLimits.kt` |
| 当前 `tv/src/main/assets/辅助器/` 不存在，无正式页面配置资产 | 本次目录核对 |
| 既有测试确认 `helpers.search={}` 会被拒绝 | `PageConfigValidatorTest.kt`、`PageConfigLoaderTest.kt` |

#### 2.3.1 页面级辅助器原则与现有架构核对（第三轮）

**【源码事实】** 当前配置链路已经具备“同应用多页面、每页独立 helpers”所需的容器和数据边界；但除空容器外，全部业务 Helper 子 Schema 尚未注册，合法业务配置还不能通过真实 Loader。不能把“结构支持”写成“业务可用”。

| 模块 | 实际文件与行为 | 与页面级原则的差距 |
|---|---|---|
| Schema / 模型 | `automation/helper/PageConfigModel.kt`：`PageConfigDocument.helpers`；`PackagePageConfig.pages`、`page(pageId)`；`PageConfigDocumentParser` 严格解析后校验单页 | 核心模型符合；`helpers.search/player/numbering` 与 `targets` 叶子仍未注册 |
| Validator | `automation/helper/PageConfigValidator.kt`：`validate()` 单页输入，`validateHelpers()` 只识别四个 Helper 键并要求子 Schema；`PageConfigWhitelists.kt` 的 `REGISTERED_HELPER_SCHEMAS` 为空 | **无应用级/跨页面 Helper 唯一性检查**；当前业务 Helper 一律 `HELPER_SCHEMA_UNAVAILABLE`，E2 注册 Search 时不得借机增加包级约束 |
| RuleConfigStore | 仓库没有 `RuleConfigStore` 类。实际由 `PageConfigLoader` + `PageConfigSnapshot`/`PackagePageConfig` + `PageConfigStorage` 承担 | 没有把同包多页 Helper 合并成一个对象的逻辑，也没有应用级 Search 缓存；Loader 以包为原子重载单位，一页变化会重读并整体发布该包完整页面集 |
| PageMatcher | `automation/helper/PageMatcher.kt` 对同包全部页面求值，0/1/多命中分别 `Unmatched`/`Matched`/`Conflict`；`PageConditionEvaluator` 不读取 helpers | 不合并页面、不读取 Helper；当前也没有 `enhanced_search` 排除逻辑。旧特殊页若只豁免 Validator 会因空条件恒匹配并造成冲突，故**不得引入**特殊页 |
| HelperResolver | `automation/helper/HelperResolver.kt` 先调用一次 `PageMatcher`，唯一命中后用 `config.page(match.pageId)`；`extractHelper()` 只访问该页 `helpers`，缺失返回 `Matched(definition=null)` | Search/Player/Target 已是当前页提取；**无跨页扫描、借用、默认 Search 或继承合并**。`HelperReference` 尚无 Numbering，`numbering` 提取分支留给 M5-F/M5-G |

**【源码事实】现有测试缺口**：Loader 测试只覆盖多页共存但 helpers 为空；HelperResolver 的 Search/Player/Target 成功提取用例使用单页手工 AST。没有合法 JSON 经 `StrictJsonParser + Validator + Loader + PageMatcher + HelperResolver` 验证“同包多页同名 Helper 独立”的测试。业务子 Schema 未注册前也不能伪造该成功路径。

**【最小修正建议】** E2 只注册 Search 子 Schema 并复用现有 `HelperResolver.matchedResult` 的页面边界；不新增包级 Search 定位器或特殊页面。Targets/Player 等子 Schema 注册时沿用同一矩阵。Numbering 在 M5-F 设计前不增加包级唯一约束，也不为测试提前实现提取分支。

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
| `Tap` 的范围判定是「`x >= widthPixels` 或 `y >= heightPixels` 即拒绝」（`widthPixels/heightPixels <= 0` 时跳过该检查）；**这是全项目唯一的屏幕尺寸口径，增强搜索的坐标换算必须与它一致** | 同上（第二轮修订核对） |
| `SetText` 只操作 `rootInActiveWindow.findFocus(FOCUS_INPUT)` 的当前焦点输入框，校验可编辑/启用/动作声明 | 同上 |
| `SetText` 使用 `ACTION_SET_TEXT`，成功只表示动作被接受，不验证文本生效 | 同上 |
| 无障碍服务声明 `canPerformGestures=true` | `res/xml/accessibility_service_config.xml` |

### 2.5 M5-C / M5-D 执行模型

| 事实 | 源码位置 |
|---|---|
| `HelperResolver` 接收 `HelperResolveRequest(HelperReference.Search, PageSnapshot, requiresPageSnapshot=true)`，调用一次 `PageMatcher`；唯一命中后用 `config.page(match.pageId)`，只从该页 `helpers.search` 取对象。命中页无 `search` 返回 `Matched(page, definition=null)`；页面未命中/冲突/快照错误返回 `PageMatchFailed`；不扫描其他页面 | `automation/helper/HelperResolver.kt` |
| `HelperResolveResult.UnsupportedConfig` 仅由 `HELPER_SCHEMA_UNAVAILABLE` 原因码触发 | 同上 |
| `MacroAction` 第一版只有 `Tap/SetText/PressKey/Back/Home/SetVolume/AdjustVolume/LaunchApp`，**没有 Delay** | `automation/macro/MacroAction.kt` |
| `Macro` 最多 20 步；构建后不可变；失败不返回部分宏 | `Macro.kt`、`MacroValidator.kt`、`MacroLimits.kt` |
| `DefaultMacroExecutor` 严格按顺序执行，动作间读取全局 `delayBetweenActionsMs` 快照，失败即停，取消透传，不重试/不重新观察/不重建宏 | `automation/executor/DefaultMacroExecutor.kt` |
| `MacroExecutor` 成功消息固定 `goal not verified`，details 含 `macroOutcome=actions_completed`、`goalVerified=false` | 同上 |
| 全局动作间隔默认 300ms，范围 0～2000ms，TV 端保存，每次执行开始读取一次 | `MacroExecutionConfig.kt`、`SharedPreferencesMacroExecutionConfigStore.kt` |

### 2.6 Root 执行现状（第一轮修订复核）

| 事实 | 源码位置 |
|---|---|
| 通用 Root 端口为 `RootShellGateway`，**已定义三项能力**：`checkAvailability(): RootShellAvailability`（枚举 `AVAILABLE/DENIED/SU_NOT_FOUND/UNKNOWN`；实现执行 `id` 并检查 `uid=0`，超时 3 秒）、`hasCommand(name): Boolean`（执行 `command -v <name>`，超时 3 秒）、`execute(argv: List<String>, timeoutMs): RootShellResult` | `automation/root/RootShellGateway.kt`、`automation/root/SuRootShellGateway.kt` |
| `SuRootShellGateway` 生产实现不是直接把 `argv` 交给 `ProcessBuilder`：它把 argv 逐项 `shellQuote` 拼成单条命令字符串，再执行 `ProcessBuilder("su", "-c", command)`；`SuRootShellGateway` 与 `RuntimeRootProcessRunner` 均无状态，多实例行为一致 | `automation/root/SuRootShellGateway.kt` |
| 追加 shell 内部退出码标记 `__MSD_ROOT_EXIT=$?`，避免 SuperSU 子命令失败仍返回 0；无标记时返回 `-1`，不当作成功 | 同上 |
| `shellQuote`：安全字符直接保留，其余用单引号包裹并转义内部单引号（`'` → `'\''`）；引用转义**最坏可把单参数长度放大约 4 倍**（全单引号值） | 同上 |
| 进程输出上限 4 KiB；超时后 `destroy()`；不使用 API 26+ `waitFor(timeout)` | 同上 |
| Root 按键注入固定 argv：`runcon u:r:shell:s0 input keyevent <数字键码>`；T1 已验证 DPAD_UP/DOWN/LEFT/RIGHT/CENTER | `SuMacroRootKeyInjector.kt`、`M5-D4_RootKey_Injection_Fix_Report.md` |
| **Root 按键注入器的可用性检查是私有逻辑（不在 gateway 接口上）**：`ensureReady` 三步——① `checkAvailability()` 授权检查；② `hasCommand("input")` 命令存在检查；③ 域探测 `execute(["runcon","u:r:shell:s0","id"])`，要求 stdout 含 `uid=0` 且 SELinux 域为 `u:r:shell:s0`；通过后缓存 `verified=true`，执行失败清除缓存重检 | `SuMacroRootKeyInjector.kt`（`ensureReady`/`environmentFailure`） |
| 当前生产装配中 gateway 实例在 `AndroidMacroActionExecutor` 便捷构造器内部创建（`SuMacroRootKeyInjector(SuRootShellGateway())`），`AppContainer` 不单独持有 gateway 实例；Root 通道只用于按键注入，搜索尚未使用 | `AndroidMacroActionExecutor.kt`、`app/AppContainer.kt` |

**【源码事实】结论：搜索 Root 通道的全部必要检查（授权、命令存在、uid/SELinux 域）均可通过既有 `RootShellGateway` 接口完成**——授权与命令检查直接调用 `checkAvailability()` / `hasCommand("am")`；uid/域探测用与按键注入器相同的固定探测 argv `["runcon","u:r:shell:s0","id"]` 经 `execute()` 完成并校验输出。`RootShellAvailability` / `hasCommand()` 是**已存在的接口方法**，不是本文新增；E2 不需要新增任何 gateway 接口。详见 §8.1/§8.5。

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

### 2.8 M5-A / 应用调查现状（第一轮修订：央视频已有实测记录）

- **【源码事实】** `PageSnapshot.activity` 恒为 null 的历史缺口仍在 `PROJECT_STATUS.md` 登记；任何依赖 Activity 的 Search 页面配置都不可假设可用。
- **【源码事实】** 仓库没有 E0 应用搜索能力调查报告，也没有正式 Search 配置或键盘档案；央视频已有下述 T1 实测记录（由项目负责人提供，开发助手未复现）。

**【已真机验证（央视频，项目负责人提供）】** 此前已在 T1 上完成以下测试：

```bash
adb shell su 0 runcon u:r:shell:s0 am start -n \
com.newtv.cboxtv/com.newtv.cboxtv.plugin.search.SearchActivity \
--es search_key xiyouji
```

| 测试内容 | 结果 |
|---|---|
| `com.newtv.cboxtv.plugin.search.SearchActivity` 启动 | **已通过 T1 测试** |
| Extra 名称 `search_key` | **已实测** |
| 拼音首字母 `XYJ` | **能搜索到《西游记》**（人工观察结果页） |
| 拼音全拼 `xiyouji` | **能搜索到《西游记》**（人工观察结果页） |
| 中文原文 `西游记` | **没有得到搜索结果** |

据此**已验证**的事实：

1. 搜索 Activity 的**完整组件名**：`com.newtv.cboxtv/com.newtv.cboxtv.plugin.search.SearchActivity`。
2. Extra 名称 `search_key`（string 类型，值为搜索关键词）。
3. Root `am start` 路径能够启动该搜索入口（经 `adb shell su 0 runcon u:r:shell:s0 am start` 实测）。
4. `XYJ`（拼音首字母）与 `xiyouji`（拼音全拼）两种关键词均能得到预期搜索结果（人工观察，**非执行器自动判定**）。

**尚未验证**的事项（不得写成已通过）：

- 普通 APP Context 的 `startActivity()` 能否启动该 Activity（组件导出状态未知）。
- 当前生产 `SuRootShellGateway` 的 `su -c "<quoted argv>"` 执行路径与上述 `adb shell su 0 runcon ...` 命令是否**等价**（生产路径未实测 `am start`）。
- 是否可以直接通过当前生产 Root Gateway（App 内 `su -c`）完成同样的搜索。
- 由 JSON 页面配置选择、由 Enhanced Search 组装并执行的完整配置驱动 Intent 链路是否成功；上述记录只是一次 ADB/Root 手工实验，不经过本项目的 Loader、PageMatcher、HelperResolver 或 Enhanced Search。

- **【待真机确认】** 银河奇异果（文档占位包名 `com.qiyi.video`，见 §4.10——**该值是临时占位，不代表已确认实际安装包名**）是否暴露可调用搜索 Activity、是否支持显式 Intent Extra、是否支持 Deep Link、搜索框是否可由坐标聚焦、键盘类型与键位坐标、是否支持拼音/首字母、提交按钮行为（仍无任何实测记录）。
- **【源码事实】** M4 `AppRegistry.DEFAULT_ENTRIES` 的 7 条内置条目中不含 `com.gitvdemo.video`（早前被当作银河奇异果包名的推测值），其中 `com.qiyi.video` 对应的显示名是**“爱奇艺”**（`parser/rules/AppRegistry.kt`，`packageVerified=false`）。因此：① 若把银河奇异果开发占位包名写作 `com.qiyi.video`，M4 解析该包名时得到的是“爱奇艺”这条注册项，**不能据此认为“银河奇异果”已被注册**；② “在银河奇异果搜索”这类显式 target `SearchMedia` 能否在 M4 阶段解析出正确包名，仍属待确认缺口（E1-Q12）。E1 不修改 M4，也不为占位包名改动注册表。

---

## 3. 总体架构

### 3.1 定位

Enhanced Search 位于**调度层与单动作执行能力之间**，是 `SearchMedia` 意图的搜索业务实现。它不解析自然语言、不管理队列/确认/取消、不实现底层 Tap/SetText/按键/启动应用，只负责：

1. 解析当前唯一命中页面的 Search 辅助配置（本页未声明则明确失败，不跨页借用、不回退通用搜索）；
2. 转换搜索关键词；
3. 按本页配置选择四种搜索执行器之一；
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
        ├─ PageObserver.observe()（一次；四种 method 共用）
        ├─ 目标包 = action.targetPackage ?: snapshot.packageName
        │     显式 targetPackage 必须与当前快照包名一致，否则失败；不启动其他应用
        ├─ PageConfigLoader.reloadPackage(目标包)（一次）
        ├─ HelperResolver.resolve(Search, 同一快照)（一次）
        │     └─ PageMatcher.match()（一次）→ 唯一命中页
        │        → 只读取该页 helpers.search
        │
        ├─ 应用页面配置无效（CONFIG_INVALID）
        │     └─ SEARCH_CONFIG_INVALID（带 Validator 原因码；不回退）
        │
        ├─ 应用无页面配置（CONFIG_MISSING）/ 当前页无 Search Helper（definition=null）
        │     └─ SEARCH_CONFIG_MISSING
        │        （不调用 MacroBuilder.genericSearch；targetPackage 是否为空不改变结果）
        │
        └─ 当前页有 Search Helper
              │
              ▼
        EnhancedSearchCoordinator（统一入口）
          ├─ SearchKeywordConverter（ORIGINAL / PINYIN_INITIALS / PINYIN_FULL）
          └─ 按当前页配置的 method 分发
              ├─ GeneralSearchExecutor
              │     └─ SearchActionRunner → MacroActionExecutor（正常任务串行域内）
              │           Tap(entry) → SetText(converted) → [submit] PressKey(DPAD_CENTER)
              ├─ ExplicitIntentSearchExecutor
              │     └─ SearchLaunchChannel
              │           ├─ AppSearchIntentLauncher（Context.startActivity）
              │           └─ RootSearchIntentLauncher（RootShellGateway → runcon ... am start）
              ├─ DeepLinkSearchExecutor
              │     └─ SearchLaunchChannel（同上，ACTION_VIEW + Uri）
              └─ VirtualKeyboardSearchExecutor
                    └─ SearchActionRunner → MacroActionExecutor（正常任务串行域内）
                        Tap(entry) → [Tap(switch)] → [wait] → Tap(key)... → [Tap(submit)]
                        // 仅直接字符键盘（一字符一按键），第一版不是 T9（§5.5.1）
```

### 3.3 模块职责

| 模块 | 职责 | 不负责 |
|---|---|---|
| `MacroTvCommandExecutor` | 识别 `SearchMedia`；始终观察一次当前页面并解析目标包；加载一次包配置；经 `HelperResolver` 取得唯一命中页的 Search 定义；应用无页面配置（`CONFIG_MISSING`）或当前页无 Search 定义时返回 `SEARCH_CONFIG_MISSING`（配置无效返回 `SEARCH_CONFIG_INVALID`）；不调用 `MacroBuilder.genericSearch` | 拼音转换、Intent 构造、键盘坐标、Root 命令拼装；跨页搜索；通用搜索回退 |
| `HelperResolver` / `PageMatcher`（既有，E2 复用） | 执行一次页面匹配；唯一命中 `home` 就只读 `home.json.helpers.search`；未配置返回 `Matched(definition=null)`；零命中/冲突/快照错误返回失败 | 扫描同包其他页、应用级默认 Helper、继承、合并、回退 |
| `SearchConfigParser`（新，E2；类型化解析） | 把 `HelperResolver` 已返回的**当前页** Search JSON AST 映射为类型化 `SearchHelperConfig`；只做类型映射与必要的防御性检查 | 页面匹配、扫描其他页面、应用级配置定位、重复实现完整 Schema Validator、执行、重试、回退 |
| 运行时执行阶段（`EnhancedSearchCoordinator` / 各 executor） | 只校验运行时才能确定的动态值：`{keyword}` 替换后 Extra 最终值长度、URI 编码与最终 URI 长度、Extra 类型转换、Root argv/命令总长及执行前安全检查 | 重复静态 Schema 校验、页面匹配、跨页配置定位、自动回退 |
| `EnhancedSearchCoordinator`（新，E2） | 统一入口：校验请求、转换关键词、按 `method` 分发执行器、映射结果/错误、记录日志 | 构建通用宏、重试、回退、结果识别 |
| `SearchKeywordConverter`（新，E3） | `ORIGINAL/PINYIN_INITIALS/PINYIN_FULL` 纯逻辑转换；复用 M4 `PinyinMatcher` 的汉字音节能力 | 搜索、点击、选择输入法 |
| `GeneralSearchExecutor`（新） | `Tap(entry)` → `SetText(converted)` → 可选 `PressKey(DPAD_CENTER)`（电视遥控器“确定”键） | 判断搜索是否成功 |
| `ExplicitIntentSearchExecutor`（新） | 构造类型化显式 Intent；APP/ROOT 通道启动 | 改写用户意图、自动切换通道 |
| `DeepLinkSearchExecutor`（新） | 关键词 URI 编码、模板替换、ACTION_VIEW 启动 | 结果页识别 |
| `VirtualKeyboardSearchExecutor`（新） | 键盘档案解析、预检、逐字符 Tap、可选提交（**仅直接字符键盘**） | 识别输入是否生效、T9 多击/候选/预测 |
| `SearchActionRunner`（新） | 以现有 `MacroActionExecutor` 顺序执行搜索步骤；全局间隔；失败即停；取消透传 | 观察页面、重试、回退、改宏；建立第二动作队列 |
| `SearchDisplayMetricsProvider`（新，E2 引入；E4 复用；极薄只读端口） | 返回当前显示宽高像素；生产实现**只读 `AccessibilityService.resources.displayMetrics`（与 `Tap` 同一来源、同一服务实例）**，仅用于测试注入替身 | 第二套尺寸来源、`getRealMetrics`、Insets/状态栏/导航栏补偿、方向/缩放策略 |
| `SearchLaunchChannel`（新） | 最小平台抽象：APP `startActivity` / ROOT 固定 `am start` argv | 任意 Shell、通用命令执行 |
| `KeyboardProfileStore/Validator`（新，E4） | 独立键盘档案 JSON 的读取、严格校验、用户覆盖 | 页面匹配、坐标自动采集 |
| `PageConfigValidator/Loader`（M5-B） | **扩展**：`PageConfigValidator` 是 Search 配置结构校验的唯一权威入口；仅注册并校验 `helpers.search` 子 Schema，校验范围保持单页。Loader 继续按 `(packageName, page.id)` 整文件选源与按包原子发布 | 搜索执行、跨页 Helper 唯一性、包级缓存合并、键盘档案加载、字段级合并 |
| `MacroActionExecutor`（M5-D） | **复用**：执行 Tap/SetText/PressKey | 感知搜索语义、拼音、Intent |
| `AccessibilityActionBridge`（M5-D） | **复用**：Tap/SetText 真实动作 | 搜索策略 |
| `RootShellGateway`（M5-D4） | **复用**：固定 argv 的 Root 执行、超时/退出码/输出 | 搜索配置解释、任意命令入口 |

### 3.4 关键边界

- **【已确定设计】** `HelperResolver` 只返回 Search 辅助器 JSON，不执行搜索；`MacroBuilder` 不承担搜索策略判断；`AndroidMacroActionExecutor` 不包含应用专用搜索逻辑。
- **【已确定设计】** Enhanced Search 不重复实现 Tap/SetText/PressKey；通过 `MacroActionExecutor` 端口调用既有单动作执行器。
- **【已确定设计】** Root 不是独立搜索方式；`execution` 只是 Intent / Deep Link 的通道选择。
- **【已确定设计（第三轮修订）】** 不设计候选策略列表；当前匹配页面最多一个 `helpers.search`，其 `method` 决定本页搜索方式。不同页面可有各自配置，同一应用的 Search 不是全局唯一对象。
- **【已确定设计（第四轮修订）】** 当前页面没有 Search Helper 时不得调用 `MacroBuilder.genericSearch()`；`GENERAL` 也必须由本页配置显式声明。`targetPackage == null` 不改变该规则；`targetPackage != null` 仍须遵守当前前台包名校验与页面配置选择规则（§5.1/§11.4）。
- **【已确定设计】** 单次任务不重新观察页面、不重新匹配配置、不重新生成步骤、不自动重试、不自动切换方式；固定等待只表示时间间隔，不表示条件成立。
- **【已确定设计（第二轮修订）】** 坐标换算不另选屏幕尺寸来源：归一化坐标的像素换算与坐标范围检查，都跟随 Tap 现有实现（`service.resources.displayMetrics`）。若 Tap 未来更换尺寸来源，Enhanced Search 跟随复用，**不允许出现两套坐标计算标准**（§9.3）。

---

## 4. Search 辅助对象配置 Schema

### 4.1 载体与页面级辅助对象规则（第三/四轮修订）

**【已确定设计（项目负责人确认，适用于全部辅助对象）】** `helpers.search` 沿用 Schema v1 的页面 `helpers` 容器与现有文件组织 `辅助器/<包名>/<页面>.json`，不新增应用级配置根节点。规则如下：

1. **一个应用包目录可以有多份页面配置**；每份真实页面 JSON 独立声明自己的 `helpers`。
2. **同一应用的不同页面可以分别声明同一种辅助对象**，包括 `search`、`targets`、`player`、`numbering` 及未来类型；这些对象彼此独立，允许配置不同、执行方式不同。
3. **每个页面内部，每种辅助对象暂时最多一个**：`helpers.search`、`helpers.player`、`helpers.numbering` 各至多一个对象。**`helpers.targets` 也是每页一个集合对象，不是“每页只能有一个目标”**：该集合内部可按 M4 保留的原始目标名声明多个目标定义（现有 Schema 上限为每集合 100 项、键 1～64 字符；同一集合内目标名必须唯一，按原始目标名精确、区分大小写匹配，不提供别名或通配；集合与键规则沿用 M5-B 冻结值，目标值内部字段按 M5-E 目标 Helper 子 Schema 另行定稿，本轮不改变）。同一页面重复同键由 `StrictJsonParser` 报 `JSON_DUPLICATE_KEY`，语义冲突由子 Schema 报错。
4. **当前任务只使用 `PageMatcher` 唯一命中的那个页面**的 helpers。其他页面即使声明同类 Search 也不参与。
5. **当前页面缺少所请求 Helper**：`HelperResolver` 返回 `Matched(pageId, definition=null)`，表示“当前页未配置该辅助对象”；SearchMedia 的四种 method 都要求专用 Search 配置，**一律映射为 `SEARCH_CONFIG_MISSING`**。**不扫描同包其他页面、不自动借用、不选择唯一应用级对象、不回退旧通用搜索。**
6. **禁止隐式继承、覆盖、字段级合并、默认回退**。默认/用户来源只按 `(packageName,page.id)` 整文件替换；同一页面内用户文件完整替换默认同页，不做字段级合并；不同 page.id 的 helpers 永不合并（详见 §4.1.1）。
7. Search 的 method 与当前页配置自洽即可；位置不再由 `page.id` 限定。四种 method 都可以出现在任意真实页面配置中。同一应用首页、history 页、search_results 页可以分别配置 GENERAL/EXPLICIT_INTENT 等，互不冲突。

#### 4.1.1 禁止的辅助器继承与 M5-B 既有配置选源（第四轮修订澄清）

以下两组概念必须严格区分，不得混写：

| 概念 | 规则 | 是否允许 |
|---|---|---|
| 跨页面继承 / 覆盖 / 字段合并 | 不同 `page.id` 的 helpers 永不互相继承、覆盖或合并 | **禁止** |
| 应用级默认 Helper | 不存在应用级 Search/Targets/Player/Numbering 默认对象 | **禁止** |
| 当前页缺少 Helper 时借用其他页 | 只读唯一命中页；缺失即 `SEARCH_CONFIG_MISSING` 或未配置，不得扫描/借用 | **禁止** |
| 从同包其他 page.id 或应用级默认补入缺失 Search | 当前页没有 `helpers.search` 时不得补齐；同页默认来源仍按 M5-B 整文件选源 | **禁止**（跨页补齐） |
| 同页默认 → 用户整文件替换 | 用户同键文件可靠存在时，完整替换默认同键页；不继承默认文件中的任何字段 | 允许（M5-B 既有选源） |
| 用户文件损坏 / 校验失败 | 不得回退默认同页；该包本次更新失败并保留旧完整副本（如存在） | M5-B 既有行为 |
| 不同 `page.id` 各自选源 | 每个页面独立按 `(packageName, page.id)` 选源，互不影响 | 允许（这不是继承） |

- 以上“同页默认/用户整文件替换”是 **M5-B `PageConfigLoader` 既有选源机制**，不是本轮新增的辅助器继承；`§11.3` 与 `§13.2` 按同一口径描述。
- 本轮**不修改** Loader 的选源、原子发布、旧副本保留语义；也不新增任何跨页继承、字段合并或应用级默认 Helper。
- 当前页缺少 Search 时，唯一正确结果是 `SEARCH_CONFIG_MISSING`（或 `HelperResolver` 的 `Matched(definition=null)` 阶段结果），而不是从同包其他 page.id 或应用级默认配置“补一个 Search”。同页默认文件仍按 M5-B 既有选源规则参与。

> 已取消：`enhanced_search` 保留页、包级唯一 Search Helper、Loader 包级 Search 冲突检查、`SearchConfigResolver` 应用级定位、非页面方式免页面匹配、当前页缺少 Search Helper 时回退通用搜索。任何旧轮次中的相反表述均以本节为准。

配置示例（`EXPLICIT_INTENT`，逻辑路径 `辅助器/<包名>/history.json`，页面本身必须是可唯一识别的真实历史页）：

```json
{
  "schemaVersion": 1,
  "page": {
    "id": "history",
    "name": "历史记录",
    "recognition": {
      "containsAll": ["历史记录", "搜索"]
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

> `history.json` 声明 Search 不表示 Search 只属于历史页；其他真实页可各自声明自己的 Search。上例仅说明已匹配的 history 页如何执行显式 Intent，`PageMatcher` 未命中 history 时该配置一律不参与本次任务。

### 4.2 `helpers.search` 字段（第一轮修订：不适用字段严格拒绝）

| 字段 | 类型 | 必填 | 默认值 | 适用方式 | 语义与校验 |
|---|---|---:|---|---|---|
| `method` | string enum | 是 | 无 | 全部 | `GENERAL` / `EXPLICIT_INTENT` / `DEEP_LINK` / `VIRTUAL_KEYBOARD`；大小写敏感；未知值报 `UNSUPPORTED_SEARCH_METHOD` |
| `queryFormat` | string enum | 否 | `ORIGINAL` | 全部 | `ORIGINAL` / `PINYIN_INITIALS` / `PINYIN_FULL`；未知值报 `UNSUPPORTED_SEARCH_QUERY_FORMAT` |
| `execution` | string enum | 否 | `APP` | `EXPLICIT_INTENT` / `DEEP_LINK` | `APP` / `ROOT`；其他方式**不允许出现该字段，出现即 Validator 拒绝** |
| `entry` | object | 条件 | 无 | `GENERAL` / `VIRTUAL_KEYBOARD` | `{x,y}` 归一化屏幕坐标；两种方式必填；其他方式出现即拒绝 |
| `submit` | boolean | 否 | `false` | `GENERAL` / `VIRTUAL_KEYBOARD` | GENERAL：`true` 时 SetText 后 `PressKey(DPAD_CENTER)`（电视遥控器“确定”键，见 §5.2）；VK：`true` 时逐字符后点档案 `submitButton`（应用虚拟键盘上的“确定/搜索”按钮，**不是系统 ENTER 键**）；其他方式出现即拒绝 |
| `intent` | object | 条件 | 无 | `EXPLICIT_INTENT` | 显式 Intent 组件与 Extras；该方式必填；其他方式出现即拒绝 |
| `deepLink` | object | 条件 | 无 | `DEEP_LINK` | URI 模板与可选目标包；该方式必填；其他方式出现即拒绝 |
| `keyboardProfile` | string | 条件 | 无 | `VIRTUAL_KEYBOARD` | 键盘档案 ID；该方式必填；格式 `^[a-z][a-z0-9_]{0,63}$`，必须与文件名主干一致；其他方式出现即拒绝。**第一版档案只能描述“一字符一按键”的直接字符键位，不是 T9 布局描述**（§5.5.1/§9.2） |

**【已确定设计（第一轮修订）】** 不同搜索方式只读取自己需要的字段；**已知但不适用的字段一律拒绝，Validator 不静默忽略**：

- `GENERAL`：允许 `method/queryFormat/entry/submit`，`entry` 必填；**不允许出现** `execution`、`intent`、`deepLink`、`keyboardProfile`。
- `EXPLICIT_INTENT`：允许 `method/queryFormat/execution/intent`，`intent` 必填；**不允许出现** `entry`、`submit`、`deepLink`、`keyboardProfile`。
- `DEEP_LINK`：允许 `method/queryFormat/execution/deepLink`，`deepLink` 必填；**不允许出现** `entry`、`submit`、`intent`、`keyboardProfile`。
- `VIRTUAL_KEYBOARD`：允许 `method/queryFormat/entry/submit/keyboardProfile`，`entry` 与 `keyboardProfile` 必填；**不允许出现** `execution`、`intent`、`deepLink`。

同时明确：

- **校验职责（第四轮修订）**：本节所有字段结构、必填/类型、枚举、未知字段、method 专属/不适用字段、静态长度与静态约束，均由 `PageConfigValidator` 在加载阶段**唯一负责**；`SearchConfigParser` 只做类型化映射，不重复实现第二套完整 Schema Validator（§4.11）。
- **未知字段一律拒绝**（`UNKNOWN_FIELD`）；重复键由 `StrictJsonParser` 拒绝。
- **method 专属字段必须完整、合法**（缺 `entry`/`intent`/`deepLink`/`keyboardProfile` 即拒绝；字段内部结构按 §4.3～§4.5 校验）。
- **不适用字段不能静默忽略**：出现即配置错误（fail-closed），不是仅做类型检查后放行。
- **配置错误不能自动回退其他搜索方式，也不能静默使用通用搜索**：配置无效即整次搜索失败并报告，不回退（见 §5.1）。
- 运行时不得因某字段存在而偷偷切换到该字段描述的方式（`execution` 不因出现在 GENERAL 中而生效）。

**【已确定设计（第二轮修订）】`VIRTUAL_KEYBOARD` 配置层面的能力边界**：

- 第一版 `keyboardProfile` 指向的键盘档案只描述**直接字符键盘**（26 键或其他直接布局）：一个字符一个可点击坐标，逐字符 Tap。
- 档案必须能表达该应用实际可用的字符键；字母、数字以及必要的特殊按钮（切换、提交）分层表达，不描述“一个键位代表多个字符”的 T9 语义。
- 配置不能表达 T9 多击次数、候选序号、预测词列表；出现这类需求的配置一律视为超出第一版，`VIRTUAL_KEYBOARD` 不为其扩展字段。
- 若目标应用只有 T9 输入方式且无法切到一字符一按键的键盘，第一版**明确报告不支持**，不临时增加 T9 逻辑（§5.5.1/§9.7）。

> 错误码分层：Validator/Loader 内部原因码用 `UNSUPPORTED_SEARCH_METHOD` / `UNSUPPORTED_SEARCH_QUERY_FORMAT` / `INVALID_SEARCH_INTENT` / `INVALID_SEARCH_DEEP_LINK` / `INVALID_SEARCH_DEEP_LINK_PACKAGE` / `INVALID_KEYBOARD_PROFILE_REFERENCE`；运行时 `SearchExecutionResult` 统一映射为 `SEARCH_METHOD_UNSUPPORTED` / `SEARCH_QUERY_FORMAT_UNSUPPORTED` / `SEARCH_CONFIG_INVALID` / `SEARCH_DEEP_LINK_PACKAGE_MISMATCH`。内部原因码进入 `details`，不得与运行时公开码混用为同一层级。这里不存在“跨页 Search 冲突”错误码，因为不同页面声明 Search 本来就是合法的。

### 4.3 `entry` 对象

| 字段 | 类型 | 必填 | 约束 |
|---|---|---:|---|
| `x` | number | 是 | 有限数值，`0.0 ≤ x ≤ 1.0`；归一化屏幕宽度 |
| `y` | number | 是 | 有限数值，`0.0 ≤ y ≤ 1.0`；归一化屏幕高度 |

- 原点为当前显示区域左上角；`x` 向右，`y` 向下。
- 坐标基准是**可点击控件中心**，不是控件左上角，也不是图片估算位置。
- v1 不提供 `space` 字段；Search Helper 的 `entry` 固定使用全屏归一化空间。`helpers.targets` 的 `space` 语义不适用于 Search。
- 运行时用实际显示宽高换算，并裁剪到屏幕内；**换算的尺寸来源与 Tap 完全一致（`service.resources.displayMetrics`），见 §9.3**；不硬编码 1920×1080。
- 不根据图片估算坐标；必须由真机页面采集/校准得到。

### 4.4 `intent` 对象（EXPLICIT_INTENT）

| 字段 | 类型 | 必填 | 约束 |
|---|---|---|---|
| `component` | string | 是 | Activity 的**全限定类名**；1～255 字符；符合 Java 类名；必须以配置所属包名 + `.` 为前缀；不得包含 `/`、空白或控制字符 |
| `extras` | array | 是 | 1～16 项（**【第一版暂定安全值，待真机验证】**）；至少一项 string extra 的值包含 `{keyword}`；空数组在加载期拒绝 |

**【已确定设计】** `intent.component` 是 Activity 类名，不是 `Intent` action 字符串。`targetPackage` 由当前页面包名确定；若 M4 `SearchMedia.targetPackage` 非空，它必须已经与当前页面包名一致，不能只凭该字段选择其他应用配置。执行时构造 `ComponentName(targetPackage, component)`，组件类名还必须以该包名为前缀。

**【设计判断】** 要求 `component` 以 targetPackage + `.` 为前缀，防止应用配置启动其他应用组件；如真实应用确实把搜索 Activity 放在独立包且已验证，需单独评审放行，不在 E1 默认放宽。

`extras[]`：

| 字段 | 类型 | 必填 | 约束 |
|---|---|---|---|
| `key` | string | 是 | 1～128 字符；`^[A-Za-z][A-Za-z0-9_.-]*$`；同一 extras 内不得重复 |
| `type` | string enum | 是 | `string` / `int` / `long` / `boolean` / `float`；大小写敏感 |
| `value` | string | 是 | JSON 中必须为字符串；**模板 1～256 字符；无 ISO 控制字符；非空白；按 `type` 严格解析（转换在执行时进行）；string 替换后最终值 1～512 字符（超出失败，不截断）**。长度值属**【第一版暂定安全值，待真机验证】**（数值沿用第一轮修订，本轮只补性质标注，见 §5.1） |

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
| `uriTemplate` | string | 是 | **模板 1～2048 字符**（**【第一版暂定安全值，待真机验证】**，数值沿用第一轮修订）；必须含字面量 `{keyword}`；必须是带 scheme 的绝对 URI；不得含空白/ISO 控制字符 |
| `packageName` | string | 否 | 合法 Android 包名；1～255 字符；省略时使用 `targetPackage`；显式填写时必须与 `targetPackage` 完全相等，否则加载期拒绝（`INVALID_SEARCH_DEEP_LINK_PACKAGE` / 运行时 `SEARCH_DEEP_LINK_PACKAGE_MISMATCH`） |

- **【已确定设计（第一轮修订）】** URI 长度统一口径：**模板 ≤2048 字符；替换关键词并完成 URI 编码后的最终 URI ≤4096 字符**（超出失败，不截断）；最终 URI 必须具有合法 scheme；拒绝控制字符。Root argv 中的 URI 参数遵循同一最终 URI 4096 上限（见 §7.4/§8.4），不存在模板级 2048 与 argv 级 4096 互相冲突的第二套口径——2048 只约束模板本身，4096 约束替换+编码后的最终 URI（含 Root argv 参数）。
- **【已确定设计】** 执行时只对 `{keyword}` 做 URI 参数编码，不改变模板中的静态部分（不对模板静态部分重复编码）；模板里的 `?`、`&`、`=`、`#` 等分隔符由配置作者负责。
- 推荐编码语义：Android `Uri.encode(convertedKeyword)`；空格为 `%20`，中文按 UTF-8 百分号编码，`&`/`=`/`?`/`#`/`/` 等保留字符被编码。
- 多个 `{keyword}` 全部替换；替换值为空时报 `SEARCH_KEYWORD_EMPTY`，不得生成缺少搜索词的 URI。
- **【已确定设计（第三轮修订）】** 第一版不允许借助 Search 配置跨应用启动。`targetPackage` 是当前配置所属包；`packageName` 省略时解析为 `targetPackage`，显式填写时必须与 `targetPackage` 完全相等，Validator/运行时执行器均按同一规则拒绝不一致。
- `Intent` 使用 `ACTION_VIEW`；`packageName` 存在/省略时均解析为同一目标包并调用 `setPackage`。APP 通道加 `FLAG_ACTIVITY_NEW_TASK`。
- ROOT 通道固定为 `am start -a android.intent.action.VIEW -d <encodedUri> -p <targetPackage>`。
- URI 校验失败报 `SEARCH_DEEP_LINK_URI_INVALID`；不得把原始关键词直接拼进 URI 后启动。

### 4.6 `queryFormat` 语义

**【已确定设计（第四轮修订）】** `GENERAL` 是 Search Helper 的一种 `method`，**必须由当前页面 `helpers.search.method` 显式声明**，不是“没有 Search 配置时的默认行为”，也不是旧通用搜索回退。当前页面没有 `helpers.search` 时，SearchMedia 一律返回 `SEARCH_CONFIG_MISSING`；`MacroBuilder.genericSearch()` 可以保留在 M5-C 代码中、不要求删除或重构，但 E2 的 SearchMedia 路由不得调用它作为替代路径。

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

- `GENERAL` / `VIRTUAL_KEYBOARD` **不允许配置** `execution`（出现即 Validator 拒绝，见 §4.2）；它们只走 Accessibility 动作。
- Root **不是**独立搜索方式，`method` 枚举中没有 `ROOT`。
- `execution=APP` 失败不得自动改用 ROOT；`execution=ROOT` 失败不得自动改用 APP。当前页面只配置一种确定通道，其他页面可独立选择自己的通道。
- 是否真的需要 `ROOT` 由 E2 真机调查决定；没有证据时默认 `APP`。

### 4.8 完整 JSON 示例（合成应用，非真实资产）

以下为**同一合成包** `com.example.tv` 的页面级独立示例。除 §4.8.2 与 §4.8.3 是 `history.json` 的 APP/ROOT 二选一替代写法外，其余示例可以同时部署：每个真实页面文件各自声明一份 Search，互不冲突，不产生“包级 Search 重复”。

- `home.json`：GENERAL；`history.json`：EXPLICIT_INTENT；`search_results.json`：DEEP_LINK；`vk_search.json`：VIRTUAL_KEYBOARD。
- 四种 method 均放在**真实页面** JSON 中，每页都有正向识别条件；执行前必须先唯一命中该页。EXPLICIT_INTENT/DEEP_LINK 虽不要求本页有搜索 UI，但仍由本页配置决定入口与参数。
- 均省略 `activity`，因为真实 T1 快照 Activity 可能为 null；示例只说明配置结构，不代表这些合成文字在真实应用上已验证。

#### 4.8.1 GENERAL（真实页面 `home.json`）

```json
{
  "schemaVersion": 1,
  "page": {
    "id": "home",
    "name": "首页",
    "recognition": {
      "containsAll": ["首页", "搜索"]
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

执行含义：当前快照唯一命中该页 → `Tap(entry)` → `SetText("xiyouji")` → `PressKey(DPAD_CENTER)`（电视遥控器“确定”键，见 §5.2）。

#### 4.8.2 EXPLICIT_INTENT（APP；真实页面 `history.json`）

```json
{
  "schemaVersion": 1,
  "page": {
    "id": "history",
    "name": "历史记录",
    "recognition": {
      "containsAll": ["历史记录", "搜索"]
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

执行含义：当前快照唯一命中 `history` 后，只使用该页的 Search 配置；本页不需要存在可点击搜索入口，也不要求它是搜索页。构造 `ComponentName("com.example.tv", "com.example.tv.SearchActivity")`，写入 `search_key="XYJ"`、`search_from="voice"`，经 APP 通道启动；不检查结果页。

#### 4.8.3 EXPLICIT_INTENT（ROOT；`history.json` 的替代写法，不与 §4.8.2 同时部署）

```json
{
  "schemaVersion": 1,
  "page": {
    "id": "history",
    "name": "历史记录",
    "recognition": {
      "containsAll": ["历史记录", "搜索"]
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

执行含义：唯一命中 `history` 后，按该页 ROOT 配置构造固定 argv `runcon u:r:shell:s0 am start -n com.example.tv/com.example.tv.SearchActivity --es search_key <keyword>`，经既有 `RootShellGateway` 执行；不修改 SELinux、不拼任意 Shell。

#### 4.8.4 DEEP_LINK（真实页面 `search_results.json`）

```json
{
  "schemaVersion": 1,
  "page": {
    "id": "search_results",
    "name": "搜索结果页",
    "recognition": {
      "containsAll": ["搜索结果", "搜索"]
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

执行含义：唯一命中 `search_results` 后，使用该页 Deep Link 配置；`xiyouji` URI 编码后替换 `{keyword}`，构造 `ACTION_VIEW`，限定 `com.example.tv`，经 APP 通道启动；不检查结果页。

#### 4.8.5 VIRTUAL_KEYBOARD（真实页面 `vk_search.json`）

```json
{
  "schemaVersion": 1,
  "page": {
    "id": "vk_search",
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

> 上例仅列部分按键用于说明结构；正式档案必须覆盖该应用实际会使用的全部字符键，否则预检会报 `SEARCH_KEYBOARD_KEY_MISSING`，**且预检失败时零点击**（一个字符都不输入）。`com.example.tv`、`example_t26` 均为合成标识，不是真实应用资产。
>
> **【已确定设计（第二轮修订）】该示例只说明“一字符一按键”的直接字符键盘，不是 T9 布局**：档案里每个键名都是单个 ASCII 字母/数字，`keys` 不支持“一个键位代表 abc 三个字符 + 多击次数”的表达；`switchKey` 只表示“切换到该直接字符键盘”的按钮，不表示 T9/26 键输入法切换语义；`submitButton` 表示应用键盘上的“确定/搜索”按钮。第一版不描述候选词栏、不描述预测词、不描述中文 IME 候选序号。若某应用只有 T9 或无直接字符键盘，第一版结论为**暂不支持**（§5.5.1/§9.7）。
>
> **【待真机确认】** 拼音首字母转换结果可能含大写（如 `XYJ`）。若应用键盘只有小写键，档案只能登记小写坐标，此时点击后应用实际输入大写还是小写、其搜索是否大小写不敏感，必须在 T1 实测（§9.5 第 9 条）；**不得仅凭点击坐标成功就认为应用已经正确输入了预期字符**。

### 4.9 配置版本与兼容策略

- **【已确定设计】** Search Helper 不新增独立版本号；它受页面配置 `schemaVersion=1` 约束。E2 将其注册为 Schema v1 的受控 Helper 子 Schema。
- **【已确定设计】** 键盘档案独立文件，使用自己的 `schemaVersion=1`；读取器只接受整数 `1`。
- 新字段默认必须可选，旧 v1 配置继续有效；删除/重命名/改变语义、新增必填字段、把非法值变为有不同执行含义的合法值，均需版本升级评审。
- 未知字段、重复键、错误类型、错误枚举一律拒绝；不做字段级合并；用户键盘档案整文件覆盖默认同 ID 档案。
- 旧读取器遇到新 Search Helper 会以 `HELPER_SCHEMA_UNAVAILABLE` 拒绝，这是 Schema v1 严格策略的预期行为，不承诺前向兼容。
- **【源码事实】** 当前冻结的 `M5_Schema_v1.md` 把 `helpers.search` 内部字段留给 M5-E；本文即该扩展设计。E2 实施时应补充 Schema 说明或独立子 Schema 文档，但不得把本文未批准字段提前写入生产。
- **【已确定设计（第一轮修订）】** `M5_Architecture.md` §4.6 的 `submitKey: "ENTER"` 只是早期示意。E1 将其收敛为 `submit: boolean`：v1 专用 GENERAL 搜索的提交键固定为 **`DPAD_CENTER`（电视遥控器“确定/OK”键，KEYCODE_DPAD_CENTER=23）**，不是键盘 `ENTER`（KEYCODE_ENTER=66，见 §5.2 的区分说明）；不开放任意按键映射、不为搜索新增按键枚举；`VIRTUAL_KEYBOARD` 的 `submit=true` 仍使用键盘档案 `submitButton` 坐标（应用虚拟键盘上的“确定/搜索”按钮，不是 Android 系统 ENTER 键）；`EXPLICIT_INTENT` / `DEEP_LINK` 不需要提交键。若未来确需按键枚举，再单独评审，不在 E1 提前引入。

### 4.10 包名占位约定（第二轮修订：银河奇异果临时占位）

**【已确定设计（项目负责人决定）】** 当前设计与开发阶段，文档中**银河奇异果**相关的配置示例/实施说明暂时统一使用：

```text
com.qiyi.video
```

- **`com.qiyi.video` 是当前临时占位包名，不代表已经确认银河奇异果实际安装包名。** 后续由项目负责人亲自手动替换为最终确认的包名。
- 该占位决定只统一“银河奇异果的开发占位配置”，不改变其它事实：
  - **央视频的真实名称必须保持**：包名 `com.newtv.cboxtv`、Activity `com.newtv.cboxtv.plugin.search.SearchActivity`、Extra `search_key`，不得替换为 `com.qiyi.video`（已有 T1 实测记录，§2.8）。
  - **M4 `AppRegistry` 源码事实必须保持**：内置 `com.qiyi.video` 的显示名是“爱奇艺”，内置条目不含 `com.gitvdemo.video`（§2.8/§11.1）；不得为统一占位而把注册表事实写错。
- 占位包名只影响文档示例与后续 E5/E6 的开发期配置；**不得据此认定银河奇异果已注册、已安装或已具备搜索能力**，E6 前仍需 E0 调查与 T1 实测。
- 替换为最终包名时，需要同步的位置：E2～E7 示例配置、`辅助器/<包名>/` 目录名、键盘档案 `packageName`、`intent.component` 前缀、`deepLink.packageName`、包名匹配示例、以及 `PROJECT_STATUS.md` 的相关记录。替换属项目负责人决定，开发助手不得自行猜测或改写。
- 本文所有其它合成示例（`com.example.tv` 等）继续保持合成性质，不因本约定改为 `com.qiyi.video`。

> 说明：本文没有“银河奇异果专用”的完整 JSON 示例，现有 §4.8 示例均使用合成包 `com.example.tv`；本节的约定用于约束后续新增的银河奇异果示例与实施说明，避免出现 `com.gitvdemo.video` 与 `com.qiyi.video` 两套占位并存。

### 4.11 配置校验职责边界（第四轮修订）

**单一权威校验原则**：`PageConfigValidator` 是 Search 配置结构校验的唯一权威入口；`SearchConfigParser` 不维护第二套完整 Schema 校验规则。

| 阶段 | 职责 | 不负责 |
|---|---|---|
| `PageConfigValidator`（加载期） | Search 配置结构是否合法；必填字段与字段类型；未知字段拒绝；`method` 枚举合法性；method 专属字段与不适用字段严格拒绝；静态长度限制；Intent、Deep Link、Keyboard Profile 引用等静态配置约束；当前 Schema 能在加载阶段确定的其他规则 | 页面匹配、搜索执行、键盘档案独立文件的完整校验、运行时替换/编码/类型转换后的动态值 |
| `SearchConfigParser`（类型化解析） | 接收 `HelperResolver` 已从唯一命中页面提取的 Search JSON AST；将其转换为类型化 `SearchHelperConfig`；允许必要的防御性检查 | 页面匹配、扫描其他页面、应用级配置定位、重复实现完整 Schema Validator、执行/重试/回退 |
| 运行时执行阶段（coordinator / executors） | 只有运行时才能确定的内容：`{keyword}` 替换后的最终 Extra 值长度；URI 编码与最终 URI 长度；Extra 类型转换结果；Root argv/命令总长度；实际执行前的运行时安全检查 | 重复静态 Schema 校验、跨页配置定位、自动回退 |

- 必要防御性检查允许存在，但不得形成第二套独立、重复维护的完整校验规则；同一非法配置不得由 Validator 与 Parser 各写一套不同错误口径。
- 本分工与 §3.3 模块职责表、§11.3 M5-B 集成说明、§13.2 测试计划使用同一口径。

---

## 5. 四种搜索方式的执行流程

### 5.1 公共前置步骤

所有方式共享同一入口与失败即停原则：

1. **【已确定设计】** 只消费 M4 已解析的 `TvAction.SearchMedia`；不重新解析、不改写 query / targetPackage。
2. **【源码事实】** query 非空白、≤64、无 ISO 控制字符已由调度层校验；Enhanced Search 仍做防御性复核（空白、控制字符、转换后长度）。
3. **【已确定设计（第三轮修订）】配置选择必须先观察一次当前页面**。四种 method 都调用 `PageObserver.observe()` 一次；不存在“显式 targetPackage 就跳过观察/页面匹配”的分支。
4. **目标包解析**：
   - `targetPackage == null` → 使用 `snapshot.packageName`；缺失即 `SEARCH_TARGET_PACKAGE_UNRESOLVED`。
   - `targetPackage != null` → 必须与 `snapshot.packageName` 完全相等，否则 `SEARCH_TARGET_NOT_FOREGROUND`；不自动启动或切换到目标应用。
5. **【设计判断】** 目标包必须已安装（`PackageManager` 检查）；未安装 → `SEARCH_TARGET_NOT_INSTALLED`，不加载配置、不启动。
6. **【已确定设计】** 只加载一次目标包配置：`PageConfigLoader.reloadPackage(targetPackage)`，随后使用 `snapshot().packageConfig(targetPackage)`。
7. **【已确定设计（第四轮修订）】** 使用同一快照调用 `HelperResolver.resolve(HelperReference.Search, ...)`，由其内部只做一次 `PageMatcher`：
   - 页面唯一命中后，**只读取该页** `helpers.search`；其他页面的 Search 不参与，也不存在跨页数量统计。
   - 零命中、冲突、快照错误、包名不一致均明确失败；不把其他页面当作替代。
   - `NotFound` 表示包级配置缺失；`Matched(definition=null)` 表示“当前页未配置 Search”。**SearchMedia 对两者一律返回 `SEARCH_CONFIG_MISSING`，与 `targetPackage` 是否为空无关；不得改用 `MacroBuilder.genericSearch()` 或其他页面配置。**
   - `definition!=null` 时，仅把该对象交给 `SearchConfigParser`，再读取其 `method/queryFormat/...`；四种 method 都必须先完成上述页面观察与唯一匹配。
8. **【设计判断】** 配置无效：`SEARCH_CONFIG_INVALID`，带 Loader/Validator 原因码；不得回退通用搜索。
9. **【已确定设计】** 关键词转换失败：`SEARCH_PINYIN_CONVERSION_FAILED` 等；不得改用原文再搜。
10. **【已确定设计】** 专用方式执行失败：立即停止并报告；不得改走 GENERAL、不得换另一个 method、不得重试。
11. **【已确定设计】** 成功只表示“输入/提交动作已按要求执行完”，不检查结果页、不判断找到影片。

**当前页面 Search 配置处理矩阵（第四轮修订；四种 method 相同）**

| 情况 | 处理 |
|---|---|
| 应用没有可用页面配置 | 明确失败：包级配置缺失返回 `SEARCH_CONFIG_MISSING`；配置无效返回 `SEARCH_CONFIG_INVALID` |
| 当前页面匹配成功，但没有 `helpers.search` | `SEARCH_CONFIG_MISSING` |
| 当前页面有 Search 配置 | 解析并执行当前页面配置指定的 method |
| 页面零命中、页面冲突、快照错误 | 明确失败 |
| 配置无效 | 明确失败，不回退 |
| 专用搜索执行失败 | 明确失败，不切换其他 method，不回退 |

- `GENERAL` 是必须显式声明的 Search method，不是没有 Search 配置时的默认行为。
- `targetPackage == null` 不代表可以使用旧通用搜索路径。
- `targetPackage != null` 时仍需遵守当前前台包名校验及页面配置选择规则。
- 四种 method 都必须先观察当前页面、匹配页面，再读取当前页面自己的 Search 配置。
- `EXPLICIT_INTENT` 和 `DEEP_LINK` 不依赖页面搜索 UI，但仍然依赖当前页面配置选择。

> **配置无效的执行口径**：Loader 本次返回 `CONFIG_INVALID` 时，SearchMedia 失败并报告，不使用该包旧完整副本、不回退通用搜索。Loader 保留旧副本是加载器状态，不等同于执行器可选择旧副本。此口径沿用 C4/M5-D 最终验收的严格失败决定。

**搜索执行安全上限（【第一版暂定安全值，待真机验证】；第一轮统一口径、第二轮补性质标注，数值未变）：**

> **性质说明（第二轮修订）**：下表全部数值是**第一版设计的初始安全边界**，用于让 E2～E7 有一个明确、可复现的失败边界，**不是永远不可修改的架构契约**。
>
> - 这些值部分尚未经过 T1 真机验证；E2～E7 通过实际测试验证其合理性（长度是否够用、超时是否够、动作数是否受限）。
> - 现有值暂时保留，**本轮不扩大也不缩小**；其中 Extra 模板值/最终值、URI 模板/最终 URI、Root 命令总长沿用第一轮已统一的数值，本轮只补标注、不改数值。
> - 如果真机测试发现超时不足、长度不合理或动作数量受限：**先记录测试数据（实际耗时、实际长度、失败位置、失败码），再决定是否调整**；不得凭主观判断先改上限。
> - **不允许因为某个测试暂时失败，就自动放宽所有限制**；每次调整都要能指出是哪一项、依据哪条实测数据、影响哪些配置。
> - 调整属设计变更，需在阶段报告与本文件登记；不得在代码里悄悄改常量而不留记录。
> - **本文其它分散出现的数值同属这一性质**（不逐条重复标注）：键盘档案 `keys` ≤64 项、`layoutName` ≤64 字符、`referenceWidth/Height` 1～10000、`switchWaitMs` ≤5000ms、组件名/包名 ≤255、Extra key ≤128、`argv` ≤64 等；这些是结构或资源边界，同样按“先实测、再评审、后调整”处理。

| 上限 | 值 | 性质 | 说明 |
|---|---:|---|---|
| 原始 query | 64 UTF-16 | 【第一版暂定安全值，待真机验证】（既有调度层常量） | 调度层 `CommandPolicy.maxQueryLength` 已保证；E1 不修改 |
| 转换后关键词（GENERAL/Intent/DeepLink） | 128 UTF-16 | 【第一版暂定安全值，待真机验证】 | 超出失败，不截断 |
| 转换后关键词（VK） | 32 UTF-16 | 【第一版暂定安全值，待真机验证】 | 超出失败，零点击；`PINYIN_FULL` 易放大，优先 initials/original |
| Extra 模板值（JSON 中） | 256 字符 | 【第一版暂定安全值，待真机验证】（数值沿用第一轮） | 加载期校验；空白值与 ISO 控制字符拒绝 |
| Extra 替换后最终值（string） | 512 字符 | 【第一版暂定安全值，待真机验证】（数值沿用第一轮） | 执行期校验；超出失败，不截断；非 string 类型不得含 `{keyword}` |
| 搜索动作步数 | 40 | 【第一版暂定安全值，待真机验证】 | 覆盖 VK 32 字符 + 入口 + 切换 + 提交；超出失败 |
| Intent extras | 16 | 【第一版暂定安全值，待真机验证】 | 超出失败 |
| URI 模板 | 2048 字符 | 【第一版暂定安全值，待真机验证】（数值沿用第一轮） | 模板本身；加载期校验 |
| 最终 URI（替换 + URI 编码后） | 4096 字符 | 【第一版暂定安全值，待真机验证】（数值沿用第一轮） | 执行期校验；Root argv 的 URI 参数同一上限 |
| Root 单参数长度（最终 argv 元素） | ≤4096 UTF-16，且满足各字段更严上限 | 【第一版暂定安全值，待真机验证】 | URI 参数 ≤4096；string Extra 最终值 ≤512；其他参数按 component/package/key/类型各自上限；超限不截断 |
| Root 命令总长（引用拼接后含退出码标记） | 16384 字符 | 【第一版暂定安全值，待真机验证】（数值沿用第一轮） | 旧值 8192 不足以容纳字段合法最坏组合，已废弃；见 §8.4 |
| Root 命令超时 | 5000ms | 【第一版暂定安全值，待真机验证】 | 不重试；与既有 Root 按键默认一致 |
| 整体任务超时 | 15000ms | 【第一版暂定安全值，待真机验证】（既有 Dispatcher） | 由既有 `DispatcherConfig` 决定，**E1 不延长**；超时预算是否足够由 E2/E4 实测校准 |

**【第一版暂定安全值，待真机验证】统一清单（逐项对照，便于评审与后续校准登记）**：

| 项目 | 当前设计值 | 校验时机 | 主要校准阶段 |
|---|---:|---|---|
| 原始搜索词长度 | 64 UTF-16 code units | 调度层（既有） | E2 复核（不改） |
| 普通搜索转换后关键词 | 128 UTF-16 code units | 执行前 | E3（转换）+ E2（GENERAL） |
| VK 转换后关键词 | 32 UTF-16 code units | 执行前（零点击） | E4 |
| 搜索动作数量 | 40 | 构建后执行前 | E2（GENERAL）/E4（VK） |
| Extra 数量 | 16 | 加载期 | E2 |
| Extra 模板值 / 最终值 | 256 / 512 字符 | 加载期 / 执行期 | E2（数值沿用第一轮） |
| URI 模板 / 最终 URI | 2048 / 4096 字符 | 加载期 / 执行期 | E2（数值沿用第一轮） |
| Root 命令超时 | 5000ms | 每次 Root 执行 | E2 |
| Root 单参数长度 | ≤4096 UTF-16 + 字段更严上限 | 构造最终 argv 后、调用 gateway 前 | E2 |
| Root 命令总长度 | 16384 字符 | 调用 gateway 前 | E2（数值沿用第一轮） |
| Dispatcher 整体超时 | 15000ms | 任务级 | E2/E4（只记录，不延长） |

**【已确定设计（第三轮修订）Validator 与运行时同一限制口径】**

- Extra 的 JSON `value` 对所有 type 均限 1～256 UTF-16、非空白、无 ISO 控制字符；只有 `type=string` 可含 `{keyword}`。替换后的 string 最终值限 1～512；非 string 无占位替换，仍受模板与数值格式约束。
- Deep Link 模板限 1～2048；替换并完成 URI 编码后的最终 URI 限 1～4096。最终 URI 同时是 Root `-d` 的单参数，因此不存在另一个 argv URI 上限。
- Root 任一最终 argv 元素还必须 ≤4096，并满足该元素所属字段的更严上限：string Extra 最终值 ≤512、key ≤128、component/package ≤255、URI ≤4096。Root 引用拼接后的命令总长 ≤16384，含分隔符与既有 `; echo __MSD_ROOT_EXIT=$?` 退出码标记。
- Validator 校验可在加载期确定的模板、字段和结构上限；运行时执行器在占位替换、类型转换、URI 编码及 argv 构造后重新校验最终值。两者不得各自发明不同数值，也不得靠截断让配置“通过”。
- 上述数值全部为**【第一版暂定安全值，待真机验证】**，不是 T1 实测得出的系统极限。

**【待真机确认（第二轮修订）：VK 32 字符的时序风险】** 最多 32 个转换后字符时，实际动作序列可能是：入口 Tap + 切换 Tap + 切换等待（`switchWaitMs`，最高 5000ms）+ 32 次字符 Tap + 提交 Tap。按默认全局间隔 300ms 粗算，字符间隔已达 ≈9.6s，叠加切换等待与各动作自身耗时后，**可能逼近甚至超过 15000ms 整体超时**。因此：

- E4 必须以真机实测记录：单次 Tap 实际耗时、32 字符总耗时、切换等待取值、失败发生在第几个字符、失败码是 `SEARCH_ROOT_TIMEOUT`/任务超时还是动作失败。
- 如果确实超时不够：**先记录上述数据，再评审最小调整方案**（例如按实测把 VK 上限降到可完成的字符数、或在 E4 任务书内调整 `switchWaitMs` 默认/上限），并在文档与状态文件登记。
- **不提前增加复杂的动态超时机制**（不做按字符数动态计算预算、不做执行中延长超时、不做分段超时链）；第一版仍是一个固定上限 + 失败即停。

### 5.2 GENERAL（通用搜索方式，必须由当前页显式配置）

**适用**：应用搜索框可通过坐标点按聚焦，且聚焦后标准 `ACTION_SET_TEXT` 可写入。

**前置条件**：

- 页面快照可用，且包名与目标包一致；否则 `SEARCH_TARGET_NOT_FOREGROUND` / `SEARCH_PAGE_SNAPSHOT_UNAVAILABLE`。
- `PageMatcher` 唯一命中当前真实页面，且 `HelperResolver` 从该页取得非空 Search 定义；否则按零命中/冲突/当前页未配置分别返回 `SEARCH_PAGE_NOT_MATCHED` / `SEARCH_PAGE_CONFLICT` / `SEARCH_CONFIG_MISSING`，不读取其他页面。
- `entry` 合法；`queryFormat` 合法；转换后关键词非空且 ≤128（【第一版暂定安全值，待真机验证】，§5.1）。

**步骤**（执行前一次性构建，不在步骤间观察页面）：

```text
1. Tap(entryX, entryY)                        // 点击搜索输入区，聚焦
2. SetText(convertedKeyword)                  // 复用既有 Accessibility SetText
3. [submit == true] PressKey(DPAD_CENTER)     // 电视遥控器“确定”键；submit=false 跳过
```

- **【已确定设计（第一轮修订）】提交键为 `DPAD_CENTER`（KEYCODE_DPAD_CENTER=23，电视遥控器“确定/OK”键），不是 `ENTER`（KEYCODE_ENTER=66，键盘 Enter 键）**。`MacroKey` 中两者本就是不同按键（源码事实：`MacroKey.ENTER` 注释即写明“与电视遥控器确认键 DPAD_CENTER 区分”）；电视遥控器只有“确定”键，没有键盘 Enter 键。本设计**复用既有 `PressKey` 的 DPAD_CENTER 定义与固定路由**（D4：经 Root `runcon u:r:shell:s0 input keyevent 23` 注入，该路由已在 T1 验证生效）；**不为搜索新增按键枚举，不使用 ENTER**。本文其余章节若提及 ENTER，只用于说明它不是本设计采用的提交键。
- `execution/intent/deepLink/keyboardProfile` 不适用本方式；配置中出现即被 Validator 拒绝（见 §4.2），运行时不读取。
- 步骤之间由 `SearchActionRunner` 按全局动作间隔等待；默认 300ms，范围 0～2000ms；动作位于正常 `CommandDispatcher` 任务串行域内，但不覆盖 key-test 旁路（见 §11.5）。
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
- 关键词转换完成且长度 ≤128（【第一版暂定安全值，待真机验证】，§5.1）。
- **【已确定设计（第三轮修订）】** 已观察一次当前页面，`PageMatcher` 唯一命中，`HelperResolver` 从该页取得 `method=EXPLICIT_INTENT` 的配置；显式 targetPackage 若存在必须等于当前页面包名。
- 当前页不需要存在搜索入口，也不要求是搜索页面；但页面未命中、冲突或本页未配置 Search 均失败，不能改读其他页面。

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
3. 复用既有 RootShellGateway 依次完成 checkAvailability()、hasCommand("am") 与固定 runcon...id 域探测
4. RootShellGateway.execute(argv, 5000ms)
5. 检查 timedOut、exitCode、stderr/stdout 失败特征
6. 退出码 0 且无失败特征 -> 启动请求被接受；不验证页面
```

- `execution=APP` 失败不得改用 ROOT；`execution=ROOT` 失败不得改用 APP。
- 不启动当前页面、不点击搜索入口坐标；`entry`/`submit`/`deepLink`/`keyboardProfile` 不适用本方式，配置中出现即被 Validator 拒绝（见 §4.2），运行时不读取。
- 成功的唯一含义：`startActivity` 未抛异常，或 `am start` 命令被系统 shell 接受并返回 0/无错误特征。**不是搜索结果成功**。
- `am start` 输出 `Warning: Activity not started, intent has been delivered to currently running top-most instance.` 视为启动请求已接受，不视为搜索成功，也不重试。
- 输出 `Error: Activity not started` / `does not exist` / `Permission Denial` / `Exception` / `AVC: denied` 等视为失败。

### 5.4 DEEP_LINK（深度链接）

**适用**：应用暴露搜索 Deep Link URI，可通过 `ACTION_VIEW` 拉起搜索页并携带关键词。

**前置条件**：

- `deepLink.uriTemplate` 至少含一个字面量 `{keyword}`，且为带 scheme 的绝对 URI。
- 模板长度 ≤2048，无空白/控制字符。
- `execution` APP 或 ROOT；`packageName` 省略时使用 `targetPackage`，显式填写则必须与 `targetPackage` 相等。
- 关键词转换完成且长度 ≤128（【第一版暂定安全值，待真机验证】，§5.1）。
- **【已确定设计（第三轮修订）】** 已观察一次当前页面，`PageMatcher` 唯一命中，`HelperResolver` 从该页取得 `method=DEEP_LINK` 的配置。
- 当前页不需要存在搜索入口或就是搜索页面；但不允许无页面匹配时选择应用级配置，也不允许跨应用启动。

**步骤**：

```text
1. 校验模板
2. convertedKeyword = SearchKeywordConverter.convert(query, queryFormat)
3. encodedKeyword = Uri.encode(convertedKeyword)
4. uri = uriTemplate.replace("{keyword}", encodedKeyword)   // 全部替换
5. 校验最终 uri：scheme 存在、长度 ≤4096、无控制字符
6. 校验 `deepLink.packageName == null || deepLink.packageName == targetPackage`；不等即失败
7. APP:
     Intent(ACTION_VIEW, Uri.parse(uri))
       .addFlags(FLAG_ACTIVITY_NEW_TASK)
       .setPackage(targetPackage)
       -> startActivity
   ROOT:
     runcon u:r:shell:s0 am start -a android.intent.action.VIEW -d <uri>
       -p <targetPackage>
8. 成功 = 启动请求被接受；不检查搜索页/结果页
```

- **【已确定设计（第三轮修订）】** 包名策略：`packageName` 省略时使用 `targetPackage`；显式存在时必须与 `targetPackage` 完全相等。两者都只会 `setPackage` 到当前配置所属包，不允许跳转到其他应用；不一致直接失败，不尝试、不降级、不忽略 `packageName`。若 T1 实测某些 URI 必须不限定包，需单独评审并记录，不在 v1 静默放宽。
- 不对模板静态部分做二次编码；只编码替换值。
- URI 构造失败（scheme 缺失、模板 >2048 或最终 >4096、控制字符、编码异常）→ `SEARCH_DEEP_LINK_URI_INVALID`，不启动。
- 启动请求被接受不等于进入搜索结果；不重新观察、不判定成功。

### 5.5 VIRTUAL_KEYBOARD（虚拟键盘，第一版：直接字符键盘，不是 T9）

**适用**：搜索框无可编辑 Accessibility 控件，但应用自带可点击的**直接字符键盘**（26 键或其它“一字符一按键”布局，含数字键）；必须通过逐字符坐标按键输入。

**明确不适用**：T9 九宫格多击、T9 候选词选择、预测输入、中文输入法候选栏、需要“同一键位多次点击/选择候选序号”的键盘（§5.5.1）。

**前置条件**：

- 当前匹配页面自己的 Search Helper 存在且 `method=VIRTUAL_KEYBOARD`；同应用其他页面的 Search 不参与。
- 页面快照可用且 `PageMatcher` 唯一命中该配置所属页面；目标包与当前页面包名一致。
- `keyboardProfile` 非空，档案存在、Schema 合法、`profile.packageName == targetPackage`；档案只描述直接字符键（不符合即 `SEARCH_KEYBOARD_PROFILE_INVALID`）。
- `entry` 合法；`submit=true` 时档案必须有 `submitButton`。
- 关键词转换完成；长度 ≤32 UTF-16 code units（**【第一版暂定安全值，待真机验证】**，见 §5.1）。这是**转换后**长度；`PINYIN_FULL` 会放大中文片名，长标题通常应选 `PINYIN_INITIALS` 或 `ORIGINAL`。超限在动作前失败、零点击，不截断。
- 预检（输入前一次性完成）：转换后每个字符都能在档案 `keys` 中找到（ASCII 大小写回退规则见 9.5）；**缺少任一按键 → `SEARCH_KEYBOARD_KEY_MISSING`，立即失败，零点击**。
- 预检同时确认：坐标全部为 `0.0～1.0` 有限数值、显示宽高可取得（与 Tap 同一来源，§9.3）、动作总数不超过 40。

**步骤**（执行前一次性构建）：

```text
1. Tap(entry)                              // 打开/聚焦搜索输入区
2. [profile.switchKey != null] Tap(switch) // 切换到应用自带键盘
3. [switch 后] wait(profile.switchWaitMs ?: globalDelay)
4. 逐字符：Tap(keyCenter(char))；字符间 wait(globalDelay)
5. [submit == true] Tap(profile.submitButton)
```

- `entry` 使用 Search Helper 的 `entry`；`switchKey`/`submitButton` 使用键盘档案坐标。**`submitButton` 代表应用虚拟键盘上的“确定/搜索”按钮，不是 Android 系统 ENTER 键**（与 §5.2 的 `DPAD_CENTER` 是两回事：VK 提交点的是应用自绘按钮坐标，不是系统按键）。
- 所有坐标都是归一化坐标；运行时换算为实际屏幕像素（换算来源与 Tap 一致，见 §9.3）。
- 等待全部为固定 `delay()`，不等待“键盘出现/文本变化/结果出现”；不做任何执行后检查。
- `switchWaitMs` 存在时优先于全局间隔；仅作用于“切换键点击后、第一个字符前”这一处。其余按键间隔仍用全局值。
- 缺键、档案缺提交按钮、档案包名不匹配、坐标非法 → 预检失败，零点击。
- 执行中某一 Tap 明确失败 → **立即停止**，返回 `SEARCH_KEY_TAP_FAILED`（带字符序号/坐标/底层错误）；**不重试、不跳过、不更换布局、不改用其它输入方式**。
- `submit=false` 成功表示字符点击序列完成，不表示输入框显示/应用搜索提交。
- **【已确定设计（第二轮修订）】第一版不是 T9 方案**：键盘档案必须是“一个字符对应一个可点击键”的直接键位，逐字符一次 Tap 输入。若某应用只有 T9 且需要多击/候选选择，E1 结论为**暂不支持**，明确报告，不写猜测逻辑（§5.5.1）。

#### 5.5.1 第一版 VIRTUAL_KEYBOARD 能力边界（不是 T9）

**第一版只支持**：

| 能力 | 第一版规则 |
|---|---|
| 键盘类型 | 26 键或其它**直接字符键盘**（每个可输入字符有独立可点击键位） |
| 字符覆盖 | 支持档案中配置的字母（`a-z`/`A-Z`）、数字（`0-9`）以及必要的特殊按钮（切换键、提交按钮） |
| 输入方式 | 每个字符通过**现有 Accessibility Tap** 点击一次；不新增底层输入实现 |
| 预检 | 输入前**一次性检查所有字符**是否都有对应按键 |
| 缺键处理 | 缺少任一按键 → **立即失败，零点击**（不产生半截关键词） |
| 执行中点击失败 | **立即停止**，不重试、不跳过、不更换布局 |
| 坐标来源 | T1 实测采集的键盘档案（归一化坐标）；尺寸来源与 Tap 一致 |

**第一版不支持**：

- T9 九宫格多击输入（同一键位重复点击代表不同字符）。
- T9 候选词选择、候选序号点击。
- 预测输入、联想词、自动补全。
- 中文输入法候选栏选择。
- 自动推断按键布局（从节点/文字反推键位）。
- 自动切换多种键盘布局（档案 A 失败换档案 B）。
- 通过 OCR 或截图识别键位。
- 输入后验证（不检查输入框文本、不校验字符是否真的进入搜索框）。

**明确结论**：如果应用只有 T9 输入方式，且无法切换到一字符一按键的键盘，第一版应**明确报告暂不支持**：正确做法是该应用**不声明 `VIRTUAL_KEYBOARD` 配置**（改用该页显式配置的 Intent/DeepLink/GENERAL，或记录为暂不支持）；若仍强行配置，运行期按实际情形明确失败（无可用直接字符档案 → `SEARCH_KEYBOARD_PROFILE_NOT_FOUND`；档案缺对应字符键 → `SEARCH_KEYBOARD_KEY_MISSING`），details 标注 `keyboardLayoutUnsupported=t9`。**不临时增加 T9 逻辑**，不写多击次数/候选序号猜测。

**必须同时遵守的两条判定纪律**：

1. **拼音首字母转换结果可能是大写**（如 `XYJ`）。键盘档案需要能够明确表达实际可用的字符键；若应用键盘只有小写字母，只能登记小写坐标，此时点击后应用实际输入是大写还是小写、搜索是否大小写不敏感，**必须在 T1 真机测试中确认**（§9.5 第 9 条），不得凭推断写死。
2. **不得仅凭点击坐标成功，就认为应用已经正确输入了预期字符**。`Tap` 成功只表示手势被系统接受；`SEARCH_KEY_TAP_FAILED` 未出现也不等于输入正确。真实输入效果只能由 E4 的真机人工观察证据说明。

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
9. **长度**：原始 query 已由 Dispatcher 限制 ≤64；转换后统一上限 128 UTF-16 code units；VK 另限 ≤32。以上均为**【第一版暂定安全值，待真机验证】**（§5.1），超限在动作前失败。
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
| `string` | `String` | 原样；替换 `{keyword}`；**模板 1～256 字符、非空白、无 ISO 控制字符；`{keyword}` 替换后最终值 1～512 字符（超出失败，不截断）**；长度值属**【第一版暂定安全值，待真机验证】**（数值沿用第一轮） | `SEARCH_EXTRA_TYPE_CONVERSION_FAILED` |
| `int` | `Int` | 十进制，严格整数；32 位范围 | 同上 |
| `long` | `Long` | 十进制，严格整数；64 位范围 | 同上 |
| `boolean` | `Boolean` | 仅 `true`/`false` | 同上 |
| `float` | `Float` | 有限十进制；`Float.parseFloat`；拒绝 NaN/Infinity | 同上 |

- **【已确定设计（第一轮修订）】长度口径全文统一**：JSON 中的 Extra 模板值 1～256 字符；`{keyword}` 替换后的最终值 1～512 字符；继续拒绝空白值和 ISO 控制字符；模板级长度/空白/控制字符校验发生在加载期（Validator），替换后最终值长度校验发生在执行期（超出失败，不截断）。本文其余章节（§4.4 字段表、§5.1 上限表、§8.4 Root 校验表）与本表同一口径，不存在其他长度口径。
- **【已确定设计（第二轮修订）】** 上述 256 / 512 是**【第一版暂定安全值，待真机验证】**（§5.1）：第一轮已统一的数值不变，仅补性质标注；E2 用真实 Extra 长度在 T1 上核对，若合法配置被误拒，先记录实际长度再评审调整，不得直接放宽或直接截断。
- **【已确定设计】非 string 类型的 Extra 不允许使用 `{keyword}` 占位符**（加载期拒绝 `SEARCH_PLACEHOLDER_TYPE_INVALID`）。
- **【已确定设计】类型转换仍然在执行时进行**（结构、长度、枚举、未知字段校验在加载期）：ROOT 通道在构造 argv 时按 `type` 转换；APP 通道在 `putExtra` 时按 `type` 转换。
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
- **模板长度 1～2048**；不得含空白、ISO 控制字符、`\u0000`。
- 关键词先 `Uri.encode`，再替换；不对模板其他部分编码/解码（只编码关键词替换值）。
- **最终 URI 再次校验 scheme 与长度（≤4096，替换 + URI 编码后）**；失败 `SEARCH_DEEP_LINK_URI_INVALID`。**Root argv 中的 URI 参数遵循同一最终 URI 的 4096 字符上限**（见 §8.4），不存在 argv 级别的另一套 URI 长度口径；2048 只约束模板、4096 只约束最终 URI（含 Root argv 参数），两层不冲突。
- `packageName` 可选；省略时使用 `targetPackage` 并 `setPackage`；若显式存在，必须是合法包名且与 `targetPackage` 完全相等，否则 Validator/运行时拒绝，见 §4.5/§5.4。
- **【第二轮修订】** 2048 / 4096 均为**【第一版暂定安全值，待真机验证】**（§5.1）；数值沿用第一轮修订，本轮只补性质标注，不改口径、不改数值。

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
| `SEARCH_CONFIG_MISSING` | 目标包无页面配置（Loader `CONFIG_MISSING`），或当前唯一命中页未配置 Search；四种 method 一律适用，`targetPackage` 是否为空不改变结果；不得读取其他页面，不得回退 `genericSearch` |
| `SEARCH_CONFIG_INVALID` | Loader/Validator 判定配置无效，或 Search 子 Schema 不合法 |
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
| `SEARCH_DEEP_LINK_PACKAGE_MISMATCH` | 显式 `deepLink.packageName` 与当前配置所属 `targetPackage` 不一致；禁止跨应用启动 |
| `SEARCH_INTENT_LAUNCH_FAILED` | APP/ROOT 启动请求明确失败 |
| `SEARCH_ROOT_UNAVAILABLE` | Root 不可用 |
| `SEARCH_ROOT_PERMISSION_DENIED` | Root 授权拒绝 |
| `SEARCH_ROOT_COMMAND_NOT_FOUND` | `runcon` / `am` 不存在 |
| `SEARCH_ROOT_SELINUX_DENIED` | SELinux/AVC 拒绝 |
| `SEARCH_ROOT_TIMEOUT` | Root 命令超时 |
| `SEARCH_ROOT_COMMAND_TOO_LONG` | 构造出的 Root 命令总长超 16384 上限（执行前失败，不调用 gateway） |
| `SEARCH_ROOT_COMMAND_FAILED` | Root 命令非 0/输出错误/退出码未知 |

> 与既有 `ErrorCodes` 的关系：`ROOT_UNAVAILABLE`、`ROOT_PERMISSION_DENIED`、`ROOT_COMMAND_NOT_FOUND`、`ROOT_SELINUX_DENIED`、`ROOT_COMMAND_FAILED`、`ACTION_TIMEOUT` 已存在。**本文采用新增 `SEARCH_ROOT_*` 作为搜索运行时错误码**，不复用既有码作为 `searchError`；底层 details 继续保留 `rootStatus`、`rootExitCode`、`rootStderr` 等既有语义。E2 不得两套并存。

---

## 8. Root 安全调用设计

### 8.1 Root 执行通道源码调查结论（第一轮修订重新核对）

**【源码事实】** 当前项目生产 Root 路径（本轮重新核对源码，不凭接口名称推断）：

- `SuRootShellGateway` 通过 `ProcessBuilder("su", "-c", command)` 启动。
- `command` 不是任意 JSON 字符串，而是 `argv.joinToString(" ") { shellQuote(it) }` + 固定退出码标记后缀。
- `shellQuote`：安全字符 `[A-Za-z0-9_./:=+-]+` 直接使用；其余单引号包裹，内部 `'` 转义为 `'\''`。
- `SuMacroRootKeyInjector` 的 argv 固定为 `["runcon","u:r:shell:s0","input","keyevent",<数字键码>]`。
- T1 已验证该路径可注入 DPAD_UP/DOWN/LEFT/RIGHT/CENTER；`rootShellContext=u:r:shell:s0`；无 AVC。
- 该路径未修改 SELinux 策略、未关闭 SELinux、未加宽 allow、未引入 `sendevent`/`uinput`。

**【源码事实】Root 可用性检查能力清单（对设计原则五个问题的回答，详见 §2.6/§8.5）**：

1. `RootShellGateway` 当前提供什么？——接口已有三项能力：`checkAvailability()`（授权检查，`AVAILABLE/DENIED/SU_NOT_FOUND/UNKNOWN`）、`hasCommand(name)`（命令存在检查）、`execute(argv, timeoutMs)`（固定 argv 执行 + shellQuote + 退出码标记 + 超时 + 输出上限）。
2. Root 按键注入器如何检查可用性？——私有 `ensureReady` 三步：`checkAvailability()` → `hasCommand("input")` → 域探测 `execute(["runcon","u:r:shell:s0","id"])`（要求 uid=0 且域为 `u:r:shell:s0`）；通过后缓存、失败清除重检。
3. 是否存在可复用的 Root 授权、UID、SELinux 域或命令可用性检查？——授权与命令存在检查可直接经既有接口复用；UID/SELinux 域探测无公开接口，但其探测命令就是固定 argv `runcon u:r:shell:s0 id`，可经既有 `execute()` 完成。
4. 搜索模块能否通过现有接口完成必要检查？——**能**。授权（`checkAvailability`）、命令存在（`hasCommand("am")`）、UID/域（`execute` 固定探测 argv + 输出校验）全部可用既有接口表达。
5. 如果不能，最小扩展是什么？——**不需要扩展**。E2 不新增任何 gateway 接口方法（`RootShellAvailability` / `hasCommand()` 是**已存在的源码事实**，不是本文凭空新增）；`RootSearchIntentLauncher` 构造时接收既有 `RootShellGateway` 即可。

**【已确定设计】** 依据上述调查：

- 优先复用现有 `RootShellGateway`/`SuRootShellGateway` 执行通道；Enhanced Search **不另建 `su` 调用、不另建第二套 RootShellGateway（实现类型）、不在搜索模块重复实现 Shell 引用与命令执行**（引用转义、退出码标记、超时、输出上限均由既有 gateway 承担）。
- 装配：`SuRootShellGateway` 与 `RuntimeRootProcessRunner` 均为无状态实现，多实例行为一致；E2 由 `AppContainer` 显式构造既有实现并注入搜索启动器（或按 E2 任务书决定共享实例），**不修改已验证的 Root 按键注入路径**（`AndroidMacroActionExecutor` 便捷构造器内部的 `SuMacroRootKeyInjector(SuRootShellGateway())` 装配保持现状）。
- 不修改 SELinux 策略；`am` 与 `input` 同为脚本、内部 `exec app_process`（`zygote_exec` 标签），从 su 给出的管理域直接执行可能落入 `zygote` 域并失去 servicemanager 访问，因此搜索 Root 通道同样固定 `runcon u:r:shell:s0` 前缀——与按键注入同理，且有下述央视频实测佐证（同一前缀）。

**【已真机验证（央视频，项目负责人提供）】** `runcon u:r:shell:s0 am start -n com.newtv.cboxtv/com.newtv.cboxtv.plugin.search.SearchActivity --es search_key <关键词>` 已在 T1 通过（经 `adb shell su 0 runcon u:r:shell:s0 ...` 执行；启动成功，`XYJ`/`xiyouji` 均搜索到《西游记》，人工观察；详见 §2.8）。

**【待真机确认】** 上述实测命令（`adb shell su 0 runcon ...`）与当前生产 `SuRootShellGateway` 的 `su -c "<quoted argv>"` 执行路径是否**等价**——生产路径未实测 `am start`。E2 必须：

1. 复用现有 `RootShellGateway`/`SuRootShellGateway`（不另建第二套 Root 通道）；
2. 在 T1 上经**生产 App 内链路**对 `am start` 做实测（可用央视频 SearchActivity 作为真实对象）；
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
| extra value | 模板字符串 1～256；string 替换后最终值 1～512；无 ISO 控制字符；按 type 严格解析（执行时）；float 有限 |
| URI | 模板 ≤2048；含 `{keyword}`；scheme 合法；最终 URI ≤4096 且无控制字符；关键词已编码；**Root argv 的 URI 参数遵循同一 ≤4096 上限** |
| extras 数 | ≤16 |
| argv 数 | ≤64（组件 + 最多 16×3 + 固定头部；留余量） |
| 单参数长度 | 任一最终 argv 元素 ≤4096 UTF-16，同时满足字段更严上限：URI ≤4096（与最终 URI 同一口径）；string Extra 替换后最终值 ≤512；key ≤128；component/package ≤255；其他 typed value 仍受模板 ≤256 与类型格式约束。Validator 与运行时不得使用不同口径 |
| 命令总长 | **≤16384 字符**（按 gateway `shellQuote` 拼接后的命令字符串计，含退出码标记后缀）；超出在执行前由搜索启动器失败（`SEARCH_ROOT_COMMAND_TOO_LONG`），不调用 gateway |

> **【第一版暂定安全值，待真机验证】** 上表中的 `extra value 256/512`、`URI 2048/4096`、`extras ≤16`、`argv ≤64`、`单参数 ≤4096`、`命令总长 ≤16384` 与 §5.1 同一清单、同一性质：数值沿用第一轮修订，本轮只补性质标注，**不改数值**。E2 在 T1 上用真实配置与真实命令长度核对；若发现合法配置被误拒，先记录实际长度数据，再评审调整，不得直接放宽。

- **【已确定设计（第一轮修订）】命令总长上限由 8192 调整为 16384 的原因**：字段全部合法的最坏组合（16 个 string extras ×（`--es` + key ≤128 + 替换后 value ≤512 + 分隔符）+ component ≤511 + 固定头部 + 退出码标记 ≈ 1.1 万字符）已超过旧值 8192，旧口径不足以容纳合法配置，予以废弃。16384 覆盖全部「字段合法且未被引用放大」的组合；病态值（如 value 内大量单引号触发 shellQuote 转义放大，最坏约 4 倍）可能触发该上限——这是执行期资源安全边界，不是字段口径矛盾，触发时明确失败、不截断、不放宽字段上限。
- 该总长检查在搜索启动器内、调用 gateway 之前进行：E2 以**与 gateway 相同的引用规则做纯长度预估**（复用同一算法或等价函数；实际执行引用仍由 gateway 唯一完成，预估函数不拼接执行命令）。
- 非法值不得“截断后执行”；必须失败。
- 控制字符（`isISOControl`）一律拒绝，包括换行、制表、NUL。
- 拒绝以 `--` 开头的 Extra key（regex 已不允许）；Extra value 是否允许以 `--` 开头由 E2 T1 实测决定，默认允许但记录测试。

### 8.5 执行、超时、退出码与错误输出

- 命令超时固定 **5000ms**（与现有 Root 按键默认一致；**【第一版暂定安全值，待真机验证】**，§5.1）；不新增无限等待。
- **【已确定设计（第一轮修订）】执行前检查全部复用既有 `RootShellGateway` 接口方法，不新增接口**（`RootShellAvailability` 与 `hasCommand()` 是既有接口能力，源码事实见 §2.6/§8.1）。检查链与按键注入器 `ensureReady` 相同的三步：
  1. `checkAvailability()`：
     - `AVAILABLE` → 继续；
     - `DENIED` → `SEARCH_ROOT_PERMISSION_DENIED`；
     - `SU_NOT_FOUND` → `SEARCH_ROOT_UNAVAILABLE`；
     - `UNKNOWN` → `SEARCH_ROOT_UNAVAILABLE`。
  2. `hasCommand("am")`：不存在 → `SEARCH_ROOT_COMMAND_NOT_FOUND`。
  3. uid/域探测：`execute(["runcon","u:r:shell:s0","id"], 探测超时)`——要求 stdout 含 `uid=0` 且 SELinux 域为 `u:r:shell:s0`（与按键注入器同一固定探测 argv、同一输出判定；探测失败按 stderr 特征映射 `SEARCH_ROOT_SELINUX_DENIED` / `SEARCH_ROOT_COMMAND_NOT_FOUND`）。
  - 探测通过后可缓存（与按键注入器的 `verified` 缓存策略一致：成功缓存、失败清除重检）；是否与按键注入器共享缓存由 E2 任务书决定，但两侧判定规则不得漂移。
  - 【设计判断】该检查链三项超时（各 3s）+ 命令 5s 的最坏串行耗时 ≈ 14s，接近 Dispatcher 15s 整体上限；E2 须以 T1 实测校准检查链耗时（缓存命中后单次搜索不再重复探测），必要时在任务书内调整检查超时，但**不得延长整体任务超时**。
  - **【第二轮修订】超时不足时的处置顺序（与 §5.1 同一口径）**：先记录实测数据（各步实际耗时、命中的环节、失败码、是否首次授权），再评审最小调整方案（例如仅调整单项检查超时的任务书参数）；**不提前增加动态超时机制**（不做按字符数/命令长度动态延长、不做执行中二次延时），不改 Dispatcher 整体超时。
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
| 探测无 uid=0 | `SEARCH_ROOT_PERMISSION_DENIED` | `rootUid=not_root` |
| 超时 | `SEARCH_ROOT_TIMEOUT` | `rootTimedOut=true` |
| 命令总长超限 | `SEARCH_ROOT_COMMAND_TOO_LONG` | `rootCommandLength`（执行前失败，gateway 未调用） |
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
13. **命令总长超 16384**（16 个替换后 512 字符的 string extras 等合法字段组合拼出超长命令）→ 执行前 `SEARCH_ROOT_COMMAND_TOO_LONG`，gateway 未被调用；URI 替换后 >4096 同理执行前失败。
14. **可用性检查链复用既有接口**（假 gateway）：断言检查顺序为 `checkAvailability()` → `hasCommand("am")` → 域探测 `execute(["runcon","u:r:shell:s0","id"])`；各失败分支分别映射 `SEARCH_ROOT_PERMISSION_DENIED` / `SEARCH_ROOT_UNAVAILABLE` / `SEARCH_ROOT_COMMAND_NOT_FOUND` / `SEARCH_ROOT_SELINUX_DENIED`；探测输出无 `uid=0` 或域非 `u:r:shell:s0` → 明确失败。

T1 真机：

- 已验证 Root 授权、`runcon u:r:shell:s0` 可执行；
- 已验证（项目负责人提供，经 `adb shell su 0 runcon u:r:shell:s0 am start`）：央视频 SearchActivity 启动、Extra `search_key`、`XYJ`/`xiyouji` 均可搜索到《西游记》（人工观察）；**生产 App 内 `su -c` 链路尚未复测**；
- E2 用**生产 App 内链路**（`RootSearchIntentLauncher` → 既有 gateway）复测央视频 SearchActivity 的 `am start -n` 与 `--es`；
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
| `switchWaitMs` | integer | 否 | 无 | 0～5000（**【第一版暂定安全值，待真机验证】**）；仅当 `switchKey` 存在时合法；优先于全局间隔 |
| `submitButton` | object | 否 | 无 | `{x,y}` 归一化点；Search Helper `submit=true` 时必填 |
| `keys` | object | 是 | 无 | 1～64 个键；键名单个 ASCII 字母/数字；值为 `{x,y}` |

- `keys` 键名规则：`^[A-Za-z0-9]$`；大小写敏感；正式档案建议统一小写字母。查找时先精确，再 ASCII 大小写回退（见 9.5）。
- `keys` 值不得为 `null`/数组/字符串；`x`/`y` 必须是有限 JSON number，`0.0 ≤ x ≤ 1.0`，`0.0 ≤ y ≤ 1.0`。
- **【已确定设计（第二轮修订）】档案只描述“一字符一按键”的直接字符键盘**：`keys` 的键名被限制为单个 ASCII 字母/数字，本身就**无法表达 T9 的“一个键位对应多个字符 + 多击次数”语义**；这是第一版“不是 T9 方案”在 Schema 层的体现（§5.5.1）。若某应用键盘是 T9，第一版不给该应用建档案，直接报告暂不支持。
- 档案必须能够**明确表达实际可用的字符键**：应用键盘上不存在的字符不得登记；只有小写键时只登记小写，不得凭“应该有”补大写键。大小写实际行为由 T1 实测确认（§9.5 第 9 条）。
- 档案不接受 `deleteKey`/`clearKey`/`spaceKey`/`candidateBar`/`t9MultiTapMs` 等未确定字段；未知字段拒绝。E1 不设计删除/清空/切换输入模式动作，也不设计 T9 多击间隔。
- `referenceWidth/Height` 只用于记录采集基准与人工核对，不参与运行时坐标计算；运行时以设备实际显示宽高换算。
- 不根据图片估算坐标；坐标必须来自 T1 页面采集（节点 bounds 中心或人工实测中心）。
- 不硬编码真实应用包名/键位到 Kotlin；档案由配置资产提供。

### 9.3 坐标换算（第二轮修订：尺寸来源与 Tap 完全一致）

**【源码事实（本轮核对）】** Tap 的屏幕尺寸来源与范围检查都在 `AccessibilityServiceActionPerformer.tap()` 内：

```kotlin
val metrics = service.resources.displayMetrics          // 唯一尺寸来源
if (x < 0 || y < 0) return failed(...)                  // 非负检查
if (metrics.widthPixels > 0 && metrics.heightPixels > 0 &&
    (x >= metrics.widthPixels || y >= metrics.heightPixels)) return failed(...) // 越界检查
```

**【已确定设计】** Enhanced Search **不单独选择另一套屏幕尺寸来源**，直接复用 Tap 当前使用的来源：

```text
displayWidthPixels, displayHeightPixels
    = 与 Tap 相同的 service.resources.displayMetrics
      （同一 AccessibilityService 实例、同一字段，不经过 Display/WindowManager 二次查询）

screenX = round(normalizedX * displayWidthPixels).coerceIn(0, displayWidthPixels - 1)
screenY = round(normalizedY * displayHeightPixels).coerceIn(0, displayHeightPixels - 1)
```

- **键盘档案与 `entry` 仍然只使用 0～1 归一化坐标**；运行时通过与 Tap 完全一致的屏幕宽高换算像素坐标。
- **不建立第二套尺寸体系**：不使用 `WindowManager.defaultDisplay.getRealMetrics()`、不使用 API 30 的 `WindowMetrics`、不读 `referenceWidth/Height` 做换算、不从页面快照节点 bounds 反推屏幕尺寸。
- **不额外引入 Insets、状态栏、导航栏补偿抽象**：Tap 用的是 `resources.displayMetrics`（按当前资源配置换算后的显示尺寸，不做窗口装饰扣除），增强搜索也用同一数值；若 T1 实测点击偏移，先报告并记录（页面、坐标、期望/实际命中），不私自加偏移公式或第二套尺寸。
- **坐标范围检查与 Tap 最终使用的屏幕范围保持一致**：换算结果被裁剪到 `[0, widthPixels-1]` / `[0, heightPixels-1]`，因此不会出现“换算通过但 Tap 判越界”的两套标准；`resources.displayMetrics` 为 0 时（理论上不可用）按 `SEARCH_DISPLAY_METRICS_UNAVAILABLE` 失败、零点击，不退回默认分辨率。
- **来源变化时跟随复用**：如果未来 Tap 的尺寸来源发生变化（例如改用显示真实尺寸），增强搜索必须跟随同步；**不允许出现两套坐标计算标准**。该约束写入 §3.4 与 §16.1 自检项。

**【设计判断】`SearchDisplayMetricsProvider` 的定位（很薄的接口，仅用于测试注入）**：

```kotlin
// 示意，不是已实现代码
data class DisplaySizePixels(val widthPixels: Int, val heightPixels: Int)

interface SearchDisplayMetricsProvider {
    /** 与 Tap 同一来源；服务未连接/数值不可用时返回 null，调用方必须失败而不是猜默认值。 */
    fun displaySizePixels(): DisplaySizePixels?
}
```

- 生产实现只有一种：读取当前 `AccessibilityService.resources.displayMetrics`（与 `AccessibilityServiceActionPerformer.tap()` 同一服务实例、同一字段）。**它不是“尺寸来源选择器”**：没有 `getRealMetrics` 实现、没有多实现策略、没有 fallback 链、没有 insets 参数。
- 保留接口的唯一理由是可测试性：JVM 测试用假 provider 返回非 1920×1080 的尺寸，验证换算与边界；测试也可用它断言“未调用 `getRealMetrics`”（§13.2 用例 63/64）。
- 该端口在 E2 就需要（GENERAL 的 `entry` 归一化换算已经要取宽高），E4 的 VK 复用同一端口；E1 只冻结来源与换算口径，不新增正式代码。若评审认为连薄接口也不必新增、直接由动作执行器内部读取即可，也可以合并——但**来源唯一性**不变。

其它坐标规则（沿用第一轮）：

- `x/y` 范围 0～1；`1.0` 裁剪为 `dimension - 1`，避免越界。
- 基准是**按键字母的正中心**；不是键位左上角、不是图片像素估算点。
- `entry`、`switchKey`、`keys[*]`、`submitButton` 全部使用同一换算。
- v1 不根据 `referenceWidth/Height` 做二次缩放；归一化已经是分辨率无关表示。参考宽高只用于审核采集环境。
- **真实键位坐标必须在 T1 上采集，不能根据示意图片估算**（§9.8）：节点 `bounds` 中心优先，节点不可用时人工逐键实测记录，图片目测一律不作为依据。

### 9.4 等待规则

**【已确定设计】**

1. 每次点击之间遵循现有全局动作间隔 `MacroExecutionConfig.delayBetweenActionsMs`（默认 300ms，0～2000ms；**【第一版暂定安全值，待真机验证】**，与 §5.1 同一性质）。
2. 键盘档案可单独配置 `switchWaitMs`（0～5000ms；**【第一版暂定安全值，待真机验证】**）。
3. `switchWaitMs` 优先于全局默认值，且**只作用于键盘切换按钮点击后、第一个字符点击前**。
4. 其他字符之间、入口点击后、提交按钮前，均使用全局动作间隔。
5. 所有等待是固定 `delay()`，不是“等待键盘出现/等待页面条件成立”；不得在等待后重新观察页面。
6. 一次搜索执行开始时读取一次全局间隔快照；执行中设置变化不改变本次节奏。键盘档案在本次搜索开始时加载一次。
7. 等待计入 Dispatcher 整体 15s 超时；取消时 `delay()` 必须可取消。
8. 不使用阻塞 `Thread.sleep`。

**【设计判断】** 若 `switchWaitMs` 未配置，使用全局间隔。若配置为 0，表示不额外等待（立即输入），仍受设备实际响应影响；T1 需验证 0 是否可靠。

**【待真机确认（第二轮修订）：32 字符的等待总账】** 按默认 300ms 与 32 字符计算，字符间隔合计已 ≈9.6s，加上入口 Tap、切换 Tap、`switchWaitMs`（最高 5000ms）、提交 Tap 与各动作自身耗时后，可能逼近甚至超过 15000ms 整体预算。E4 必须实测并记录：单次 Tap 耗时、切换等待取值、32 字符总耗时、失败位置与失败码；**先记录数据再评审最小调整方案，不提前增加动态超时机制**（§5.1）。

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

### 9.7 第一版明确不支持（第一版不是 T9 方案）

**第一版只支持**：26 键或其它直接字符键盘；一字符一对应坐标；逐字符一次 Tap；档案可表达字母/数字/必要特殊按钮；输入前一次性检查全部字符，缺一键即失败零点击；执行中点击失败立即停止。

**第一版明确不支持**：

- T9 九宫格多击、候选词选择、预测输入、拼音候选列表（**这是“不是 T9 方案”的核心**）。
- 中文输入法候选栏选择。
- 26 键中的删除键、清空键、空格键、标点/符号键（档案 Schema 也未定义这些字段）。
- 键盘布局自动识别/自动推断、OCR/截图估算、按图片估算坐标。
- 多键盘档案自动回退、按键坐标自动纠错、输入过程自动重试。
- 手机伴侣键盘坐标采集工具/Skill。
- 在不同分辨率/方向下自动重排键盘。
- 输入后验证文本/结果。

> 第一版 `VIRTUAL_KEYBOARD` 的可靠适用范围是：应用搜索页有固定 26 键（或直接字符键）布局，且目标关键词只含 `[A-Za-z0-9]`。T9 应用不满足此条件时，应明确报告不支持，而不是猜测（§5.5.1）。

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
| 配置 | `SEARCH_CONFIG_MISSING` | 目标包无页面配置（Loader `CONFIG_MISSING`），或当前唯一命中页未配置 Search；四种 method 相同，不跨页查找、不回退旧通用搜索 |
| 配置 | `SEARCH_CONFIG_INVALID` | Search Helper 结构无效；details 带 Validator 原因码 |
| 配置 | `SEARCH_METHOD_UNSUPPORTED` | method 不在四值 |
| 配置 | `SEARCH_QUERY_FORMAT_UNSUPPORTED` | queryFormat 不在三值 |
| 目标 | `SEARCH_TARGET_PACKAGE_UNRESOLVED` | 无显式 targetPackage，且无可用当前页面包名 |
| 目标 | `SEARCH_TARGET_NOT_INSTALLED` | 目标包未安装 |
| 页面 | `SEARCH_PAGE_SNAPSHOT_UNAVAILABLE` | 任一 method 的配置选择都需要快照，但快照不可用/包名缺失/不稳定/识别错误 |
| 页面 | `SEARCH_PAGE_NOT_MATCHED` | 当前应用页面零命中；不选择应用级或其他页面配置 |
| 页面 | `SEARCH_PAGE_CONFLICT` | 当前应用多个真实页面同时命中；不是同类型 Helper 跨页冲突 |
| 页面 | `SEARCH_TARGET_NOT_FOREGROUND` | 显式目标包或配置所属包不是当前前台包；不自动启动目标应用 |
| 关键词 | `SEARCH_KEYWORD_EMPTY` | 原始/转换后为空或全空白 |
| 关键词 | `SEARCH_KEYWORD_INVALID` | 控制字符或其他非法输入 |
| 关键词 | `SEARCH_KEYWORD_TOO_LONG` | 转换后超长（统一 128；VK 32；均为【第一版暂定安全值，待真机验证】，§5.1） |
| 关键词 | `SEARCH_PINYIN_CONVERSION_FAILED` | pinyin4j 对某汉字无音节 |
| 入口 | `SEARCH_ENTRY_TAP_FAILED` | GENERAL/VK 点击 entry 明确失败 |
| 输入 | `SEARCH_SET_TEXT_FAILED` | SetText 明确失败（底层 `TEXT_INPUT_FAILED` 等） |
| 提交 | `SEARCH_SUBMIT_FAILED` | 提交动作明确失败：GENERAL 的 `PressKey(DPAD_CENTER)` 或 VK 的提交按钮点击失败 |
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
| DeepLink | `SEARCH_DEEP_LINK_PACKAGE_MISMATCH` | 显式 `deepLink.packageName` 与 `targetPackage` 不一致；禁止跨应用启动 |
| Root | `SEARCH_ROOT_UNAVAILABLE` | Root 不可用/未知 |
| Root | `SEARCH_ROOT_PERMISSION_DENIED` | Root 授权拒绝 |
| Root | `SEARCH_ROOT_COMMAND_NOT_FOUND` | runcon/am 不存在 |
| Root | `SEARCH_ROOT_SELINUX_DENIED` | SELinux/AVC 拒绝 |
| Root | `SEARCH_ROOT_TIMEOUT` | Root 命令超时 |
| Root | `SEARCH_ROOT_COMMAND_TOO_LONG` | 构造的 Root 命令总长（引用拼接后）超 16384 上限；执行前失败，不调用 gateway |
| Root | `SEARCH_ROOT_COMMAND_FAILED` | Root 命令非 0/输出错误/退出码未知 |
| 上限 | `SEARCH_ACTION_LIMIT_EXCEEDED` | 搜索步骤数超限（40，【第一版暂定安全值，待真机验证】） |
| 通用 | `SEARCH_EXECUTION_ERROR` | 未归类异常（不得吞掉取消） |

### 10.3 执行完成 vs 搜索成功

**【已确定设计】** 必须始终区分：

| 概念 | 含义 | 本模块是否判断 |
|---|---|---|
| 搜索动作已执行 | Tap/SetText/按键/Intent 启动请求已按配置顺序完成，底层无明确错误 | 是 |
| 搜索已提交 | 按要求发出了提交键（GENERAL 为 `DPAD_CENTER`“确定”键）或点击了 VK 提交按钮；应用是否接受未知 | 只记录“已发送” |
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

**为什么记录 `originalQuery` / `convertedQuery`（第二轮修订补充）**：

- 目的**只是诊断搜索执行过程**：同一次搜索里，原始关键词与转换结果（原文 / 拼音首字母 / 拼音全拼）是判断“转换是否符合预期”“是否因转换导致搜不到”的唯一线索；没有这两个字段，T1 上出现空结果时无法区分「转换错误」「输入未生效」「应用本身搜不到」。
- 记录范围限定为 M4 `SearchMedia.query` 与本模块的转换输出，**不扩展到完整语音文本/ASR transcript**。
- **不记录任何敏感信息**：Root 凭据、SuperSU 授权内容、配对 Token、Cookie、Authorization Header、HTTP 请求体等一律不进入搜索日志（与 `AGENTS.md` §6 一致）。
- 如果未来需要对**正式发布环境**中的搜索词做脱敏（掩码、截断、仅记长度/哈希），应**另行评审并单独设计**；本轮不新增复杂日志框架、不引入日志分级/脱敏管线，只在写入前做长度上限与 ISO 控制字符清洗。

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
- **【待确认（第二轮修订：占位包名口径）】** M4 `AppRegistry` 内置条目不含 `com.gitvdemo.video`；其 `com.qiyi.video` 条目显示名为“爱奇艺”（源码事实，§2.8）。银河奇异果开发占位包名按项目负责人决定统一写作 `com.qiyi.video`（§4.10），**该值不代表银河奇异果已被注册或已确认安装包名**；显式 target 搜索能否解析出正确包名仍属 E1-Q12 缺口，E1 不改 M4、不改注册表。

### 11.2 M5-A（页面观察）

- 复用 `PageObserver.observe()` 与 `PageSnapshot`；不新增观察方式，不使用 uiautomator dump/OCR。
- 每次 `SearchMedia` 只观察一次，四种 method 共用该快照完成目标包解析与页面配置选择。即使 `EXPLICIT_INTENT`/`DEEP_LINK` 不点击当前页面 UI，也不能跳过这次配置选择观察。
- 快照 `activity` 可能为 null：Search 配置不得强制依赖 Activity；页面识别使用既有 `containsAny/containsAll/notContainsAny/nodeConditions`。
- 快照的 `nodes/bounds` 可用于后续键盘坐标采集，但 E1 不实现采集工具；运行时 VK 不根据节点动态找键，只用档案坐标。
- 页面变化/键盘弹出不触发重新观察；Enhanced Search 不是事件驱动编号能力。

### 11.3 M5-B（Schema / Loader / Validator / PageMatcher）

- **【已确定设计（第三轮修订）】** `helpers.search` 是 Schema v1 的扩展子 Schema；E2 在 `PageConfigWhitelists.REGISTERED_HELPER_SCHEMAS` 注册 `search`，并在 `PageConfigValidator` 增加**单页** Search 校验。
- **【已确定设计（第四轮修订）】校验职责边界**：`PageConfigValidator` 是 Search 配置结构校验的唯一权威入口；`SearchConfigParser` 只把 `HelperResolver` 已提取的当前页 Search AST 映射为类型化模型，不重复实现第二套完整 Schema Validator（§4.11）。运行时只校验替换、编码、类型转换后的动态结果。
- 不修改 `schemaVersion` 根值、`page`/`recognition`/`macros` 对普通页面的语义、Loader 选源/原子发布语义或 PageMatcher 匹配算法。
- **不新增任何包级 Search/Targets/Player/Numbering 唯一性校验**。同包不同页面声明同类型 Helper 是合法配置；同一页面重复键仍由 `StrictJsonParser` 拒绝。`helpers.targets` 是每页一个集合对象，集合内部可含多个目标定义；本阶段不改变其字段上限或目标名称规则。
- Loader 继续按包原子重载完整页面集合：多页可共存且保持独立；任一选中页非法则整包本次发布失败，保留旧完整副本。该包级事务语义不是 Helper 合并或跨页继承。同页用户配置仍按 M5-B 既有 `(packageName, page.id)` 整文件替换默认同页，不做字段级合并；不同 page.id 之间不存在继承、覆盖或补入。
- `PageConfigDocument.helpers` 仍保留 JSON AST；E2 新增 `SearchConfigParser`，只把 `HelperResolver` 已返回的命中页 Search AST 映射为类型化 `SearchHelperConfig`，不自行扫描 `PackagePageConfig`，也不负责页面匹配或应用级配置定位。
- 不新增正式资产；E1 只给合成示例。
- 错误报告沿用 `PageConfigIssue`（causeCode/packageName/source/file/path/message）。E2 建议的原因码：`UNSUPPORTED_SEARCH_METHOD`、`UNSUPPORTED_SEARCH_QUERY_FORMAT`、`INVALID_SEARCH_INTENT`、`INVALID_SEARCH_DEEP_LINK`、`INVALID_SEARCH_DEEP_LINK_PACKAGE`、`INVALID_KEYBOARD_PROFILE_REFERENCE`。可复用现有通用码时减少新增，但不得用泛化错误掩盖失败阶段。

**【已确定设计（第三轮修订）取消特殊页面机制】**

1. 不保留 `enhanced_search` 页面 ID，不为它豁免 `NO_POSITIVE_MATCHER`，不在 `PageMatcher` 增加排除分支，也不限制 method 与 page.id 的对应关系。
2. Search Helper 只放在可参与正常唯一匹配的真实页面中。这样无需把“配置载体”与“页面识别条件”拆开，也不会让空 recognition 的配置意外成为唯一命中或冲突来源。
3. `EXPLICIT_INTENT` / `DEEP_LINK` 可以位于首页、历史页、搜索结果页或其他真实页面；它们只免除“当前页必须有搜索入口/必须是搜索页”的 UI 要求，不免除真实页面配置与匹配要求。
4. 第一版不增加应用级默认 Helper、页面继承、父子覆盖、多配置合并、同页多个同类型实例、自动跨页查找或自动回退。未来确有共享需求时另行评审，不在 E2 预留隐式入口。

### 11.4 M5-C（HelperResolver / MacroBuilder）

- **【已确定设计】** 不重构 `HelperResolver`；不把搜索执行塞入 `HelperResolver`。它仍只做辅助对象提取。
- **【已确定设计】** 不重构 `MacroBuilder`；不把拼音、Intent 搜索、键盘坐标映射塞入 `MacroBuilder`。
- **【源码事实】** 当前有两个旧拒绝点：`MacroTvCommandExecutor.buildSearch()` 在 `targetPackage != null` 时直接交给 MacroBuilder 拒绝，且 `MacroBuilder` 对非空 Search Helper 返回 `SEARCH_HELPER_UNSUPPORTED`。此外，`NotFound` 或 `Matched(definition=null)` 时，`MacroBuilder.buildSearchMedia()` 当前会进入 `genericSearch()`。E2 必须在这两个拒绝点**之前**接入新编排：先观察、匹配并读取当前页 Search；**当前页无 Search Helper 时不得再进入 `genericSearch()`**。`MacroBuilder.genericSearch()` 作为 M5-C 已冻结实现可以保留、不要求删除或重构，但不再作为 Enhanced Search 的缺省/回退路径。
- **【设计判断（第四轮修订）】** 这是 E2 的最小集成改动：`MacroTvCommandExecutor` 复用 `HelperResolver` 的 `Matched(page, definition)`；存在当前页定义则交给 Enhanced Search，`NotFound` 或 `definition=null` 一律返回 `SEARCH_CONFIG_MISSING`。`MacroBuilder` 的通用宏构建能力与既有测试保持不变，但 SearchMedia 路由不调用 `genericSearch()`。
- `MacroBuildContext` 不改；搜索模块只接收当前 `HelperResolveResult.Matched` 中的 page/definition 与同一快照，不接收包级 Search 索引，也不从 `MacroBuildContext` 硬塞新字段。

**【设计判断】E2 建议集成顺序（保证最多一次观察、一次匹配）：**

```text
1. snapshot = pageObserver.observe() 一次（四种 method 都执行）
2. targetPackage = action.targetPackage ?: snapshot.packageName
   - 包名缺失 -> SEARCH_TARGET_PACKAGE_UNRESOLVED
   - action.targetPackage 非空且 != snapshot.packageName -> SEARCH_TARGET_NOT_FOREGROUND
   - 不启动、切换或观察其他应用
3. loadResult = pageConfigLoader.reloadPackage(targetPackage) 一次
   packageConfig = pageConfigLoader.snapshot().packageConfig(targetPackage)
4. resolution = helperResolver.resolve(Search, snapshot, packageConfig, requiresPageSnapshot=true)
   - 内部 PageMatcher.match() 一次，唯一命中当前真实页面
   - 只从 config.page(match.pageId).document.helpers 提取 Search
5. CONFIG_INVALID / UnsupportedConfig / PageMatchFailed -> 明确失败，不回退
6. NotFound（包级配置缺失）或 Matched(page, definition=null)（当前页未配置）：
   - 一律 SEARCH_CONFIG_MISSING
   - 不调用 MacroBuilder.genericSearch()
   - 不读取任何其他页面
   - action.targetPackage 是否为 null 不改变该结果
7. Matched(page, definition!=null)：
   - SearchConfigParser 只类型化该 definition，得到 method 与本页参数；静态结构校验已由 PageConfigValidator 完成
   - GENERAL/VK 点击本页入口；EXPLICIT_INTENT/DEEP_LINK 不需要本页入口，但仍使用本页配置
8. coordinator 执行；执行后不再观察/匹配/构建
```

> 这里不再有 `SearchConfigResolver`、按 page.id 定位 Search、包级 Search 计数、通用搜索回退或“非页面方式免匹配”步骤。`PageMatcher` 的页面冲突与 Search 配置缺失是两个不同结果；不同页面同时声明 Search 本身不是冲突。`targetPackage == null` 不是启用旧通用搜索的条件；`GENERAL` 必须由当前页 `helpers.search.method` 显式声明。`SearchConfigParser` 只做类型化映射，静态结构校验仍由 `PageConfigValidator` 唯一负责（§4.11）。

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

**【已确定设计（第三轮修订）】正常任务串行域与真实并发边界：**

- Enhanced Search 的 Tap、SetText、PressKey 等动作全部经既有 `MacroActionExecutor` 单动作端口逐个发出，并由 `MacroTvCommandExecutor.execute()` 在正常 `CommandDispatcher` worker 协程内同步等待整个搜索序列完成。不得用 `launch`/`async`、另建 worker 或第二队列逃逸该串行域。
- **【源码事实】** `CommandDispatcher.workerLoop()` 等待上一任务执行结束后才取下一任务；`DefaultMacroExecutor` 也逐步等待单动作返回。因此正常语音任务 A 的搜索序列未结束时，正常语音任务 B 不会开始。
- **【源码事实】** `DefaultMacroExecutor`、`AndroidMacroActionExecutor`、`AccessibilityActionBridge`、`SuRootShellGateway` 本身没有跨调用全局锁；直接调用这些端口并不自动获得全设备互斥。
- **不重构 M5-D**：`SearchActionRunner` 只复用同一 `MacroActionExecutor` 与 `MacroExecutionConfigSource`，保持固定顺序、失败即停、全局间隔一次读取、取消透传和 15 秒上游超时，不修改既有宏路径。

**【源码事实】开发按键测试可绕过上述串行域：**

- `TvHttpServer` 的 `/api/v1/dev/key-test` 直接调用 `KeyTestCoordinator`，不创建统一输入事件，也不经过 `InputEventProcessor`/`CommandDispatcher`。
- `KeyTestCoordinator.executionMutex` 只串行化该协调器内的按键测试请求；`AppContainer` 让正常宏链路与 key-test 共用同一个 `MacroActionExecutor`，但二者没有共享锁。
- 因此 key-test 可以在 GENERAL 的 Tap/SetText/PressKey 之间、VK 字符序列之间，或 Root 搜索启动前后插入其他设备动作，导致焦点变化、错误输入、页面离开或 Root 探测交叉。现有架构**不能保证搜索与其他所有设备动作不并发交叉**。
- 该接口默认关闭只是降低开发工具暴露面，不构成开启时的正确性保证。第一版设计只能承诺“正常 CommandDispatcher 任务之间串行”，不得再写成无条件“设备级动作串行”。
- **【已确定设计（第四轮修订）】定性为已知的开发工具并发限制**：第一版接受当前边界；**正常 Dispatcher 任务之间串行，不等于所有设备动作全局互斥**。该限制继续记录在 E1-Q19，不要求本轮修改 M5-D，不新增第二套设备动作队列，不新增共享锁或其他复杂并发架构，也**不作为 E2 开始的前置条件**；不再要求项目负责人就“是否接受该风险”做阻塞性确认。本轮不检查或改造手机伴侣按键测试页面，也不要求移除该功能，只登记其旁路风险。
- E2 只须保留正常任务串行测试与 key-test 旁路风险记录；不得据此宣称所有入口全设备互斥。若未来需要所有入口严格互斥，应另立设计评审（共享 gate 覆盖整个搜索序列与 key-test，而非只锁单动作，并避免多层非重入 Mutex 死锁）；本轮不实施，也不擅自把 gate 塞进 M5-D。

### 11.6 依赖方向

```text
app/AppContainer
  ├─ PageConfigLoader / PageMatcher / HelperResolver（既有）
  ├─ MacroActionExecutor（既有）
  ├─ RootShellGateway（既有）
  ├─ EnhancedSearchCoordinator（新）
  │    ├─ SearchConfigParser（只解析 HelperResolver 返回的当前页 definition）
  │    ├─ SearchKeywordConverter
  │    ├─ GeneralSearchExecutor
  │    ├─ ExplicitIntentSearchExecutor
  │    ├─ DeepLinkSearchExecutor
  │    ├─ VirtualKeyboardSearchExecutor
  │    ├─ SearchActionRunner → MacroActionExecutor
  │    └─ SearchLaunchChannel → App / Root launcher
  └─ MacroTvCommandExecutor（既有，新增 Search 分支编排）
```

- 新模块只依赖既有接口；`MacroTvCommandExecutor` 是明确批准的编排集成点，可依赖 Enhanced Search 端口。底层 `HelperResolver`、`MacroBuilder`、`DefaultMacroExecutor`、`AndroidMacroActionExecutor` 不反向依赖搜索业务，`AppContainer` 负责装配。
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
| `Resources.getDisplayMetrics()`（`service.resources.displayMetrics`） | 1 | **唯一采用**的屏幕尺寸来源；与 Tap 完全一致（§9.3） |
| `Display.getRealMetrics` / `WindowManager.defaultDisplay` | 17 | **不使用**（第二轮修订）：会形成第二套尺寸体系；不因 API 可用就采用 |
| `WindowMetrics`（API 30+） | 30 | **禁止**；超出 minSdk 24，且第一版不引入 |
| `Char.isISOControl()` | Kotlin 标准库 | 可用 |
| `String.lowercaseChar()` / `uppercaseChar()` | Kotlin 标准库 | 可用；不依赖 Android |
| `pinyin4j` 纯 Java | Java 6+ | T1 API 25 可用；无 Android 依赖 |

- **【已确定设计】** 不抬高 `minSdk`；不为搜索引入 API 26+ 接口。
- **【已确定设计（第二轮修订）】** 坐标换算需要显示宽高时，**只使用 `AccessibilityService.resources.displayMetrics`**（与 Tap 同一来源、同一服务实例）；不使用 `Display.getRealMetrics` 形成第二套尺寸体系，不使用 API 30 的 `WindowMetrics`，不做 Insets/状态栏/导航栏补偿。若未来 Tap 更换来源，增强搜索跟随复用，不得出现两套坐标计算标准（§9.3）。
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

**【第二轮修订】T1 验收口径：六个层级必须分开记录，不得合并成“搜索通过”**

| 层级 | 判据 | 谁能判定 | 不得混淆为 |
|---|---|---|---|
| ① 配置加载成功 | Loader 返回 `Loaded`、Validator 无 `PageConfigIssue`；同包多页同类型 Helper 可独立共存，无包级唯一限制 | 单元/JVM 测试 + T1 日志 | 页面识别成功 |
| ② 页面识别成功 | 四种 method 均由 `PageMatcher` 唯一命中真实页面，`HelperResolver` 只读取该页 Search；当前页未配置则明确返回，不跨页 | 单元测试 + T1 日志（快照 + 匹配结果 + pageId） | 搜索动作已执行 |
| ③ 拼音转换正确 | `SearchKeywordConverter` 输出与词表一致（如 `西游记 → XYJ / xiyouji`） | 单元测试 | 应用能搜到结果 |
| ④ Tap/SetText/按键动作成功 | 底层动作返回“已执行”（手势回调完成 / `ACTION_SET_TEXT` 被接受 / 按键注入退出码 0） | 单元测试 + T1 日志 | 输入框已显示预期文本 |
| ⑤ Intent/Deep Link 启动请求被接受 | `startActivity` 未抛异常，或 `am start` 退出码 0 且输出无失败特征 | 单元测试 + T1 日志 | 已进入搜索页 |
| ⑥ 应用实际显示搜索结果 | 人工在 T1 屏幕上看到结果列表/目标影片 | **只能人工观察**，作为验收证据记录在阶段报告 | **Enhanced Search 自动成功判定** |

规则：

- ⑥ **只能作为人工真机观察证据**，不得写成执行器自动判定，也不得接入生产逻辑（§10.3）。
- ①②③④⑤ 可以自动化或半自动记录，但每一层单独成立；**前一层通过不能推出后一层通过**。
- 报告中出现“搜索通过”必须同时写清是哪几层通过；⑤ 通过而 ⑥ 未知时，只能写“启动请求被接受，结果未验证”。

### 13.2 单元测试计划

**配置与校验**

> **校验职责（第四轮修订）**：以下用例中，凡涉及 Schema 结构、类型、枚举、不适用字段与静态长度的断言，均由 `PageConfigValidator` 负责；页面级结构、选源与路由断言由对应模块（Loader/PageMatcher/HelperResolver/`MacroTvCommandExecutor`）负责。`SearchConfigParser` 的测试只验证“已通过 Validator 的当前页 AST → 类型化模型”及必要的防御性检查，不重复实现第二套完整 Schema Validator（§4.11）。

1. 四种 method 的最小合法 Search Helper 均可在真实页面通过；不再校验 method 与特殊 page.id 的绑定。
2. 缺失 `method`、非法 `method`、`ROOT` 作为 method → 拒绝。
3. 缺失 `queryFormat` → 默认 ORIGINAL；非法值 → 拒绝。
4. GENERAL 缺 `entry` → 拒绝；entry 非 object/非 number/越界/NaN/Infinity → 拒绝。
5. VK 缺 `entry`/`keyboardProfile` → 拒绝；profile ID 非法 → 拒绝。
6. EXPLICIT_INTENT 缺 `intent`/`component` → 拒绝；component 不以目标包开头 → 拒绝；component 含 `/`、空白、控制字符 → 拒绝。
7. extras 非数组、超 16、项非对象、key 非法/重复、type 非法、value 非字符串 → 拒绝。
8. 非 string extra 含 `{keyword}` → 拒绝；extras 无任何含 `{keyword}` 的 string → 拒绝。
9. int/long 越界、小数、科学计数法、空白 → 转换失败；boolean `True`/`1` → 失败；float `NaN`/`Infinity` → 失败。
10. DeepLink 缺 `{keyword}`/无 scheme/模板超 2048/空白/控制字符 → 拒绝；`packageName` 非法 → 拒绝；省略时解析为 `targetPackage`，显式值不等于 `targetPackage` → 加载期拒绝且运行时不启动。
11. 未知字段在各层拒绝；重复键由 StrictJsonParser 拒绝；`schemaVersion` 非整数 1 拒绝。
12. **不适用字段严格拒绝**：GENERAL 配置出现 `execution`/`intent`/`deepLink`/`keyboardProfile` 任一 → 拒绝；VK 出现 `execution`/`intent`/`deepLink` → 拒绝；EXPLICIT_INTENT 出现 `entry`/`submit`/`deepLink`/`keyboardProfile` → 拒绝；DEEP_LINK 出现 `entry`/`submit`/`intent`/`keyboardProfile` → 拒绝。
13. **同应用多页面同类型 Search 可同时加载**：`home.json=GENERAL`、`history.json=EXPLICIT_INTENT`、`search_results.json=VIRTUAL_KEYBOARD`；真实 JSON 经 StrictJsonParser/Validator/Loader 后三页均存在，Validator 不报跨页重复，三份配置字段与 method 各自独立。
14. **当前页只读取自己的配置**：分别模拟唯一命中 home/history/search_results，断言每次 `HelperResolver` 只返回该页 Search；`SearchConfigParser` 只接收该 definition，不能从 PackagePageConfig 另找配置。
15. **禁止跨页面回退**：home 有 GENERAL、history 不声明 Search；命中 history 时 `HelperResolver` 可返回 `Matched(history, null)`，但 SearchMedia 必须返回 `SEARCH_CONFIG_MISSING`；不得返回 home 配置、不得扫描包内唯一 Search、不得自动继承、合并或调用 `genericSearch`。
16. **同一页面重复声明**：原始 JSON 中同页重复 `helpers.search` 或重复 target 名 → `JSON_DUPLICATE_KEY`；不采用后值覆盖前值。不同页面同名 Helper 不属于该错误。
17. **覆盖仍按页整文件替换**：用户 Search 配置覆盖默认同页时，不继承默认页字段；其他 page.id 的默认/用户 Search 不参与合并；损坏用户页不回退默认且整包不发布新副本。
18. **Extra/URI/Root 长度统一**：Extra 模板 1～256（0/257 拒绝）、string 最终值 1～512（513 拒绝）、URI 模板 ≤2048、最终 URI/Root `-d` 参数 ≤4096、任一最终 argv 参数 ≤4096 且满足字段更严上限、引用拼接后命令总长 ≤16384；超限不截断、不调用 gateway。
19. **无 Search Helper 不再回退通用搜索**：包级 `CONFIG_MISSING` 或当前页 `Matched(definition=null)` 时，SearchMedia 返回 `SEARCH_CONFIG_MISSING`；`targetPackage` 为空或非空结果相同；配置无效仍失败且不回退，`MacroBuilder.genericSearch()` 不被调用。

**页面/路由**

20. GENERAL：快照包名 = 目标包，唯一命中 home 且 home 有 GENERAL → 只按 home 配置执行。
21. 显式 targetPackage ≠ 当前快照包名：四种 method 均 `SEARCH_TARGET_NOT_FOREGROUND`，不点击、不启动、不加载其他应用配置。
22. 页面零命中/多页冲突/快照不可用/配置包名不一致 → 对应失败；不得把它解释为“当前页未配置”或改走包级默认。
23. 唯一命中 history 但 history 无 Search、home 有 Search → 当前页未配置；无论 `targetPackage=null` 还是非空，SearchMedia 均返回 `SEARCH_CONFIG_MISSING`，绝不读取 home Search，也不调用 `genericSearch`。
24. EXPLICIT_INTENT/DEEP_LINK：当前页不是搜索页且没有搜索入口，但唯一命中含相应配置的真实页面 → 可执行；断言配置选择仍发生一次观察和一次 PageMatcher。
25. EXPLICIT_INTENT/DEEP_LINK：targetPackage 非空且等于当前页面包名 → 使用当前命中页配置；targetPackage 非空但当前为其他应用 → 失败，不允许“免匹配启动”。
26. EXPLICIT_INTENT/DEEP_LINK：targetPackage 为空，当前快照可用 → 使用当前包与当前命中页配置；同包其他页 Search 不参与。
27. 任一 method 无 targetPackage 且快照包名不可用 → `SEARCH_TARGET_PACKAGE_UNRESOLVED`；快照 unstable/recognitionError → 对应页面快照错误。
28. 当前页无 Search Helper：`targetPackage` 为空或非空均 → `SEARCH_CONFIG_MISSING`，不搜索其他页或其他应用，不启用旧通用搜索路径。
29. 配置存在但无效 → 失败，不回退通用；同包一页非法时按 Loader 整包原子失败语义处理，不挑选其他合法页执行。
30. 专用方式执行失败 → 失败，不回退通用/其他 method/其他通道/其他页面配置。

**关键词**

31. ORIGINAL 原样（含大小写/标点/空格），不 trim。
32. PINYIN_FULL/PINYIN_INITIALS 的 6.3 示例逐项断言。
33. 多音字与 M4 `syllables` 首读音一致；`ü → v`。
34. 非汉字保留；控制字符拒绝；空/空白拒绝；超长拒绝。
35. VK 转换后 >32 拒绝，零点击。
36. 转换失败不自动改用 ORIGINAL。

**GENERAL / VK 动作序列**

37. GENERAL compose：entry Tap → SetText；submit=false 无提交键；**submit=true 末尾 `PressKey(DPAD_CENTER)`（断言不是 ENTER）**。
38. 任一步失败停止，后续不执行；不重试。
39. 动作间使用全局间隔；执行开始只读取一次配置；**动作经既有 `MacroActionExecutor` 端口在任务协程内串行发出（断言无第二动作通道）**。
40. VK 预检：缺键 → 零动作；缺 submitButton + submit=true → 零动作；profile 包名不匹配 → 零动作。
41. VK compose：entry → switch（若配置）→ switchWait → 逐字符 → submit（若配置）；顺序/坐标正确。
42. VK 大小写回退：keys 有 `a` 时 `A` 可找到；有 `A` 时 `a` 可找到；两者都有时精确优先。
43. VK 缺键字符下标正确；`*`/空格/中文标点按缺键失败（v1）。
44. VK 点击失败停止，`partialInputPossible=true`；不重试、不退格。
45. 取消在等待/点击中透传；不把取消报成成功。
46. 动作数上限（40）超限失败，不部分执行。
47. 成功 details 固定 `goalVerified=false`、`searchResultVerified=false`。

**Intent / DeepLink / Root**

48. APP 显式 Intent：ComponentName、Extras 类型/值、NEW_TASK、setPackage 行为断言（fake context）。
49. DeepLink：`{keyword}` 全部替换；中文/空格/`&`/`=`/`?`/`#` 编码断言；不二次编码；最终 URI scheme 与长度（≤4096）。
50. APP 失败异常映射：ActivityNotFound/Security/其他 → 明确码；不调用 Root。
51. Root argv 精确断言（component/extras/uri/package）；无 JSON 选项/任意命令。
52. Root 失败映射：su 不存在/拒绝/未知、am 不存在、runcon 拒绝、AVC、超时、非 0、无退出码标记、输出 Error/Exception。
53. **Root 可用性检查链复用既有接口**：断言 `checkAvailability()` → `hasCommand("am")` → 域探测 `execute(["runcon","u:r:shell:s0","id"])` 的调用顺序与各失败映射；探测输出无 uid=0 或域不符 → 明确失败。
54. **Root 单参数与命令总长**：URI/其他任一 argv 元素 >4096、string Extra 最终值 >512，或字段合法但引用拼接后总长 >16384 → 执行前失败，gateway 未被调用；URI 替换后 >4096 同理。边界内外分别验证，不截断。
55. Root 输出 Warning（top-most）→ 启动请求接受。
56. 注入用例：关键词含 `"; rm -rf /"`、`$(reboot)`、反引号、换行、单双引号、`--ez`、`;`、`|`、`&&`；断言 gateway 命令只有固定 `am start` 与一个退出码标记，argv 中关键词仍是单元素 value。
57. 通道固定：APP 失败不尝试 ROOT；ROOT 失败不尝试 APP；EXPLICIT 失败不尝试 DEEP_LINK。
58. 现有 Root 按键、音量、Back/Home 回归测试保持通过（E2 全量）。

**日志**

59. 必记字段存在：package/method/format/original/converted/step/duration/result。
60. 不打印 Token/Authorization/Cookie/配对 Token/Root 凭据/完整 ASR 文本。
61. 控制字符/换行被清洗，不产生日志注入。
62. 失败 details 不包含完整 URI/Extra 值集合。

**【第二轮修订】新增用例（继续编号）**

63. **坐标尺寸来源唯一（§9.3）**：假 `SearchDisplayMetricsProvider` 返回 1280×720 与 1920×1080 两组尺寸，断言同一归一化坐标换算结果分别落在 `[0,width-1]`/`[0,height-1]`、`1.0` 被裁剪为 `dimension-1`；断言换算未读取 `referenceWidth/Height`、未调用 `Display.getRealMetrics`（以假实现断言调用次数为 0）。
64. **尺寸不可用**：provider 返回 `null`（无障碍服务未连接/数值不可用）→ `SEARCH_DISPLAY_METRICS_UNAVAILABLE`，零动作，不回退 1920×1080 默认值。
65. **键盘档案不接受 T9 语义（§9.2/§5.5.1）**：`keys` 键名为多字符（如 `"abc"`）、符号（`"*"`）、空格 → `SEARCH_KEYBOARD_PROFILE_INVALID`；档案出现 `t9MultiTapMs`/`candidateBar` 等字段 → 未知字段拒绝；档案合法但字符缺键 → 零动作（与用例 40 同一判据，此处校验 Schema 侧）。
66. **暂定上限的边界取值（§5.1）**：VK 32 字符 + 入口 + 切换 + 提交 = 35 动作 → 可构建（≤40）；33 字符 → `SEARCH_KEYWORD_TOO_LONG` 零点击；GENERAL 128/129、Extras 16/17、动作 40/41、Extra 模板 256/257、最终值 512/513 分别在边界内外给出预期结果（**断言的是当前暂定值，不是“永远正确”**）。
67. **常量防漂移**：把 `64/128/32/40/16/256/512/2048/4096/16384/5000` 集中为单一常量来源，用例断言其与 §5.1 表格值一致，防止代码与文档各写一套。

**【第三轮新增】其他辅助对象与串行边界的结构测试**

68. **Targets 页面级集合结构**：Targets 子 Schema 注册后，在同包 home/history/search_results 分别声明各自的 `helpers.targets` 集合，断言可同时加载、无跨页重复错误；**同一页集合内可同时声明多个不同原始目标名**（不超过现有上限 100），命中页只按当前页原始目标名精确、区分大小写解析；避免把“每页每类 Helper 最多一个”误读为“每页只能有一个 target”。该用例在 Targets 子 Schema 实施阶段执行，不在 E2 提前注册生产 Schema。
69. **Player 页面级结构**：Player 子 Schema 注册后，同包不同页面分别声明 player，断言配置独立、当前页只读自己的 player、命中页缺失时不借用其他页。该用例在 Player 子 Schema 实施阶段执行。
70. **Numbering 页面级结构**：M5-F/M5-G 注册 numbering 子 Schema 时，同包不同页面分别声明 numbering，Validator/Loader 不得施加应用级唯一限制；当前页缺失时明确未配置，不扫描或合并其他页。不得为本次 E1/E2 提前新增 `HelperReference.Numbering` 生产分支。
71. **四类 Helper 同页重复与跨页缺失矩阵**：对 search/targets/player/numbering 分别验证“同页重复拒绝、不同页同类允许、当前页缺失不跨页回退”；各业务用例只在对应子 Schema 已注册后运行，未注册阶段继续断言 `HELPER_SCHEMA_UNAVAILABLE`，不得手工 AST 冒充真实配置链成功。
72. **正常任务串行与 key-test 旁路（已知限制）**：两个正常 SearchMedia 任务经同一 Dispatcher 时 `maxActiveExecutions=1`；另以受控并发测试证明 key-test 不进入该 Dispatcher、只受自身 Mutex 约束，并记录它可插入搜索步骤之间的风险。该风险是第一版接受的开发工具并发限制，**不作为 E2 阻塞条件**；测试的目标是记录边界，不要求新增共享 gate。仍不得断言“全设备无并发交叉”。

**【第四轮新增】回退与校验职责**

73. **SearchConfigParser 职责边界**：对由 `PageConfigValidator` 校验通过的当前页 Search AST，Parser 输出类型化配置；断言它不执行页面匹配、不扫描其他页面、不做应用级配置定位；对未通过 Validator 的非法结构，Parser 不承担第二套完整 Schema 校验，只允许必要的防御性失败。
74. **无 Search Helper 不调用旧通用路径**：在 `targetPackage == null` 与 `targetPackage != null` 两种情况下，当前页唯一命中但无 `helpers.search` → `SEARCH_CONFIG_MISSING`；以假通用构建器/假 `MacroBuilder` 断言 `genericSearch` 未被调用（0 次）。
75. **Targets 集合与目标数量**：同一页 `helpers.targets` 一个集合内可同时声明多个不同原始目标名（不超过 100），断言均被当前页解析；同页重复目标键 → `JSON_DUPLICATE_KEY`；不同页各自 targets 集合互不影响。

> §13.2 全部为后续 E2+ 测试计划，**本轮未新增测试代码、未运行任何用例**。其中 68～71 按各自 Helper 子 Schema 所属阶段执行，不能为了提前打勾而扩大 E2 范围；73～75 为第四轮修订补充的边界用例，E2 只在对应能力范围内执行。

### 13.3 T1 真机验证计划（E2 起）

**E2：Schema + GENERAL + EXPLICIT_INTENT + DEEP_LINK（建议）**

1. 安装 debug APK，启用无障碍；确认 `AccessibilityService` 已连接。
2. 用合成测试包/真实应用验证 GENERAL：页面唯一命中、Tap entry、SetText、submit=false/true（true 时验证 `DPAD_CENTER` 提交）。
3. 验证 EXPLICIT_INTENT APP：**央视频 `com.newtv.cboxtv.plugin.search.SearchActivity` 已知 Extra `search_key`（T1 实测记录见 §2.8），但普通 APP Context `startActivity()` 能否启动该组件尚未验证**——E2 以其为首选真实对象实测；确认启动请求接受；**人工观察**是否进入搜索页；不把观察写成自动成功。
4. 验证 EXPLICIT_INTENT ROOT：从当前唯一命中页的 JSON Search 配置出发，经**完整生产 App 内链路** `Loader/PageMatcher/HelperResolver → Enhanced Search → RootSearchIntentLauncher → 既有 SuRootShellGateway（su -c）` 实测 `am start`；与已实测的 `adb shell su 0 runcon ...` 命令对照等价性（§8.1 待验证项）；确认 uid=0/域、退出码、输出；不改 SELinux。可用央视频 SearchActivity 作为真实对象。配置驱动 Intent 是否成功是独立待验证项，不得用 ADB 手工实验替代。
5. 验证 DEEP_LINK：`ACTION_VIEW` + package；确认 URI 编码；启动失败/无处理应用的错误。
6. 验证失败与隔离路径：无配置、配置无效、真实页面多匹配冲突、当前页未配置但其他页有 Search（禁止跨页；`targetPackage` 为空或非空均返回 `SEARCH_CONFIG_MISSING`）、目标包非前台、组件不存在、未导出、Extra 类型不支持、Deep Link 显式包名不等于 targetPackage；同时验证同包多页同类型 Search 可以共存且互不误用。
7. **【第二轮修订】暂定安全值实测登记（§5.1）**：记录 GENERAL 全链路实际耗时（配置加载 + 页面观察 + 匹配 + Tap + SetText + 提交）、Root 检查链各步耗时（首次授权/缓存命中两种情形）、真实 Extra 命令长度、真实 URI 长度；填入阶段报告的“暂定值实测对照表”，**只记录数据，不在本轮改上限**。
8. **【第二轮修订】六级验收口径（§13.1）**：本阶段逐项记录“配置加载成功 / 页面识别成功 / 拼音（或原文）关键词就绪 / 动作执行成功 / 启动请求被接受 / 人工观察到结果”分别是哪一级通过；不得合并为一句“搜索通过”。
9. 记录：任务 JSON、日志、页面快照/截图、Root 输出；证据归档 `docs/evidence/m5-e/`（E2 新建时）。
10. 全量 `:tv:testDebugUnitTest`、`:tv:assembleDebug`、`:tv:lintDebug`；`:mobile` 未改则不运行并说明。

**E4：VIRTUAL_KEYBOARD（第一版：直接字符键盘，不是 T9）**

1. 在 T1 上采集键盘档案：入口/切换/字符/提交坐标；记录分辨率与采集证据；**不得根据截图或示意图估算坐标**（§9.8）。
2. 用单字符测试逐个按键，确认点击命中；再测多字符顺序与全局间隔。
3. 验证 `switchWaitMs` 覆盖全局间隔：切换后立即输入是否丢键；不同取值对比。
4. 验证缺键预检零点击、点击失败停止、取消/超时部分输入标记。
5. **【第二轮修订】32 字符时序实测（§5.1/§9.4）**：记录单次 Tap 实际耗时、`switchWaitMs` 取值、32 字符总耗时、整体任务是否在 15000ms 内完成、失败发生在第几个字符与失败码；**若超时不足，先记录数据再评审最小调整方案，不提前加动态超时机制**。
6. **【第二轮修订】大小写行为实测（§9.5 第 9 条）**：用只有小写键的档案输入 `XYJ`，观察应用输入框实际显示与搜索结果是否命中；记录结论，不修改执行器去“纠正”大小写。
7. **【第二轮修订】非 T9 应用结论**：若某应用只有 T9/无直接字符键盘，记录“第一版暂不支持”的判定依据（页面截图 + 键盘形态说明），**不临时增加 T9 逻辑**。
8. 用真实应用（银河奇异果优先，占位包名口径见 §4.10）验证“输入动作完成”与“结果页出现”分开记录；不把结果页出现写成执行器自动验证。
9. **【第二轮修订】坐标偏移记录**：若点击命中偏差，记录页面、归一化坐标、换算像素、期望命中与实际命中；**不私自加 offset 公式或第二套尺寸来源**。
10. 证据：键盘截图、坐标表、每次点击日志、结果页人工记录。

**E6/E7：业务验收**

- 按 [M5-E_Plan.md](M5-E_Plan.md) 的 E6/E7 流程执行；Enhanced Search 只负责搜索段，选片/选集/播放属 Targets/Player。
- 真实应用配置必须逐项 T1 采集；未采集的坐标/Activity/Extra 标 TODO，不得填入猜测值。
- 验收区分：搜索动作执行完成、人工观察到结果页、目标影片正确、播放状态正确（§13.1 六级口径 + 业务两级）。
- **【第二轮修订】银河奇异果包名占位提醒**：本阶段配置中的银河奇异果包名使用临时占位 `com.qiyi.video`（§4.10）；进入 E6 真机配置前，必须由项目负责人确认并替换为最终包名，替换后再采集 Activity/Extra/坐标。**央视频保持真实名称**（`com.newtv.cboxtv` / `com.newtv.cboxtv.plugin.search.SearchActivity` / `search_key`），不得被占位替换波及。
- **【第二轮修订】VK 非 T9 前提**：E6 若发现银河奇异果搜索键盘为 T9，则按 §5.5.1 记录“第一版暂不支持虚拟键盘输入”，并回到该页已显式声明的搜索方式选择（Intent/DeepLink/GENERAL），**不在 E6 临时增加 T9 能力**。

### 13.4 E1 本轮验证

- **【已执行（第四轮）】** 阅读现有项目文档、Schema/示例配置与相关源码；逐项核对 `PageConfigValidator`、`PageConfigLoader/PageConfigSnapshot/PageConfigStorage`、`PageMatcher`、`HelperResolver`、`MacroBuilder/MacroTvCommandExecutor`、Root gateway、`KeyTestCoordinator` 与 Tap 坐标来源；重点复核 `HelperResolver` 的配置缺失/页面命中/无 Helper 返回、`MacroTvCommandExecutor` 的 SearchMedia 调用链、`MacroBuilder.genericSearch()` 现状、`PageConfigDocument.helpers` 与 Targets 结构、Loader 整文件选源、`CommandDispatcher` 串行机制与 key-test 旁路；完成五项修订与全文交叉搜索。
- **【未执行】** 未运行 Gradle 构建、单元测试、lint；未连接 T1；未修改生产代码、测试代码或配置实现；§13.2 新增页面级测试均未执行。
- 因此本轮只能声称文档与静态源码核对完成，不能声称任何 E2+ 行为通过测试或真机验证；历史央视频记录仍按“项目负责人提供、开发助手未复现”标注。

---

## 14. E2～E7 阶段实施边界

> 以下为 E1 设计建议，具体任务书由项目负责人确认；E1 不实施任何一条。

| 阶段 | 范围 | 明确不做 | 前置/验收 |
|---|---|---|---|
| E2 | ① Schema v1 注册 `helpers.search` 子 Schema 与**单页**严格校验（含不适用字段严格拒绝、Deep Link 包名一致性；`PageConfigValidator` 是结构校验唯一权威入口）；② 复用既有 `HelperResolver` 当前页解析，新增只做类型化映射的 `SearchConfigParser`/`EnhancedSearchCoordinator` 骨架；③ `GENERAL`（DPAD_CENTER、Tap 同源 displayMetrics）；④ `EXPLICIT_INTENT` APP/ROOT；⑤ `DEEP_LINK` APP/ROOT（可经任务书拆分后移）；⑥ 在 `MacroTvCommandExecutor` 旧拒绝点前接入，所有 method 共用一次观察/一次匹配；**当前页无 Search Helper（含 `NotFound` 与 `Matched(definition=null)`）一律 `SEARCH_CONFIG_MISSING`，不调用 `MacroBuilder.genericSearch()` 回退，`targetPackage == null` 不例外**；⑦ 搜索序列位于正常 Dispatcher 串行域；⑧ 多页面同类型 Search、当前页隔离、禁止跨页回退、无 Helper 不调用旧通用路径等 JVM 测试；⑨ T1 验证完整配置驱动 Intent、生产 `su -c` 与 `su 0 runcon` 等价性、央视频 APP 通道 | 不做 VK；不新增拼音库；不改 M4/M5-A/B/C/D 语义；**不做特殊页、包级 Search 唯一性或跨页定位器**；不做结果识别/选片/播放；不做正式多应用资产；不擅自改造 key-test 或 M5-D；key-test 旁路保留为已知开发工具限制，不作为 E2 阻塞条件 | 依赖 M5-D；第四轮五项修订文本经项目负责人批准；`:tv` 全量回归；T1 Intent/DeepLink 证据 |
| E3 | ① `SearchKeywordConverter`；② ORIGINAL/PINYIN_INITIALS/PINYIN_FULL；③ 复用 `PinyinMatcher.syllables`；④ 长度/控制字符/转换失败；⑤ 与 E2/GENERAL/Intent/DeepLink 集成；⑥ 测试词表 | 不引入第二套拼音库；不改 `PinyinMatcher` 现有行为；不做多音字消歧/候选/纠错；不做 VK 键位 | E2 配置模型稳定；M4 `PinyinMatcherTest` 全量通过；新增转换测试 |
| E4 | ① 键盘档案 Store/Validator（直接字符键，非 T9）；② 默认 assets + 用户 filesDir 覆盖；③ 坐标换算（**复用 Tap 的 `resources.displayMetrics` 与 E2 引入的薄 `SearchDisplayMetricsProvider`**）；④ `VIRTUAL_KEYBOARD` 预检/逐字符 Tap/提交；⑤ `switchWaitMs`；⑥ JVM 测试；⑦ **T1 实测 32 字符时序与大小写行为** | 不做 T9 多击/候选/预测（**第一版不是 T9 方案**）；不做删除/清空/空格/标点键；不做键盘采集工具/Skill；不做自动布局识别/OCR；不做输入后验证；不做多档案回退；**不新增第二套屏幕尺寸来源、不加 Insets 补偿** | E2/E3 完成；T1 键盘坐标实采；缺键/失败/取消测试；32 字符时序数据；`:tv` 全量 |
| E5 | ① 正式 Search 资产组织与校验；② 应用专用 Targets/Player 配置接入（按 M5-E 计划）；③ 资产加载/覆盖/诊断；④ 单应用配置评审 | 不把应用规则写进 Kotlin；不引入脚本/循环/优先级；不做结果识别自动判定 | E2/E4 稳定；Schema/Validator 评审；T1 配置采集 |
| E6 | 银河奇异果完整业务流程：启动 → 识别 → 搜索 → 结果 → 选片 → 详情 → 选集 → 播放 → 实际播放验证（**进入前把占位包名 `com.qiyi.video` 替换为项目负责人确认的最终包名**） | 不修改通用引擎迎合单应用；不把 EXECUTED 当业务成功；不做 OCR；**若搜索键盘为 T9，记录“第一版暂不支持”而不是临时加 T9** | E5 + M5-G（编号选择）；T1 真实证据；包名已替换 |
| E7 | 央视频搜索验证与跨应用复用；M5-E 最终验收 | 不强制央视选片/播放完整流程；不为央视改通用执行器；不做未证实能力宣称 | E6；T1 真实证据；架构/质量验收 |

补充边界：

- E2 的 `DEEP_LINK` 可独立评审后并入；若任务书按 `M5-E_Plan.md` 只做 Intent/Activity，则 DeepLink 后移，但 Search Schema 字段仍保留（未实现字段必须被明确拒绝或标记未支持，不能静默忽略后声称支持）。
- E4 只支持直接字符键，不支持 T9 多击；`M5-E_Plan.md` 中 T9/QWERTY 是候选调查方向，E1 已收敛为 `VIRTUAL_KEYBOARD`（**第一版即“直接字符键盘”，不是 T9**，§5.5.1）。
- **【第二轮修订】E2～E7 每个阶段都要登记暂定安全值的实测数据**（耗时、长度、动作数），只记录不擅自改值；调整需单独评审并回写 §5.1 与 `PROJECT_STATUS.md`。
- **【第二轮修订】银河奇异果占位包名 `com.qiyi.video` 的替换责任在项目负责人**：开发助手不得自行猜测最终包名，也不得把占位值写成“已确认”；央视频真实包名与 M4 注册表事实不得被占位统一波及（§4.10）。
- E5 才引入正式应用资产；E1/E2/E3/E4 的测试配置只放 `src/test/resources`，不得打包进 APK。
- E6/E7 的搜索结果识别、选片、选集、播放验证属于后续业务模块，不是 Enhanced Search 执行器职责；不得把人工验收写成执行器自动成功。

---

## 15. 尚未确认的问题与源码冲突

以下问题不影响 E1 文档成立，但会影响 E2+ 实施；必须先报告/确认，不得擅自改代码或改变已确定决策。

| 编号 | 问题 | 影响 | 当前处置 |
|---|---|---|---|
| E1-Q1 | 仓库没有 E0 应用搜索能力调查报告；**银河奇异果**的真实搜索 Activity、Extra、Deep Link、键盘布局未归档（央视频已有 §2.8 实测记录） | 银河奇异果无法写正式应用 Search 资产 | 本文只用合成示例（央视频记录除外）；E6/E7 前补银河奇异果 T1 调查与证据；开发占位包名按 §4.10 使用 `com.qiyi.video`（非确认值） |
| ~~E1-Q2~~ | ~~任务描述中的 `com.newtv.cboxtv.plugin.search.SearchActivity` 未在源码/证据中验证~~ **已于 2026-12-01 修订轮解决**：该组件已经 T1 实测（§2.8）——启动通过、Extra `search_key` 实测、`XYJ`/`xiyouji` 均搜索到《西游记》（人工观察）；**普通 APP `startActivity()`、生产 `su -c` 完整调用链与配置驱动 Intent 执行仍待 E2 实测** | 正式资产可引用该组件；APP 通道与生产 Root 通道待验证 | 按已验证事实登记；E2 实测 APP 通道与生产 gateway 路径 |
| E1-Q3 | 当前生产 Root 路径是 `su -c "<quoted argv>"`，实测命令是 `adb shell su 0 runcon ... am start`；两者是否**等价**未验证（生产路径未实测 `am start`） | Root Intent 通道能否在生产 App 内工作 | E2 复用现有 gateway，在 T1 经生产 App 内链路对 `am start` 实测（可用央视频 SearchActivity）；差异先报告，不改现有 Root |
| E1-Q4 | Android 7.1 `am` 对 `--el`（long）、`--ef`（float）的支持未实测 | long/float Extra 可能不可用 | E2 T1 验证；不支持则明确拒绝，不降级成 string |
| E1-Q5 | GENERAL 点击 `entry` 后焦点/页面加载是否在全局间隔内就绪未验证；`DPAD_CENTER` 提交在真实应用搜索框上的效果未验证 | 可能 SetText 失败、输入到错误控件或提交无响应 | T1 采集入口并验证；E1 不新增等待字段 |
| E1-Q6 | 虚拟键盘 `switchKey` 是否存在、键盘切换动画时长、提交按钮行为未采集 | VK 可能不可用或需更长等待 | E4 T1 采集；档案未实测不得作为正式资产 |
| E1-Q7 | 第一版 `keys` 只支持单字符 ASCII 字母/数字；空格/标点/中文 IME 候选未支持 | 含空格/标点的关键词在 VK 下失败 | 明确失败 `SEARCH_KEYBOARD_KEY_MISSING`；后续评审再扩展 |
| ~~E1-Q8~~ | ~~同包唯一 Search Helper + `enhanced_search` 特殊载体~~ **已于第三轮正式取消**：项目负责人确认统一页面级辅助对象原则，同包不同页面可分别声明同类型 Helper，当前页只读自己的 helpers（§4.1） | 旧 E2 若按第一/二轮编码会产生错误包级限制与虚拟页风险 | E2 只能按第三轮实施；不得新增包级 Search 校验、特殊页或跨页定位器 |
| E1-Q9 | 键盘档案逻辑根目录 `键盘/` 与独立 Store 尚未进入现有 Schema/目录规范 | E4 实施路径未定 | E2/E4 评审确认；确认前不创建正式目录 |
| E1-Q10 | `SearchActionRunner` 与 `DefaultMacroExecutor` 的调度职责有少量重叠 | 可能出现两套间隔实现漂移 | E2 复用同一 `MacroExecutionConfigSource` 和 `MacroActionExecutor`；不修改既有 executor；补一致性测试 |
| E1-Q11 | 当前 `PageSnapshot.activity` 恒 null；真实应用页面可能只能靠文字/节点区分 | 搜索页识别稳定性未知 | 配置不强制 Activity；T1 采集文字/节点；仍无解则记录缺口，不伪造 Activity |
| E1-Q12 | M4 `AppRegistry` 不含 `com.gitvdemo.video`；其 `com.qiyi.video` 条目显示名为“爱奇艺”（源码事实）。银河奇异果开发占位包名按项目负责人决定写作 `com.qiyi.video`（§4.10），因此**“银河奇异果”这个应用名在 M4 仍没有对应的已验证包名映射** | E6 显式“银河奇异果搜索”可能得到错误 targetPackage（解析到“爱奇艺”条目） | E6 可用当前前台应用路径；不改 M4；占位包名由项目负责人替换为最终值后再评估是否另立 M4 注册表任务 |
| E1-Q13 | 关键词与参数长度上限（query ≤64、VK 转换后 ≤32、Intent/DeepLink 转换后 ≤128、Extra 模板 ≤256/替换后 ≤512、URI 模板 ≤2048/最终 ≤4096、Root 命令总长 ≤16384）均为**【第一版暂定安全值，待真机验证】**，是否足够未真机验证 | 长片名/长 Extra 可能被拒 | E2/E4 T1 校准；先安全失败，不截断执行；调整前先记录实测数据（§5.1） |
| ~~E1-Q14~~ | ~~DeepLink 省略 `packageName` 时的包限定~~ **第三轮已确定**：省略使用 `targetPackage`；显式填写必须等于 `targetPackage`；第一版禁止借 Search 跨应用启动 | 不一致配置若被放行可能启动错误应用 | Validator 加载期拒绝，运行时再次防御性校验；若未来确需跨包/不限定，另立 Schema 评审 |
| E1-Q15 | 失败日志可能包含搜索词；隐私保留策略未定 | 用户内容进入 Logcat | 仅本地诊断、限长、不长期保存；发布前按隐私要求审查 |
| E1-Q16 | Root 可用性检查链（授权 3s + 命令 3s + 域探测 3s + 命令 5s）最坏串行 ≈14s，接近 Dispatcher 15s 整体上限 | 首次搜索可能因检查链占用过多预算 | E2 以 T1 实测校准检查链耗时与缓存策略（探测通过后缓存，后续搜索不再重复探测）；必要时在 E2 任务书内调整单项检查超时，不延长整体超时；**先记录数据再评审，不提前加动态超时** |
| E1-Q17 | **VK 32 字符时序**：入口 + 切换 + `switchWaitMs`（最高 5000ms）+ 32 字符（默认间隔 300ms 时 ≈9.6s）+ 提交，可能逼近或超过 15000ms 预算 | 长关键词可能在输入途中被整体超时打断，产生部分输入 | E4 实测记录单次 Tap 耗时、切换等待、32 字符总耗时、失败字符位置与失败码；**先记录再评审最小调整方案**（如按实测下调 VK 上限或在任务书内调整 `switchWaitMs`），不增加动态超时机制（§5.1/§9.4） |
| E1-Q18 | 银河奇异果占位包名 `com.qiyi.video` 是临时值（§4.10），最终包名由项目负责人手动替换 | 未替换就写正式资产会把配置挂到错误包 | E5/E6 前由项目负责人替换并确认；开发助手不得自行猜测；替换后需同步目录名、档案 `packageName`、`intent.component`、`deepLink.packageName` |
| E1-Q19 | key-test 绕过正常 Dispatcher，只有自身 Mutex；与正常搜索共用 `MacroActionExecutor` 但无共享锁 | 开发按键可与搜索步骤交叉，当前不能保证全设备动作不并发 | **第四轮定性为已知的开发工具并发限制**：第一版接受“仅正常任务串行 + 开发工具风险”，**不作为 E2 开始的前置条件**；本轮不修改 M5-D，不新增第二套设备动作队列，也不新增共享锁或其他复杂并发架构，也不再要求项目负责人作阻塞性确认；本轮不检查或改造手机伴侣按键测试页面，也不要求移除该功能。仍保留准确边界：正常 Dispatcher 任务之间串行 ≠ 所有设备动作全局互斥 |

### 15.1 与既有文档的差异说明

- `M5_Architecture.md` §4.6 的 `queryFormat: "pinyinInitials"`、`submitKey: "ENTER"` 是早期示意；E1 冻结为 `queryFormat: "PINYIN_INITIALS"` 与 `submit: boolean`（提交键固定 `DPAD_CENTER`，不是 ENTER——`M5_Architecture.md` 的 ENTER 为早期示意，本设计未采用；理由见 §5.2）。原因：与本文枚举/字段表保持一致，并避免提前开放任意按键映射。
- `M5-E_Plan.md` §3.1 的候选搜索方式包含 `INTENT/APP_SPECIFIC/SET_TEXT/T9_KEYBOARD/QWERTY_KEYBOARD`；E1 按项目负责人确定的四值 `GENERAL/EXPLICIT_INTENT/DEEP_LINK/VIRTUAL_KEYBOARD` 收敛。`M5-E_Plan.md` 仍是阶段目标/验收方向文档，不因 E1 改写；如两者冲突，以本文已确定设计为准，并回报项目负责人。
- **【第二轮修订】`VIRTUAL_KEYBOARD` 第一版不是 T9**：`M5-E_Plan.md` §3.3/E4 把 T9 九宫格列为计划能力，本文将其明确排除在第一版之外（§5.5.1/§9.7）。这是**范围收敛而非能力宣称**：第一版只支持直接字符键盘，T9 需另行评审；不得用计划文档中的 T9 条目为第一版增加实现。
- 当前 `MacroBuilder` 对专用 Search Helper 的失败是 C3 冻结行为；E2 接入 Enhanced Search 不是修 C3 缺陷，而是新阶段路由。C3 的通用搜索实现、测试与结果语义不得改变；**第四轮明确：`genericSearch()` 保留在 M5-C 代码中，但 E2 的 SearchMedia 路由不得再把它作为“当前页缺少 Search Helper”的替代路径**。
- **【第四轮修订】`M5_Architecture.md` 中“应用搜索辅助对象或通用方式”的早期表述**：该文档不在本轮允许修改范围内；本文以已确定的页面级原则为准，即当前页缺少 `helpers.search` 时不得走通用搜索回退。差异在此登记并回报项目负责人，不修改架构文档、不修改 C3 代码。
- **【第四轮修订】`M5_C_Design.md` §5.2/§6.1 的旧 SearchMedia 通用回退规则**：该设计文档记载“包级配置缺失（Loader `CONFIG_MISSING`）→ 视为所有辅助器不存在，允许使用通用构建方式”，以及“专用配置不存在 → 从 `PageSnapshot` 查找搜索入口”。这是 M5-C 阶段行为，E1 第四轮已取消；E2 的 SearchMedia 路由以本文 §5.1 矩阵为准，`CONFIG_MISSING`、`Matched(definition=null)` 和 `targetPackage == null` 均不启用通用搜索。本轮不修改 M5-C 设计文档，差异回报项目负责人。
- 冻结 Schema v1 §5.1 要求“空 `recognition` 只在配置了 `activity` 时合法”。第三轮不再设置例外：Search Helper 所在文件必须是具有正常正向识别条件的真实页面，因此无需修改该冻结规则，也无需给 `PageMatcher` 增加特殊排除逻辑。
- 第一/二轮文档中的包级 Search 唯一性与特殊载体属于已撤销设计，不是现有 M5-B/M5-C 源码行为。现有核心模型和 `HelperResolver` 本身已经是页面级方向，E2 不应为迁就旧文档新增限制。
- **【第四轮修订】默认/用户配置选源与辅助器继承的差异**：`PageConfigLoader` 的 `(packageName, page.id)` 整文件替换是既有选源机制，不属于跨页继承；本文不修改该机制，也不把“同页整文件替换”写成“字段级合并”。详见 §4.1.1/§11.3。

---

## 16. E1 自检与结论

### 16.1 文档检查

| 检查项 | 结果 |
|---|---|
| 是否与真实源码一致 | 是（静态核对范围）；已列出 Helper 子 Schema 未注册、缺少多页业务 Helper 成功链测试、key-test 可并发交叉等真实差距，未把计划写成已实现 |
| 是否与 M5-A～D 冲突 | 页面级 Helper 方向一致；E2 只需注册 Search 子 Schema、复用当前页 HelperResolver 并在 `MacroTvCommandExecutor` 旧拒绝点前接入。正常任务串行可复用；全设备互斥不是现有能力，key-test 旁路已定性为第一版可接受的开发工具限制（E1-Q19），不作为 E2 前置，不掩盖 |
| 与 M5-C / 架构文档旧口径的差异（第四轮） | 已登记；`M5_C_Design.md` §5.2/§6.1 的“配置缺失/专用配置不存在时走通用搜索入口”是 M5-C 阶段行为，`M5_Architecture.md` 的“或通用方式”是早期示意；E2 以本文 §5.1 矩阵为准。未修改对方文档，差异回报项目负责人（§15.1） |
| JSON 示例是否前后一致 | 是；四种 method 均放在真实页面，page.id 与文件名一致；§4.8.2/§4.8.3 明确为 history 的替代写法；不同页面 Search 独立；键盘档案字段保持统一 |
| 四种搜索方式是否都有完整流程 | 是；§5.2～§5.5；GENERAL/VK 有动作序列（提交键 DPAD_CENTER），Intent/DeepLink 有 APP/ROOT 分支 |
| Root 安全设计是否避免用户输入直接拼接命令 | 是；固定程序/操作/argv，关键词只作为已引用 value；不提供任意 Shell 字段；复用 gateway `shellQuote`；命令总长 16384 上限执行前检查 |
| Root 可用性检查是否凭接口名称推断 | 否；第一轮修订重新核对源码（§2.6/§8.1）：`checkAvailability`/`hasCommand`/`execute` 均为既有接口方法；域探测经 `execute()` 用与按键注入器相同 argv，无需新增接口 |
| M4 拼音库调查是否有明确结论 | 是；§2.7/§6.4：`pinyin4j 2.5.1`，全拼可用，首字母无专用接口，非汉字会小写；选择复用依赖+新增薄转换器，不新增库、不改 M4 |
| 是否明确区分执行完成与搜索成功 | 是；§0/§5/§10.3/§13；成功 details 固定 `goalVerified=false`、`searchResultVerified=false`；央视频搜索结果为人工观察，未写成执行器自动判定 |
| 是否明确区分已验证/未验证 | 是；标签贯穿全文；§2.8/§13.4/§15 集中列出未验证项；长度/提交键等口径全文统一（§5.1 上限表为唯一汇总） |
| 第一版数值是否统一标注性质（第二轮） | 是；§5.1 为唯一汇总表（含“统一清单”与 VK 时序风险说明），§4.4/§4.5/§5.5/§6.2/§7.2/§8.4/§8.5/§9.2/§9.4/§10.2 同步标注【第一版暂定安全值，待真机验证】；**数值本身未改** |
| VK 是否明确不是 T9（第二轮） | 是；§0.2 第 11 条、§1.2、§4.2、§4.8.5、§5.5 + §5.5.1、§9.2、§9.7、§13.2/§13.3 E4、§14 E4/E6 均写明“第一版只支持一字符一按键的直接字符键盘”；支持/不支持清单与“缺一键即零点击”规则齐全 |
| 银河奇异果占位包名是否统一且不破坏事实（第二轮） | 是；§4.10 明确 `com.qiyi.video` 为临时占位（非确认值、待项目负责人替换）；§2.8/§11.1/E1-Q12 保留 M4 `AppRegistry` 源码事实（该包名显示名为“爱奇艺”、不含 `com.gitvdemo.video`）；央视频 `com.newtv.cboxtv` / `SearchActivity` / `search_key` 全部保持真实名称未被替换 |
| 坐标尺寸来源是否唯一（第二轮） | 是；§2.4/§3.4/§9.3/§12 统一为 `service.resources.displayMetrics`（与 Tap 同一来源、同一服务实例）；明确不使用 `getRealMetrics`、不建第二套体系、不做 Insets 补偿；`SearchDisplayMetricsProvider` 仅为薄测试端口 |
| T1 验收口径是否分层（第二轮） | 是；§13.1 六级表（配置加载 / 页面识别 / 拼音转换 / 动作执行 / 启动请求接受 / 人工观察结果），明确最后一级只能人工证据、不得成为自动成功判定 |
| 页面级 Helper 原则是否全文统一（第三轮） | 是；§4.1 适用 search/targets/player/numbering；每页同类对象最多一个（`targets` 为每页一个集合，集合内可含多个目标定义）、同包跨页允许、当前页只读自己、禁止跨页回退/继承/合并；测试矩阵见 §13.2 用例 13～16、68～71 |
| 包级唯一 Search 限制是否删除（第三轮） | 是；旧限制、特殊页、包级冲突检查、跨页 `SearchConfigResolver` 与非页面免匹配流程均已从当前设计移除；只在“已取消/历史差异”语境中提及 |
| Deep Link 与长度/Root 口径是否统一（第三轮） | 是；显式 packageName 必须等于 targetPackage；Extra 模板/最终值、URI 模板/最终值、Root 单参数与引用后总长均有加载期和执行期同一口径，暂定值均标注待 T1 验证 |
| 串行与坐标是否如实（第三轮） | 是；只承诺正常 Dispatcher 任务串行，明确 key-test 可绕过并交叉；坐标仍与 Tap 共用 `service.resources.displayMetrics` |
| 当前页无 Search 时是否仍回退通用搜索（第四轮） | 否；四种 method 一律先观察/匹配/读取本页 `helpers.search`；`NotFound` / `Matched(definition=null)` → `SEARCH_CONFIG_MISSING`；`targetPackage == null` 不例外；`MacroBuilder.genericSearch()` 只保留代码、不作 SearchMedia 回退（§3.2/§4.6/§5.1/§11.4/§13.2/§14） |
| Targets 集合结构（第四轮） | 是；每页一个 `helpers.targets` 对象，内部可多个目标定义、目标名唯一、上限沿用 M5-B；不同页集合独立；未把“每页每类最多一个”写成“每页只能一个 target”（§4.1/§13.2） |
| 配置选源是否等同继承（第四轮） | 否；同页默认/用户按 `(packageName, page.id)` 整文件替换，不字段合并；不同 page.id 不继承/覆盖/补入；不修改 Loader（§4.1.1/§11.3） |
| Validator/Parser 职责是否分离（第四轮） | 是；`PageConfigValidator` 唯一权威结构校验，`SearchConfigParser` 只类型化映射，运行时不重复静态 Schema 校验（§3.3/§4.11/§11.3/§13.2） |
| key-test 旁路是否 E2 阻塞（第四轮） | 否；已定性为已知开发工具并发限制，第一版接受，不作为 E2 前置；不修改 M5-D、不新增共享 gate（§11.5/§14/§15/E1-Q19） |

### 16.2 本轮结论

1. **【已确定设计（第三轮/第四轮）】** Enhanced Search 第一版保留四种方式；Search 是真实页面级 Helper，每页最多一个 Search 对象；`targets` 是每页一个集合对象、集合内可含多个目标定义；同应用不同页面可分别配置。Root 仅是 Intent/DeepLink 通道，不是搜索方式。
2. **【已确定设计（第三轮/第四轮）】** 四种 method 都先经一次 PageMatcher 选择当前页，再由 HelperResolver 只读取该页 Search。EXPLICIT_INTENT/DEEP_LINK 不需要当前页搜索 UI，但仍需当前页配置；旧的特殊页、包级唯一限制和跨页定位全部取消。**当前页没有 `helpers.search`（含 `NotFound` 与 `Matched(definition=null)`）一律 `SEARCH_CONFIG_MISSING`，`targetPackage == null` 也不得回退 `genericSearch()`。**
3. **【源码事实】** 现有 PageConfigDocument/Loader/PageMatcher/HelperResolver 已具备页面级结构，无包级 Helper 合并或跨页借用；业务 Helper 子 Schema 尚未注册、合法多页业务 Helper 成功链测试尚缺，Numbering 提取留待 M5-F/M5-G。E2 无需也不应重构这些核心边界。
4. **【源码事实】** M4 已有 `pinyin4j 2.5.1` 与 `PinyinMatcher`；全拼可复用，首字母与非汉字大小写需 Enhanced Search 薄适配；不新增第二套库。
5. **【源码事实】** Root 侧现有 gateway 已提供授权/命令存在/固定 argv 执行三项能力并做 argv 引用、退出码标记、超时、输出上限与失败特征；搜索侧全部检查复用既有接口完成（§8.1/§8.5），不新增接口、不建第二套 gateway、只允许固定 `am start` 形态。
6. **【已确定设计】** 执行完成 ≠ 搜索成功；不检查结果页、不重试、不自动回退。搜索序列必须位于正常 CommandDispatcher 任务串行域；key-test 可绕过该域，当前不能保证全设备不交叉（§11.5/E1-Q19）。**第四轮定性：该旁路是第一版接受的已知开发工具并发限制，不作为 E2 阻塞条件；仍不得宣称所有设备动作全局互斥。**
7. **【已确定设计（第二轮修订）】** 所有长度/数量/超时数值均为**第一版暂定安全值**（初始安全边界，非架构契约）：现有值保留，E2～E7 用真机实测验证；调整前先记录数据，不因单点失败放宽全部限制，不提前加动态超时（§5.1）。
8. **【已确定设计（第二轮修订）】** `VIRTUAL_KEYBOARD` 第一版**不是 T9 方案**：只支持一字符一按键的直接字符键盘，逐字符 Tap；缺一键零点击，点击失败即停；T9/候选/预测/OCR 键位一律不支持（§5.5.1/§9.7）。
9. **【源码事实 + 已确定设计（第二轮修订）】** 坐标尺寸来源唯一：与 Tap 相同的 `service.resources.displayMetrics`；不引入 `getRealMetrics`、Insets 补偿或第二套坐标标准（§9.3）。
10. **【已确定设计（第二轮修订）】** 银河奇异果开发占位包名临时为 `com.qiyi.video`（**非确认值，待项目负责人手动替换**）；央视频真实包名/Activity/Extra 与 M4 `AppRegistry` 源码事实均保持原样（§4.10）。
11. **【已有真机实测（项目负责人提供，非本轮复现）】** 央视频 SearchActivity 的 Root `am start` 启动路径、Extra `search_key`、`XYJ`/`xiyouji` 搜索结果（人工观察）。**【待真机确认】** 普通 APP `startActivity()`、生产 Root Gateway 完整调用链、配置驱动 Intent 执行、银河奇异果能力、`am` 参数差异、GENERAL/DPAD_CENTER、Root 时序、VK 时序与大小写。
12. **【未实施】** E1 第一至第四轮均未改任何生产代码、未新增拼音库、未改 Root/SELinux、未新增正式资产；本轮未运行构建/测试，不提前开展 E2。第四轮五项修订可提交冻结评审；进入 E2 需项目负责人批准第四轮文本，**key-test 旁路已定性为第一版可接受的开发工具限制，不再作为 E2 前置条件**。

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
| 生产装配与 key-test 旁路 | `app/AppContainer.kt`、`app/KeyTestCoordinator.kt`、`input/http/TvHttpServer.kt` |
| 页面配置模型/加载/校验/匹配/提取 | `automation/helper/PageConfigModel.kt`、`PageConfigLoader.kt`、`PageConfigValidator.kt`、`PageMatcher.kt`、`HelperResolver.kt` |
| Schema 冻结 | `docs/M5_Schema_v1.md` |
| M5 架构 | `docs/M5_Architecture.md` |
| M5-D 验收 | `docs/M5-D_Final_Acceptance_Report.md` |
| M5-E 计划 | `docs/M5-E_Plan.md` |

## 附录 B：示例性质声明

- 本文所有 JSON、Activity 类名、包名、URI、坐标均为**合成示例**，除下述已验证记录外，不代表已验证的真实应用能力。
- **【已真机验证（项目负责人提供，2026-12-01 修订轮登记）】** 央视频搜索 Activity `com.newtv.cboxtv.plugin.search.SearchActivity`、包名 `com.newtv.cboxtv`、Extra 名称 `search_key` 均已经过 T1 实测（Root `am start` 路径，`XYJ`/`xiyouji` 可搜索到《西游记》，人工观察；详见 §2.8）——本记录保留真实包名与 Activity 名，**不得为示例占位而篡改**。普通 APP Context `startActivity()`、生产 Root Gateway 完整调用链与配置驱动 Intent 执行的可用性/等价性仍未验证。
- 银河奇异果的搜索能力仍无实测记录；其在本文中仅作为调查对象名称。**开发占位包名按项目负责人决定统一写作 `com.qiyi.video`（§4.10）——这是临时占位值，不代表已确认银河奇异果实际安装包名，也不是已注册的应用**；早前出现的 `com.gitvdemo.video` 已不再作为本文占位使用（仅为说明历史推测值而保留在 §2.8/§11.1/E1-Q12 的事实说明中）。
- `example_t26.json`/`qiyiguo_t26.json` 的键位坐标均为占位；正式资产必须在 T1 上逐键采集并归档证据。**第一版这些档案只能描述“一字符一按键”的直接字符键盘，不能描述 T9 布局**（§5.5.1/§9.2）。
- 本文所有数值上限（长度、数量、超时）均为**【第一版暂定安全值，待真机验证】**，不是已实测得到的结论（§5.1）。
- E1 不创建任何正式 `辅助器/` 或 `键盘/` 资产；示例若未来落地，应先通过 E2/E4 评审与 T1 验证。

## 附录 C：与 M5-E1 任务要求的对照

| 要求 | 本文位置 |
|---|---|
| 目标与范围 | §1 |
| 非目标和明确排除事项 | §1.2 |
| 总体架构 | §3 |
| 模块职责和调用关系 | §3.3、§3.4、§11.6 |
| Search 辅助对象配置 Schema | §4 |
| 页面级辅助对象统一原则与旧特殊载体取消（第三轮） | §2.3.1、§4.1、§11.3、§11.4、§13.2 |
| Deep Link 包名限制与 Root 单参数/总长统一（第三轮） | §4.5、§5.1、§7.4、§8.4、§13.2 用例 10/18/54 |
| 不适用字段严格拒绝（第一轮修订） | §4.2、§11.3 |
| 正常任务串行域、key-test 旁路风险与坐标同源（第三轮复核；第四轮定性） | §11.5、§9.3、§13.2 用例 72、E1-Q19、§14、§16 |
| **取消当前页无 Search Helper 时的通用搜索回退（第四轮）** | §0.2 第 6/17 条、§1.3、§2.2、§3.2、§3.3、§3.4、§4.6、§5.1、§7.6、§10.2、§11.4、§13.2 用例 19/23/28/74、§14 E2 |
| **Targets 集合对象与内部多目标（第四轮）** | §4.1 第 3 条、§4.1.1、§11.3、§13.2 用例 68/75 |
| **同页默认/用户整文件选源与禁止继承（第四轮）** | §4.1.1、§11.3、§13.2 用例 17 |
| **PageConfigValidator 与 SearchConfigParser 职责边界（第四轮）** | §3.3、§4.2、§4.11、§11.3、§13.2、§14 E2 |
| **key-test 旁路为已知开发工具限制、不作为 E2 阻塞（第四轮）** | §11.5、§13.2 用例 72、§14 E2、§15 E1-Q19、§16.1/§16.2 |
| 四种搜索方式的执行流程 | §5.2～§5.5 |
| 拼音转换接口设计 | §6.1～§6.3 |
| M4 拼音库复用调查结果 | §2.7、§6.4 |
| Intent 参数和 Deep Link 参数设计 | §7 |
| Root 安全调用设计（含可用性检查源码调查结论、央视频实测，第一轮修订） | §2.6、§2.8、§8 |
| 虚拟键盘 JSON Schema | §9.2 |
| 坐标换算与等待规则 | §9.3、§9.4 |
| **第一版暂定安全值统一标注（第二轮修订）** | §5.1、§0.2 第 13 条；同步 §4.4、§4.5、§6.2、§7.2、§8.4、§8.5、§9.2、§9.4、§10.2 |
| **VIRTUAL_KEYBOARD 第一版不是 T9（第二轮修订）** | §5.5.1、§9.7、§0.2 第 11 条、§1.2、§4.2、§4.8.5、§9.2、§13.3 E4、§14 E4/E6 |
| **银河奇异果占位包名约定（第二轮修订）** | §4.10、§2.8、§11.1、§15 E1-Q12/E1-Q18、附录 B |
| **坐标尺寸复用 Tap 来源（第二轮修订）** | §9.3、§2.4、§3.3、§3.4、§12、§13.2 用例 63/64 |
| **关键词日志目的与隐私边界（第二轮修订）** | §10.4 |
| **T1 六级验收口径（第二轮修订）** | §13.1、§13.3 E2、§10.3 |
| 错误类型和日志设计 | §10 |
| 与 M5-A～D 的接口及依赖关系 | §11 |
| API 24/25 兼容性要求 | §12 |
| 单元测试与 T1 真机验证计划 | §13 |
| 后续 E2～E7 阶段的实施边界 | §14 |
| 未验证/待确认区分 | 标签、§2.8、§13.1、§13.4、§15 |

---
