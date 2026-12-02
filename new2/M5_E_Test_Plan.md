# M5-E 测试计划（E2～E7）

> 阶段：M5-E（Enhanced Search）
> 文档性质：测试计划、测试矩阵与阶段验收依据
> 日期：2026-12-02
> 设计依据：[M5_E1_Enhanced_Search_Design_V2.md](M5_E1_Enhanced_Search_Design_V2.md)（下称 V2）
> 事实依据：[M5_E1_Source_Investigation.md](M5_E1_Source_Investigation.md)（下称 Source Investigation）
> 状态：**仅测试计划；未执行任何测试，未开始 E2，未修改生产代码或测试代码**
> 目标设备：斐讯 T1（q201），Android 7.1.2 / API 25；最低兼容 Android 7.0 / API 24

---

## 1. 文档说明与测试范围

### 1.1 文档定位

1. 本文档服务于 M5-E，覆盖 E2～E7 的测试方法、测试数据、预期结果与阶段验收标准。
2. V2 是 M5-E 架构与配置决策的唯一权威；Source Investigation 是现有源码与真机事实的唯一依据。本文只定义“怎么测、测什么、何时算通过”，不重新解释架构，也不改变 V2 的已确定设计决策。V2 尚待项目负责人冻结评审，本计划不代表 E2 已获批准开始。
3. 本文中的“计划新增组件”均指 V2 §14.1 所列、E2 起才可能存在的组件，不代表当前仓库已存在。
4. E1-Q8（是否允许为 `MacroBuilder` 增加通用搜索公开入口）仍未最终确认；本文只规定测试必须覆盖其两种结果，不在测试计划中替项目负责人作决定。
5. 本文只写测试计划，不创建正式 `辅助器/`、`键盘/` 资产，不创建正式测试报告，不修改 `PROJECT_STATUS.md`。

### 1.2 覆盖范围

- 通用路由与配置状态分支。
- 页面级 Helper 配置隔离。
- E2 搜索调用链接入。
- E3 拼音转换。
- E4 虚拟键盘。
- E5 四种专用搜索方式与配置执行。
- E6 银河奇异果完整流程。
- E7 央视频第二应用验证。
- M4～M5-D 回归。

### 1.3 明确不在本计划范围内

- 不重构 M4 `IntentParser`、`PinyinMatcher`、`AppRegistry`。
- 不重构 M5-A 页面观察、M5-B 配置加载/匹配、M5-C `HelperResolver`/`MacroBuilder`、M5-D `DefaultMacroExecutor`/`AndroidMacroActionExecutor`。
- 不修改现有通用宏执行架构，不新增 `MacroAction` 类型，不加入 Delay 动作。
- 不实施与 Enhanced Search 无关的功能。
- 不重新解决已经明确不属于通用 `SetText` 能力的问题：央视频自绘搜索框、银河奇异果 `TextView` 搜索框不支持标准 `SetText` 属既有事实，不能用测试结果反推并放宽 M5-D 的安全检查。
- 不把 `uiautomator dump` 作为运行时页面观察机制；不用 OCR、截图识别替代页面观察。
- 不修改 key-test 设备动作并发机制；key-test 旁路不属于本轮 M5-E 必测改造项目。
- 不把搜索结果识别、选片、选集、播放判定塞进 Enhanced Search 本身；E6 的完整业务目标按独立层级验收。

### 1.4 测试层次与标记

| 标记 | 含义 | 判定边界 |
|---|---|---|
| J | JVM 单元测试 | 纯逻辑或单组件契约；不依赖 Android 真机 |
| I | JVM 集成测试 | 多个真实组件通过测试替身连接；验证调用顺序、配置链、结果传递 |
| T | T1 真机测试 | 必须使用真实应用、真实页面、真实无障碍/Root/输入法能力 |
| R | 回归测试 | 复用既有测试套件与既有 T1 验收项目，不重新设计被测模块 |

补充规则：

- JVM 测试通过不等于 T1 通过；I 测试通过也不等于真机动作成功。
- 同一测试用例可以同时标记多个层次，但结论必须分开记录。
- 需要精确调用次数、调用顺序或“是否被调用”的用例，必须有测试替身、计数器或调用日志作为证据，**不得只依据最终返回值推断调用次数**。
- 现有测试基础设施为 JUnit 4、`kotlinx-coroutines-test` 与手写 Fake；本轮不引入 Mockito、Robolectric 或其他新测试框架。
- 下文的“前置/输入”列同时记录前置条件与测试输入；T1 用例的“操作/输入”列记录实际步骤与输入。

### 1.5 结论口径

| 层级 | 可以判定 | 不能判定 |
|---|---|---|
| 配置加载 | Loader/Validator 的结果与原因码 | 页面已识别 |
| 页面识别 | `PageMatcher` 唯一命中及命中页 ID | 搜索动作已执行 |
| 关键词转换 | 转换器输出与错误码 | 应用能搜到结果 |
| 动作执行 | Tap/SetText/PressKey 被底层接受或明确失败 | 输入框已显示期望文本 |
| 启动请求 | `startActivity` 未抛异常，或 `am start` 退出码 0 且无失败特征 | 已进入搜索页 |
| 应用显示 | 人工在 T1 屏幕上观察到结果页/目标内容 | 执行器自动判定成功 |
| 整体目标 | 搜索结果出现、目标选择并播放均有人工或独立证据 | `success=true` 或 `EXECUTED` 本身 |

统一口径：

- `success=true`、`EXECUTED`、`macroOutcome=actions_completed` 只表示动作按顺序发出且底层无明确错误，**不等于**搜索成功、找到目标或已播放。
- Enhanced Search 成功结果的 `goalVerified` 与 `searchResultVerified` **始终为 `false`**。这是 Enhanced Search 自身的结果契约：它只负责执行搜索动作，不负责验证搜索结果或业务目标。后续 Targets、Player 等业务层可以独立表达各自的验证结果，但**不得改写** Enhanced Search 返回结果中的这两个字段。
- 测试报告写“搜索通过”时，必须同时写明通过了上述哪一个层级。

---

## 2. 测试环境与测试数据

### 2.1 已知测试环境

| 项 | 值 | 状态 |
|---|---|---|
| 电视设备 | 斐讯 T1，型号 `q201` | 已知 |
| 系统 | Android 7.1.2 / API 25 | 已知 |
| ABI | `arm64-v8a` | 已知 |
| 硬件平台 | Amlogic | 已知 |
| Root | 已 Root，SuperSU 2.82 | 已知 |
| SELinux | Enforcing | 已知 |
| 工程 | Kotlin，Gradle 多模块 `:tv`、`:mobile` | 已知 |
| 构建 | Gradle 8.7、AGP 8.6.0-alpha07、Kotlin 1.9.0、Java 1.8 | 项目约束 |
| CI | 无 CI | 项目约束 |

构建与测试命令（必须按 `AGENTS.md` 第 10 节执行）：

```powershell
.\gradlew.bat :tv:testDebugUnitTest --no-daemon --console=plain
.\gradlew.bat :tv:assembleDebug --no-daemon --console=plain
.\gradlew.bat :tv:lintDebug --no-daemon --console=plain
.\gradlew.bat :mobile:testDebugUnitTest --no-daemon --console=plain
```

说明：

- `:mobile` 只有在本阶段实际修改手机伴侣代码时才必须运行；M5-E 默认不改手机伴侣。
- Android 模拟器测试可选，不能替代 T1 真机结论。
- 真机测试前确认：无障碍服务已启用并连接、目标应用已安装、页面已稳定、Root 已在 TV 上完成首次授权。

### 2.2 测试应用

#### 2.2.1 央视频

| 项 | 值 | 证据性质 |
|---|---|---|
| 真实包名 | `com.newtv.cboxtv` | 独立测试已验证 |
| 搜索 Activity | `com.newtv.cboxtv.plugin.search.SearchActivity` | 独立测试已验证 |
| Extra | `search_key`（string） | 独立测试已验证 |
| 关键词 `XYJ` | 搜索结果页出现《西游记》 | 真机现象已观察（人工） |
| 关键词 `xiyouji` | 搜索结果页出现《西游记》 | 真机现象已观察（人工） |
| 关键词 `西游记` | 未得到搜索结果，原因未确定 | 真机现象已观察（人工） |

必须注明：

- 以上“独立测试已验证”只代表通过 `adb shell su 0 runcon ... am start` 等独立命令启动 Activity 并传入 Extra 的行为。
- **不代表项目生产 `RootShellGateway` 的 `su -c` 路径已经验证**。
- 普通 APP `Context.startActivity()` 能否启动该 Activity（组件导出状态）尚未验证。
- 中文“西游记”无结果的原因尚未确定；不得据此断言应用不支持中文，也不得断言是编码问题。

#### 2.2.2 银河奇异果

| 项 | 当前状态 | 处理 |
|---|---|---|
| 开发占位包名 | `com.qiyi.video` | **临时占位，不是已确认真实包名** |
| 正式包名 | 待项目负责人确认 | E6 前必须替换 |
| Activity / Extra / Deep Link | 无实测记录 | 待 T1 调查 |
| 搜索框形态 | 无本轮实测记录 | 待 T1 调查 |
| 键盘布局与键位坐标 | 无 | 待 T1 采集 |
| 搜索结果页/详情页/播放页特征 | 无 | 待 T1 调查 |
| M5-A 归档快照包名 | `com.gitvdemo.video` | 与占位值不一致；待人工确认，不得自行推断 |

禁止事项：

- 不得把 `com.qiyi.video` 写成银河奇异果已确认的真实包名。
- 不得把 `com.gitvdemo.video` 直接写成正式值。
- 不得在 E6 前为银河奇异果创建正式 `辅助器/` 或 `键盘/` 资产。

### 2.3 测试数据清单

| 数据 | 当前状态 | 来源或准备方式 | 使用阶段 |
|---|---|---|---|
| M5-A 真实页面快照 | 已有 4 份：电视桌面、银河奇异果开屏广告/升级弹窗/主页 | `docs/evidence/m5-a/snapshots/`，只读 | 回归、页面匹配、E6 前置调查 |
| M5-D4 Root 按键证据 | 已有 | `docs/evidence/m5-d4-rootkey/` | 回归 |
| 页面配置 JSON（合成） | 待准备 | E2～E4 放 `tv/src/test/resources`，不打包进 APK | 路由、页面级 Helper、E2～E4 |
| 页面配置 JSON（真实应用） | 待准备 | 央视频、银河奇异果均在 T1 采集后编写；E5 才引入正式资产 | E5～E7 |
| 键盘档案 JSON | 无 | 先用合成占位档案验证 Schema；真实坐标必须 T1 采集 | E4～E6 |
| 拼音测试词表 | 部分可依据 V2 §8.3 与 M4 现有测试构造 | 纯逻辑词表，不需要设备 | E3 |
| 搜索关键词与目标结果 | 央视频有 `XYJ`/`xiyouji`→《西游记》人工观察记录；银河奇异果待采集 | 人工观察记录必须注明观察人和时间 | E6、E7 |
| Root 命令测试数据 | 已知独立 `runcon` 命令；生产 `su -c` 未测 | 记录 argv、退出码、stdout/stderr、UID/域 | E2、E5、E7 |
| Root 前置检查/参数边界替身数据 | 待准备 | `RecordingRootShellGateway` 调用记录；伪 availability/hasCommand/probe 输出；argv 数量/单参数/总长边界用例 | E5 |
| 页面快照（搜索页/结果页/播放页） | 待准备 | 用现有页面观察/诊断能力采集；不得用 `uiautomator dump` 作为运行时观察 | E4～E7 |
| 截图与人工观察记录 | 待准备 | 按阶段归档；实施时建立证据目录 | E2～E7 |
| 日志与结构化结果 | 待准备 | 过滤 `EnhancedSearch` 等固定 TAG；不得记录 Token/Cookie/完整 Extra 值集合 | E2～E7 |

### 2.4 测试数据制作原则

1. 合成配置必须使用测试包名（如 `com.example.tv`）或明确的测试资源，不得伪装成真实应用能力。
2. 真实应用配置必须来自 T1 实测页面与真实组件信息；未知项标“待调查”，不得编造 Activity、Extra、节点文本或坐标。
3. `PageSnapshot.activity` 当前恒为 `null`；页面识别测试只能用文字/节点条件，不得伪造 Activity 值；声明 Activity 的配置在当前快照下无法命中，应作为已知限制记录。
4. 键盘坐标只能来自 T1 实采；截图目测只能用于人工辅助定位，不能直接作为正式档案坐标。
5. 失败配置（无效 JSON、重复键、缺字段、越界坐标、错误包名等）应覆盖加载期与执行期两类，不得只测“正常路径”。

---

## 3. 通用路由测试

> 本节是测试计划的重点。路由语义以 V2 §5.3 为唯一权威；本节只把矩阵转成可执行用例。
> 所有路由测试都应优先在 JVM 集成层完成；T1 只用于验证真实页面/真实执行，不用来“发现”路由规则。

### 3.1 路由决策矩阵用例

| ID | 目的 | 场景与前置 | configState | 预期路由 / 结果 | HelperResolver 次数 | PageMatcher 次数 | 方式 |
|---|---|---|---|---|---|---:|---:|
| RT-01 | 验证快照不可用直接失败 | 快照不可用：`packageName` 缺失、`stable=false` 或 `recognitionError != null` | `null`（配置尚未加载） | `route=FAIL`，`SEARCH_PAGE_SNAPSHOT_UNAVAILABLE` | 0 | 0 | J/I |
| RT-02 | 验证目标包无法确定时失败 | 无显式目标包且快照无包名 | `null`（配置尚未加载） | `route=FAIL`，`SEARCH_TARGET_PACKAGE_UNRESOLVED` | 0 | 0 | J/I |
| RT-03 | 验证目标包非前台时失败且不切换应用 | 显式目标包 ≠ 快照包名 | `null`（配置尚未加载） | `route=FAIL`，`SEARCH_TARGET_NOT_FOREGROUND`；不启动目标应用、不观察其他应用 | 0 | 0 | J/I |
| RT-04 | 验证目标包未安装时失败 | 目标包未安装 | `null`（配置尚未加载） | `route=FAIL`，`SEARCH_TARGET_NOT_INSTALLED`；不加载配置、不执行 | 0 | 0 | J/I |
| RT-05 | 验证 `CONFIG_MISSING` 直接进入通用分支 | 包级配置缺失（`CONFIG_MISSING`） | `PACKAGE_CONFIG_MISSING` | `route=GENERIC`；通用分支结果 | 0 | 0 | J/I |
| RT-06 | 验证 `CONFIG_INVALID` 失败且不降级 | 包级配置无效（`CONFIG_INVALID`，含 `HELPER_SCHEMA_UNAVAILABLE` 原因） | `CONFIG_INVALID` | `route=FAIL`，`SEARCH_CONFIG_INVALID`；details 带原因码；不进入通用 | 0 | 0 | J/I |
| RT-07 | 验证“已加载且本页无 Search”进入通用分支 | `CONFIG_LOADED` + 唯一命中 + 当前页无 `helpers.search` | `PAGE_HELPER_ABSENT` | `route=GENERIC`；通用分支结果 | 1 | 1 | J/I |
| RT-08 | 验证“已加载且本页有 Search”进入专用分支 | `CONFIG_LOADED` + 唯一命中 + 当前页有 `helpers.search` | `DEDICATED_PRESENT` | `route=DEDICATED`；按 method 执行 | 1 | 1 | J/I |
| RT-09 | 验证页面零命中失败 | `CONFIG_LOADED` + 页面零命中 | `PAGE_UNMATCHED` | `route=FAIL`，`SEARCH_PAGE_NOT_MATCHED` | 1 | 1 | J/I |
| RT-10 | 验证页面冲突失败且不选择其一 | `CONFIG_LOADED` + 多页冲突 | `PAGE_CONFLICT` | `route=FAIL`，`SEARCH_PAGE_CONFLICT` | 1 | 1 | J/I |
| RT-11 | 验证 Resolver 视角快照/包名异常失败 | `CONFIG_LOADED` + Resolver 视角快照不可用/包名不一致 | V2 §5.3 第 9 行未定义专用值；按实际记录，不得伪造成 `PAGE_HELPER_ABSENT` / `PACKAGE_CONFIG_MISSING` | `route=FAIL`，`SEARCH_PAGE_SNAPSHOT_UNAVAILABLE` 或 `SEARCH_TARGET_NOT_FOREGROUND` | 1 | 1 | J/I |
| RT-12 | 验证防御性配置异常不进入通用 | `CONFIG_LOADED` 后 Resolver 防御性返回 `InvalidConfig` / `UnsupportedConfig` | V2 未为该防御路径定义专用值；按实际记录，不自行新增状态 | `route=FAIL`，`SEARCH_CONFIG_INVALID`；不得进入 `GENERIC` | 1 | 按实际解析路径记录 | J/I |
| RT-13 | 验证特殊 Resolver 结果不被误判为无配置 | Resolver 返回 `SnapshotNotRequired` 或 `Error` | V2 未定义专用值；按实际记录 | `route=FAIL`；不得解释为“没有专用配置” | 1 | 按实际记录 | J/I |
| RT-14 | 验证通用失败不尝试专用 | `GENERIC` 执行失败（入口找不到、入口歧义、SetText 失败等） | 同 RT-05/RT-07 | 返回通用失败码；不尝试 `DEDICATED`；不重新观察页面 | 同触发路径 | 同触发路径 | J/I |
| RT-15 | 验证专用失败不进入通用 | `DEDICATED` 配置解析失败或执行失败 | `DEDICATED_PRESENT` | 返回专用失败码；两者均保持 `route=DEDICATED`；不进入 `GENERIC`；不尝试其他 method/通道 | 1 | 1 | J/I |
| RT-16 | 验证单次观察、单次加载、单次路由 | 一次请求只允许一次观察、一次目标包解析、一次前台一致性检查、一次配置加载、一次路由 | 按场景 | 调用序列中上述步骤各 1 次；执行后不再观察/匹配/重试 | 0 或 1 | 0 或 1 | J/I |
| RT-17 | 验证所有路径都执行前置检查 | 所有路径都必须先做快照有效性、目标包解析、前台包一致性检查 | 所有场景 | 即使最终是 `CONFIG_MISSING` / `CONFIG_INVALID` / `CONFIG_LOADED`，前置检查失败时都在加载前失败 | 0 | 0 | J/I |
| RT-18 | 验证路由只判定一次 | 路由只判定一次 | 所有场景 | `route(...)` 调用 1 次；执行期不重新路由 | 0 或 1 | 0 或 1 | J/I |

补充说明：

- `route` 取值严格为 `DEDICATED` / `GENERIC` / `FAIL`；`configState` 的已定义值只使用 V2 状态。RT-01～RT-04 的 `configState=null` 表示配置尚未加载，不得写成 `PACKAGE_CONFIG_MISSING` 或其他配置状态；V2 未定义的防御路径按 RT-11～RT-13 的说明记录实际实现值并标注待确认。
- `PACKAGE_CONFIG_MISSING`（整包无配置，未调用 `HelperResolver`）、`PAGE_HELPER_ABSENT`（配置已加载且唯一命中但本页无 Search Helper）、`CONFIG_INVALID`（配置加载期无效）、`PAGE_UNMATCHED`（页面零命中）、`PAGE_CONFLICT`（页面冲突）是**五个不同状态**，任何一个都不得改写为另一个。
- RT-11～RT-13 的 `configState` 在本地 V2 中没有专用定义（§5.3 第 9 行为 `—`，防御路径未列值）；测试只记录实际实现值，不自行设计新状态，也不得因此把 `route` 改成 `GENERIC`。
- RT-05 与 RT-07 是两条**不同路径**：前者未调用 `HelperResolver`、未执行 `PageMatcher`；后者已经调用一次 `HelperResolver` 并完成一次唯一匹配。两者不得合并成“没有配置”这一中间状态。
- RT-06 的 `HELPER_SCHEMA_UNAVAILABLE` 是配置加载期原因；不得为了取得该原因而调用 `HelperResolver`。
- RT-12/RT-13 属防御性异常路径，不应出现在正常业务链；测试目的是确认“绝不误入 GENERIC”，不是要求所有防御路径都满足 1/1 的理想调用次数。正常 `CONFIG_LOADED` 的 RT-07～RT-11 必须满足 1/1。
- RT-16 的“一次目标包解析”包括显式 `targetPackage` 与快照包名的解析及一致性检查；不能用两次独立检查冒充一次。

### 3.2 调用次数与顺序验证

测试装配建议（名称仅为测试替身，不进入生产装配）：

| 替身/计数器 | 记录内容 | 用途 |
|---|---|---|
| `CountingPageObserver` | `observe()` 调用次数、返回快照 | 证明观察一次 |
| `CountingConfigStorage` 或测试包装 | `reloadPackage` 对应的加载动作次数/文件读取序列 | 证明配置加载一次 |
| `CountingHelperResolver` 或可计数解析接缝 | `resolve(...)` 调用次数与请求参数 | 证明 0/1 次 |
| `CountingPageMatcher`（通过 `HelperResolver(matchPage = { ... })` 注入） | `match(...)` 调用次数、配置包名、快照 | 证明 0/1 次 |
| `RecordingMacroBuilder` / `RecordingMacroExecutor` | 构建与执行调用顺序、宏内容 | 证明通用/专用分支与不重试 |

硬性断言：

1. `CONFIG_MISSING`：`HelperResolver` 0 次，`PageMatcher` 0 次，`PageConfigLoader.reloadPackage` 1 次，`observe` 1 次。
2. `CONFIG_INVALID`：`HelperResolver` 0 次，`PageMatcher` 0 次，加载 1 次，`observe` 1 次。
3. `CONFIG_LOADED`：`HelperResolver` 1 次，`PageMatcher` 1 次，加载 1 次，`observe` 1 次。
4. 所有路径：目标包解析与前台一致性检查各 1 次；未安装检查在加载前完成。
5. 任何执行失败后：不再调用 `observe()`、`reloadPackage()`、`HelperResolver`、`PageMatcher`，不自动重试。
6. 既有 `HelperResolver` 为具体类时，测试必须通过可注入的 `matchPage` 或测试包装获得可验证的调用记录；**不得用“返回了 NotFound/Matched”反推调用次数**。如现有构造方式不足以证明 `HelperResolver` 0 次，E2 必须在测试范围内增加最小可计数接缝，或在阶段报告明确登记该测试基础设施缺口并阻止 E2 验收。

### 3.3 路由反面清单

以下每一项都是独立断言，不能只测一个综合用例：

| ID | 断言 | 预期 |
|---|---|---|
| RT-N1 | `GENERIC` 执行失败后是否尝试 `DEDICATED` | 不尝试 |
| RT-N2 | `DEDICATED` 配置解析失败后是否进入 `GENERIC` | 不进入 |
| RT-N3 | `DEDICATED` 执行失败后是否进入 `GENERIC` | 不进入 |
| RT-N4 | `CONFIG_INVALID` 是否被当作“没有专用配置” | 不是；必须 FAIL |
| RT-N5 | `PageMatcher Unmatched` 是否被当作“没有专用配置” | 不是；必须 FAIL |
| RT-N6 | `PageMatcher Conflict` 是否被当作“没有专用配置” | 不是；必须 FAIL |
| RT-N7 | 是否重新出现终止码 `SEARCH_CONFIG_MISSING` | 不应出现；配置缺失用 `configState` 表达 |
| RT-N8 | 是否自动重试、自动换 method、自动换 APP/ROOT 通道 | 均不允许 |
| RT-N9 | 是否把所有 `AccessibilityEvent.className` 当作 Activity 类名 | 不允许；页面识别只按 V2/M5-B 规则 |

---

## 4. 页面级 Helper 配置测试

> 原则依据 V2 §4。测试重点是“当前页面只读取自己的 Helper”，不验证应用级默认、继承、覆盖或合并，因为这些机制不存在。

### 4.1 测试配置设计

使用同一测试包（如 `com.example.tv`）下的至少三个页面：

| 页面 ID | 识别特征（示例） | Search Helper |
|---|---|---|
| `home` | 包含“首页”“搜索” | `GENERAL`，入口坐标 A，`submit=false` |
| `history` | 包含“历史记录”“搜索” | 不声明 `helpers.search` |
| `search_results` | 包含“搜索结果” | `EXPLICIT_INTENT` 或 `VIRTUAL_KEYBOARD`，字段与 `home` 不同 |

示例仅用于构造测试资源，不代表真实应用页面。真实快照 `activity=null`，识别条件不得只写 `activity`。

### 4.2 页面级 Helper 测试用例

| ID | 目的 | 前置/输入 | 预期 | 方式 |
|---|---|---|---|---|
| PH-01 | 同应用多页面可同时加载 | `home`、`history`、`search_results` 三份 JSON 经真实 Loader/Validator | 三页均存在；无“包级唯一 Search”错误；各页字段独立 | J/I |
| PH-02 | 页面 A 有 Search、页面 B 没有 | 快照唯一命中 `home` | `route=DEDICATED`、`configState=DEDICATED_PRESENT`；只读取 `home` 的 Search | J/I |
| PH-03 | 页面 B 没有 Search 时按 V2 路由 | 快照唯一命中 `history`，配置已加载 | `GENERIC`，`configState=PAGE_HELPER_ABSENT`；不读取 `home` 的 Search | J/I |
| PH-04 | 页面 B 可以有自己的 Search 且方式不同 | 另一组测试配置中 `history` 声明与 `home` 不同的 method | 命中 `history` 时使用 `history` 自己的配置；不误用 `home` | J/I |
| PH-05 | 页面 A 匹配时不能读取 B 的 Search | 命中 `home`，B 有 Search | 只返回 `home` 的 definition；B 的配置不出现在解析结果 | J/I |
| PH-06 | 页面 B 匹配时不能读取 A 的 Search | 命中 `history`（无 Search），A 有 Search | `Matched(definition=null)`；不跨页借用；按 V2 进入 `GENERIC`（`configState=PAGE_HELPER_ABSENT`），绝不读取 A 的 Search | J/I |
| PH-07 | 每页同类型辅助对象暂时最多一个 | 同一页 JSON 重复声明 `helpers.search` 或重复同类型键 | 严格 JSON 重复键拒绝（`JSON_DUPLICATE_KEY`）或 Validator 明确拒绝；不采用后值覆盖前值 | J |
| PH-08 | 不存在应用级默认配置、继承、覆盖、合并 | 同包不同页面声明不同 Search；用户文件替换默认同页 | 当前页只读自己的完整文件；不同 `page.id` 不继承/不合并；用户同键整文件替换不等于继承 | J/I |
| PH-09 | 当前页没有 Search 时不得扫描包内其他 Search | `history` 无 Search、`home` 有 Search | 不扫描、不借用、不回退到 `home`；按 V2 路由处理 | J/I |
| PH-10 | 页面识别与 Helper 读取解耦 | 同一快照、不同页面的识别条件 | `PageMatcher` 只做页面识别；`HelperResolver` 只读取命中页；任一页无 Search 不影响其他页配置加载 | J/I |

补充：

- `Targets`、`Player`、`Numbering` 的页面级结构测试按各自子 Schema 所属阶段执行；E2 不得提前注册或伪造这些业务 Helper 的成功配置链。若当前未注册，合法业务配置必须继续明确返回 `HELPER_SCHEMA_UNAVAILABLE`，不得用手工 AST 冒充真实 Loader 成功。
- 同一页面“每种辅助对象最多一个”不等于“每页只能有一个 target”；`targets` 是每页一个集合，集合内可含多个原始目标名。该结构在 Targets 子 Schema 阶段单独测试。

---

## 5. E2：搜索调用链与路由接入测试

### 5.1 范围

E2 按 V2 §15 的顺序接入：

```text
observe() 一次
  -> 解析目标包
  -> 前台包一致性检查
  -> reloadPackage() 一次
  -> 按配置状态分支
  -> CONFIG_MISSING: GENERIC（不调用 HelperResolver / PageMatcher）
  -> CONFIG_INVALID: FAIL
  -> CONFIG_LOADED: HelperResolver 一次（内部 PageMatcher 一次）-> GENERIC / DEDICATED / FAIL
  -> 执行
```

E2 的测试目标不是证明搜索业务成功，而是证明：

1. 现有命令入口能把 `SearchMedia` 接入新路由。
2. 配置状态分支与调用次数符合 V2。
3. 通用分支与专用分支互斥。
4. 结果与失败原因可追溯。
5. M4、M5-A～M5-D 既有行为未被改变。

### 5.2 E2 JVM 单元/契约测试

| ID | 目的 | 前置/输入 | 预期 | 方式 |
|---|---|---|---|---|
| E2-01 | `SearchMedia` 仍从既有命令入口进入 | 通过 `MacroTvCommandExecutor` 提交 `SearchMedia(query, targetPackage=null)` | 进入增强搜索路由；不出现“来自某输入源”的特殊分支 | I |
| E2-02 | 目标包解析 | 显式包等于快照包；显式包为空；快照包名缺失；目标包未安装 | 分别继续 / 使用快照包 / `SEARCH_TARGET_PACKAGE_UNRESOLVED` / `SEARCH_TARGET_NOT_INSTALLED` | J/I |
| E2-03 | 前台包一致性 | 显式目标包不等于快照包名 | `SEARCH_TARGET_NOT_FOREGROUND`；不启动、不切换、不观察其他应用 | J/I |
| E2-04 | `CONFIG_MISSING` 通用分支 | 包无配置、快照可用、目标包一致 | `route=GENERIC`、`configState=PACKAGE_CONFIG_MISSING`；构建 `Tap + SetText` 两步宏；不追加提交键；不转换关键词；不调用 `HelperResolver`/`PageMatcher` | I |
| E2-05 | `CONFIG_INVALID` 失败 | 配置存在但无效 | `route=FAIL`、`configState=CONFIG_INVALID`；`SEARCH_CONFIG_INVALID`；details 带原因码；不进入通用 | I |
| E2-06 | `CONFIG_LOADED` + 当前页无 Search | 唯一命中、`Matched(def=null)` | `route=GENERIC`、`configState=PAGE_HELPER_ABSENT`；`HelperResolver` 1 次、`PageMatcher` 1 次；不跨页借用 | I |
| E2-07 | `CONFIG_LOADED` + 当前页有 Search | 唯一命中、`Matched(def!=null)` | `route=DEDICATED`、`configState=DEDICATED_PRESENT`；`SearchConfigParser` 只类型化当前页 AST；按 method 分发 | I |
| E2-08 | 页面未匹配/冲突 | `Unmatched` / `Conflict` | `route=FAIL`；`configState=PAGE_UNMATCHED` / `PAGE_CONFLICT`；`SEARCH_PAGE_NOT_MATCHED` / `SEARCH_PAGE_CONFLICT`；不进入通用 | I |
| E2-09 | `SearchExecutionResult` 映射 | 成功、通用失败、专用失败、取消、超时 | 成功（`GENERIC`/`DEDICATED`）带 `route/configState/stepCount` 等，仅 `DEDICATED` 带 `method/queryFormat`，且固定 `goalVerified=false`、`searchResultVerified=false`；路由/配置/页面阶段失败 `route=FAIL` 并带 `searchStage/searchError`；专用执行失败保持 `route=DEDICATED`/`configState=DEDICATED_PRESENT`，通用执行失败保持 `route=GENERIC`/原 `configState`（均不改成 `FAIL` 或另一分支）；加载前失败 `configState=null`；取消/超时不改写成搜索失败；后续业务层不得改写上述两个固定字段 | J/I |
| E2-10 | 通用失败码映射 | 入口缺失/歧义、SetText 失败、Tap 失败、快照/包名防御失败 | `SEARCH_ENTRY_NOT_FOUND` / `SEARCH_ENTRY_AMBIGUOUS` / `SEARCH_SET_TEXT_FAILED` / `SEARCH_ENTRY_TAP_FAILED` / `SEARCH_PAGE_SNAPSHOT_UNAVAILABLE` / `SEARCH_TARGET_NOT_FOREGROUND`；不抛 `MACRO_*` 给上层 | J/I |
| E2-11 | 分支互斥 | 通用执行失败；专用解析失败；专用执行失败 | 均不尝试另一条路径；不重试；不换 method/通道 | I |
| E2-12 | 单次观察/单次匹配 | 正常搜索请求 | 观察 1 次、加载 1 次、Resolver 0/1 次、PageMatcher 0/1 次；无第二次观察 | I |
| E2-13 | `MacroBuilder` 既有行为不被改写 | 直接调用原 `buildSearchMedia` 传非空 `targetPackage`；专用 definition 非空 | 仍分别返回 `UNSUPPORTED_TARGET_PACKAGE` / `SEARCH_HELPER_UNSUPPORTED`；M5-C 测试保持不变 | J |
| E2-14 | `SearchConfigParser` 职责 | 传入已经 Validator 通过的当前页 AST；传入未校验的非法结构 | 只做类型化与必要防御；不做页面匹配、不扫描其他页、不实现第二套完整 Schema Validator | J |
| E2-15 | 取消/超时传播 | 在等待、动作、解析中取消；整体超时 | `CancellationException` 继续抛出；任务状态为 `CANCELLED`/`TIMEOUT`；部分动作可能已发生需记录 | J/I |
| E2-16 | E1-Q8 两种结果 | 若批准 `buildGenericSearch` 公开入口；若拒绝 | 批准：验证新入口与既有 `genericSearch()` 同输入同结果；拒绝：按 V2 §14.2 退路实现并附等价性测试 + 漂移风险记录 | J/I |
| E2-17 | 不改 M4 解析 | 用既有 M4 文本样例走统一入口 | `SearchMedia` 的 query/targetPackage 与旧行为一致；不修改 Parser 源码或测试预期 | I/R |
| E2-18 | 不破坏 M5-D 通用宏 | 非 SearchMedia 动作、通用搜索 2 步宏 | 既有构建/执行语义不变；通用分支不新增动作类型、不改 `DefaultMacroExecutor` | I/R |
| E2-19 | 日志字段与隐私 | 成功与失败搜索 | 记录 `targetPackage/route/configState/method/queryFormat/originalQuery/convertedQuery/step/duration/result`；不记录 Token/Cookie/完整 Extra 值集合；搜索词限长、无换行 | J |
| E2-20 | 生产装配 | `AppContainer` 装配 | 只创建一个 coordinator；复用既有 Loader/Builder/Executor；生产不引用 Mock；不新增第二动作队列 | I |

### 5.3 E2 T1 真机测试

| ID | 目的 | 操作/输入 | 预期 | 证据 |
|---|---|---|---|---|
| E2-T1-01 | 生产 Root Intent 通道与独立命令对比 | 从真实搜索配置出发，经生产 `SuRootShellGateway`（`su -c`）执行与央视频独立命令等价的 `am start` | 记录 UID/域、退出码、stdout/stderr；与已知 `adb shell su 0 runcon ...` 结果对照；不得用独立命令成功替代生产链路结论 | 日志、命令、截图、人工观察 |
| E2-T1-02 | 央视频 APP 通道 | 通过生产 APP `startActivity` 启动 `SearchActivity`，传 `search_key` | 成功=启动请求被接受；失败=明确异常；组件导出限制不得绕过；结果页只能人工观察 | 日志、截图 |
| E2-T1-03 | 通用分支正常/失败 | 在可编辑搜索框的真实页面（桌面搜索或专门测试页面）验证 `CONFIG_MISSING` 与 `CONFIG_INVALID` 路由 | `CONFIG_MISSING` 只执行 `Tap + SetText`，不提交；`CONFIG_INVALID` 不得执行；不得用央视频/银河奇异果的不可编辑搜索框反推通用能力已通过 | PageSnapshot、日志、截图 |
| E2-T1-04 | 目标包/前台一致性 | 当前在前台 A，显式请求 B | 返回 `SEARCH_TARGET_NOT_FOREGROUND`；不启动、不切换 B | 日志、截图 |

E2-T1 备注：

- E2 允许按任务书把 `DEEP_LINK` 后移；未实现字段必须明确拒绝或标记未支持，不能静默忽略后声称支持。
- 通用分支在两个目标影视应用上很可能在 `SetText` 阶段失败，这是已知能力上限；E2 测试应如实记录，不得因此放宽 `SetText` 安全检查或改为专用方法。
- 生产 `su -c` 路径、APP 通道、`--el/--ef`、`DPAD_CENTER` 提交效果均为待验证项；E2 不要求一次全部通过，但必须形成明确记录。

---

## 6. E3：拼音转换测试

### 6.1 范围与边界

E3 新增薄转换器（V2 §8.4 方案 A）：`DefaultSearchKeywordConverter` 实现 `SearchKeywordConverter`，逐字符处理：

- 汉字：调用现有 `PinyinMatcher.syllables(单字)` 的音节能力；
- 非汉字：原样保留，**不改大小写、不删除、不插分隔符**；
- 首字母：取音节首字符并大写；
- 全拼：音节小写拼接；
- 不修改 M4 `PinyinMatcher`，不新增第二套拼音库，不修改 `DefaultIntentParser`/`AppRegistry`。

必须区分的三类行为：

| 类别 | 内容 | 测试归属 |
|---|---|---|
| 现有能力 | `PinyinMatcher.syllables()`、`pinyinString()`、无声调、`ü→v`、多音字取首个读音、仅 `0x4E00..0x9FFF` 视为汉字、非汉字小写 | M4 既有测试 + 只读复用验证 |
| E3 新增逻辑 | 逐字符“汉字才转、非汉字原样”、首字母大写、失败码、长度检查、控制字符拒绝 | E3 JVM 测试 |
| 待用户验收/真机确认 | 多音字语义是否正确、首字母大小写是否符合目标应用、英文大小写是否被应用搜索接受 | 记录为现状/待确认，不擅自声称正确 |

### 6.2 E3 测试用例

| ID | 目的 | 输入/条件 | 预期 | 方式 |
|---|---|---|---|---|
| E3-01 | `ORIGINAL` 原样 | 中文、英文、数字、空格、标点、混合文本 | 不 trim、不改大小写、不删标点、不转换 | J |
| E3-02 | `PINYIN_FULL` 基本词 | 西游记 | `xiyouji` | J |
| E3-03 | `PINYIN_FULL` 混合 | 电影2026；ABC西游记；A-B 西游记 | `dianying2026`；`ABCxiyouji`；`A-B xiyouji` | J |
| E3-04 | `PINYIN_INITIALS` 基本词 | 西游记 | `XYJ` | J |
| E3-05 | `PINYIN_INITIALS` 混合 | 电影2026；ABC西游记；A-B 西游记 | `DY2026`；`ABCXYJ`；`A-B XYJ` | J |
| E3-06 | 大小写归一化 | 全拼与首字母分别断言 | 全拼为小写；首字母为大写；非汉字原始大小写保留 | J |
| E3-07 | 多音字现有行为 | 选择已知多音字词，如“重庆”“银行”等 | 输出与 `PinyinMatcher.syllables(单字).first()` 一致；记录为 pinyin4j 首读音，不宣称语义一定正确 | J |
| E3-08 | `ü → v` | 含“女”等 `ü` 词 | 输出 `nv` 等，与 M4 `WITH_V` 一致 | J |
| E3-09 | 非汉字内容 | 数字、标点、空格、emoji、`A-b` | 原样保留；emoji 按 BMP/代理对逐 Char 处理；不删除、不替换 | J |
| E3-10 | 中英文混合 | `ABC西游记` 等 | 仅汉字转拼音，英文大小写保留 | J |
| E3-11 | 空字符串/全空白 | `""`、`"   "` | `SEARCH_KEYWORD_EMPTY` | J |
| E3-12 | 控制字符 | 含 ISO 控制字符 | 转换前拒绝 `SEARCH_KEYWORD_INVALID`；不进入 pinyin4j | J |
| E3-13 | 转换后超长 | 转换后 >128 | `SEARCH_KEYWORD_TOO_LONG`；不截断 | J |
| E3-14 | VK 更严长度 | 转换后 >32 | `SEARCH_KEYWORD_TOO_LONG`；零点击（E4 联动） | J |
| E3-15 | 汉字范围外 | 扩展 A/B、兼容区、`〇` | 按非汉字原样保留；记录为已知限制，不静默“修正” | J |
| E3-16 | 转换失败 | 构造某汉字无音节/转换器返回失败 | `SEARCH_PINYIN_CONVERSION_FAILED`；不自动改用 `ORIGINAL` | J |
| E3-17 | 不依赖混合文本的 `pinyinString()` | 对混合文本调用转换器 | 不得直接对整串调用 `pinyinString()` 导致英文被小写；只对汉字音节复用 | J |
| E3-18 | M4 回归 | `PinyinMatcherTest` 原样运行 | 全部通过；不新增 M4 行为改动 | R |
| E3-19 | 不新增第二套拼音库 | 依赖检查 | `:tv` 不新增 TinyPinyin/HanLP 等 | J/静态检查 |
| E3-20 | GENERIC 不转换 | `route=GENERIC` | 固定使用原文；`queryFormat` 不参与通用分支 | I |

### 6.3 E3 的真机关系

- E3 本身是纯逻辑阶段；E3 完成不要求单独的真机“拼音输入成功”结论。
- 拼音转换是否被目标应用接受，必须在 E5/E6/E7 的真实 method 执行中记录：
  - GENERAL：`SetText` 后由应用实际反应判断（人工观察）；
  - VIRTUAL_KEYBOARD：按键大小写与实际输入以 T1 观察为准；
  - EXPLICIT_INTENT/DEEP_LINK：应用是否接受拼音关键词以结果页观察为准。
- 多音字行为与英文大小写行为如无项目负责人明确验收，只能记为“当前 pinyin4j 首读音/现状”，不得写成“语义正确”。

---

## 7. E4：虚拟键盘测试

### 7.1 范围与 T9 边界

V2 明确规定第一版 `VIRTUAL_KEYBOARD` 只支持**直接字符键盘**（26 键或其他一字符一按键布局），不支持 T9 多击、候选词、预测输入、中文 IME 候选栏。

因此本计划的 T9 测试目标是：

1. 验证 T9 语义无法通过当前键盘 Schema 表达；
2. 验证 T9 类配置被明确拒绝或运行时明确报告不支持；
3. 验证 T9 被拒绝时不进入字符输入，也不静默尝试 T9。

**T9 输入成功不是 E4/E5 的验收条件。** 若未来需要 T9，必须另行设计评审，不能在本阶段扩大范围。

### 7.2 键盘档案加载与 Schema 测试

| ID | 目的 | 输入/条件 | 预期 | 方式 |
|---|---|---|---|---|
| E4-01 | 默认档案加载 | `assets/键盘/<profileId>.json` 合法 | 成功加载；profileId 与文件主干一致 | J |
| E4-02 | 用户覆盖 | `filesDir/键盘/<profileId>.json` 同 ID 合法 | 整文件覆盖默认；不字段合并 | J |
| E4-03 | 用户文件损坏 | 用户同 ID 文件非法 | 明确失败；不回退默认 | J |
| E4-04 | 档案缺失 | 请求不存在的 profile | `SEARCH_KEYBOARD_PROFILE_NOT_FOUND` | J |
| E4-05 | JSON 格式错误 | 语法错误、重复键、尾随内容 | `SEARCH_KEYBOARD_PROFILE_INVALID` | J |
| E4-06 | 必填字段缺失 | 缺 `schemaVersion/packageName/layoutName/keys` 等 | 明确拒绝；不猜测默认值 | J |
| E4-07 | `schemaVersion` 非法 | `"1"`、`1.0`、`true`、2 | 拒绝；只接受 JSON 整数 `1` | J |
| E4-08 | `packageName` 不匹配 | 档案包名 ≠ 目标包 | `SEARCH_KEYBOARD_PACKAGE_MISMATCH`；零点击 | J |
| E4-09 | `layoutName`/`referenceWidth`/`referenceHeight` 边界 | 空、超长、0、负数、超 10000 | 明确拒绝 | J |
| E4-10 | `keys` 数量与键名 | 0 个、65 个、多字符键名、符号键名 | 明确拒绝 | J |
| E4-11 | 未知字段 | `t9MultiTapMs`、`candidateBar`、`deleteKey` 等 | `UNKNOWN_FIELD` 拒绝 | J |
| E4-12 | 坐标边界 | x/y 为 0、1、负数、>1、NaN、Infinity | 只接受 0.0～1.0 有限数值；越界拒绝 | J |
| E4-13 | `switchWaitMs` 约束 | 无 `switchKey` 但有 `switchWaitMs`；>5000 | 拒绝 | J |
| E4-14 | `submitButton` 约束 | `submit=true` 但无提交键 | `SEARCH_KEYBOARD_SUBMIT_KEY_MISSING`；零点击 | J |
| E4-15 | 文件大小/键数上限 | 超 256 KiB；键数超 64 | 明确拒绝 | J |
| E4-16 | 档案独立于页面配置 | 档案放在 `键盘/`，不放在 `辅助器/` | 页面扫描不把档案当页面配置 | J/I |

### 7.3 输入预检与动作序列测试

| ID | 目的 | 输入/条件 | 预期 | 方式 |
|---|---|---|---|---|
| E4-17 | 26 键逐字符输入 | 合成 26 键档案；关键词 `xiyouji` | 入口 Tap →（切换）→ 逐字符 Tap →（提交）；坐标/顺序正确 | J/I |
| E4-18 | 拼音首字母输入 | 关键词 `XYJ`；档案只有小写键 | 先精确查 `X` 失败后尝试 `x`；记录实际输入大小写需 T1 观察 | J |
| E4-19 | 大小写查找规则 | 档案有 `a`、有 `A`、两者都有 | 精确优先；相反大小写回退；不随机选择 | J |
| E4-20 | 缺键零点击 | 关键词含档案没有的字符 | `SEARCH_KEYBOARD_KEY_MISSING`，带字符与下标；不发生任何点击 | J |
| E4-21 | 不支持字符 | `-`、空格、中文标点、`*` 等 | 按缺键失败；不删除、不替换、不跳过 | J |
| E4-22 | 切换键 | `switchKey` 存在/不存在 | 存在时点击一次；`switchWaitMs` 优先于全局间隔，且只作用于切换后首字符前 | J/I |
| E4-23 | 提交键 | `submit=true` / `false` | true 点击档案提交按钮；false 不点击；不使用 `DPAD_CENTER`/系统 ENTER 代替 | J/I |
| E4-24 | 执行期字符 Tap 失败停止 | 第 N 个字符 Tap 失败，前面已有成功 Tap | `SEARCH_KEY_TAP_FAILED`；details 带 `charIndex/char/keyX/keyY/underlyingError`；立即停止；不重试、不退格、不清空输入框；**不保证输入框没有部分关键词** | J/I |
| E4-25 | 搜索动作序列上限（不是 Macro 上限） | 构造 35 步 `SearchActionRunner` 搜索动作序列（32 字符 + 入口 + 切换 + 提交）；33 字符 | 35 步搜索动作序列可构建并通过 ≤40 的搜索动作上限；**不是构建 35 步 Macro**，不得交给 `Macro.create` 的 20 步上限校验；既有 Macro 20 步限制保持不变；33 字符超 VK 关键词上限，零点击 | J |
| E4-26 | 尺寸来源唯一 | 注入假 `SearchDisplayMetricsProvider` 返回 1280×720 / 1920×1080 | 换算只用该尺寸；1.0 裁剪到 `dim-1`；不读 `referenceWidth/Height`、不调用 `getRealMetrics` | J |
| E4-27 | 尺寸不可用 | provider 返回不可用/≤0 | `SEARCH_DISPLAY_METRICS_UNAVAILABLE`；零点击；不回退 1920×1080 | J |
| E4-28 | 取消/超时 | 在等待或点击中取消；整体超时 | 取消继续抛出；超时按任务状态报告；details 标 `partialInputPossible=true`；允许已发生的部分输入保留；不自动清空、回滚或恢复页面 | J/I |
| E4-29 | 不重新观察/不重试 | 任一失败后 | 不调用 `PageObserver` 第二次、不换布局、不重试、不静默改用 GENERAL | I |
| E4-30 | T9 明确不支持 | 尝试构造 T9 多击语义：多字符键名、`t9MultiTapMs` 等 | Schema 拒绝或运行时明确报告 `keyboardLayoutUnsupported=t9`；在字符输入前失败；不进入字符输入，因此不存在部分关键词 | J |
| E4-31 | 页面-档案对应 | 页面引用 `keyboardProfile` | 只加载该页引用档案；profile 包名必须等于目标包；不跨页/多档案回退 | I |
| E4-32 | 运行时观察方式 | 键盘输入全过程 | 不使用 `uiautomator dump` 做运行时观察；坐标与页面状态依据现有 Accessibility 观察/人工证据 | J/源码核对 + T |
| E4-33 | 切换键点击失败 | `switchKey` 点击返回失败 | 立即停止；不输入任何字符；返回明确 Tap 失败；不换布局、不重试 | J/I |
| E4-34 | 按键间隔 | 入口、切换、字符、提交之间 | 除切换后使用 `switchWaitMs` 外，其余使用一次读取的全局间隔；间隔可取消；不阻塞线程 | J/I |

补充：

- 搜索动作序列上限（≤40）与既有 Macro 上限（≤20）是两个不同约束。E4-25 必须证明 35 步序列由 `SearchActionRunner` 生成并直接经 `MacroActionExecutor` 执行；任何把该序列包装成 `Macro` 的实现都会被 20 步上限拒绝，属于错误实现，不得因此放宽 Macro 限制。

### 7.4 E4 T1 真机测试

| ID | 目的 | 操作/输入 | 预期 | 证据 |
|---|---|---|---|---|
| E4-T1-01 | 真实页面键盘坐标采集 | 在 T1 搜索页采集入口、切换键、每个字符键、提交键 | 每项有截图、分辨率、点击结果；坐标只能 T1 实采 | 截图、记录表 |
| E4-T1-02 | 26 键全拼输入 | 真实应用搜索页；`xiyouji` | 按顺序点击；记录每个 Tap 结果与实际页面表现；不以点击成功等同输入正确 | 日志、截图、PageSnapshot |
| E4-T1-03 | 首字母输入 | 真实应用搜索页；`XYJ` | 记录大小写查找、实际输入、应用反应 | 日志、截图 |
| E4-T1-04 | 切换键/提交键 | 有 `switchKey`/`submitButton` 的真实页面；包含提交 Tap 失败场景 | 切换与提交按档案动作；失败明确；不尝试其他布局；提交 Tap 失败（情况 C）时关键词可能已输入完成并留在输入框，仅未完成提交，不自动清空/回滚 | 日志、截图、输入框实际状态 |
| E4-T1-05 | 缺键预检查失败（情况 A） | 关键词含档案未登记字符；尚未发生任何点击 | `SEARCH_KEYBOARD_KEY_MISSING`；不执行入口/切换/字符/提交任何点击；不开始输入，不存在部分关键词；记录失败字符与下标 | 日志、截图（未发生点击） |
| E4-T1-06 | 时序测量 | 32 字符、默认 300ms、`switchWaitMs` 最高 5000ms | 记录单 Tap 耗时、总耗时、是否接近 15s、失败位置；只记录，不擅自放宽限制 | 计时记录 |
| E4-T1-07 | 执行期字符 Tap 失败/部分输入（情况 B） | 前 N-1 个字符 Tap 已成功，第 N 个字符 Tap 失败（如坐标不可用/注入失败） | 立即停止；`SEARCH_KEY_TAP_FAILED`；不重试、不退格、不清空；允许输入框保留前面已输入的部分关键词；测试只验证失败位置与停止语义，不要求页面恢复或无部分输入 | 日志、截图、输入框实际状态记录 |
| E4-T1-08 | 取消/整体超时/部分输入（情况 D） | 字符输入过程中取消或整体超时 | 任务状态为 `CANCELLED`/`TIMEOUT`；details 标记 `partialInputPossible=true`；允许部分输入保留；不自动清理或恢复页面 | 日志、任务状态、截图 |

E4 验收要点：

- 真实坐标必须通过 T1 采集；未采集的坐标只能为 TODO，不能作为正式资产。
- 缺键预检查失败与执行期 Tap 失败必须分开验收：前者零点击；后者立即停止但允许已成功 Tap 留下部分输入，不得把“无半截关键词”作为执行期失败的验收条件。
- 若 32 字符时序逼近 15s，记录数据并报告；不得自动增加动态超时或扩大 M5-D 通用动作能力。
- T9 只验证“明确不支持/拒绝”，不要求 T9 输入成功；T9 在点击前被拒绝时不产生部分输入。

---

## 8. E5：专用搜索配置与执行方式测试

> E5 同时覆盖四种专用方式的配置校验、JVM 执行契约与 T1 真实通道。Root 是执行通道，不是第五种 method。

### 8.1 配置校验测试

| ID | 目的 | 输入/条件 | 预期 | 方式 |
|---|---|---|---|---|
| E5-CFG-01 | 四种 method 最小合法配置 | GENERAL / EXPLICIT_INTENT / DEEP_LINK / VIRTUAL_KEYBOARD | 均通过 Validator（其他字段合法时）；不出现“包级唯一 Search”限制 | J |
| E5-CFG-02 | `method` 缺失/非法 | 缺 method；`ROOT`；`GENERIC`；未知值 | 拒绝；Root/Generic 不是 method | J |
| E5-CFG-03 | `queryFormat` 默认/非法 | 缺省；`ORIGINAL/PINYIN_INITIALS/PINYIN_FULL`；未知值 | 缺省为 ORIGINAL；未知值拒绝 | J |
| E5-CFG-04 | 不适用字段严格拒绝 | GENERAL 出现 `execution/intent/deepLink/keyboardProfile`；VK 出现 `execution/intent/deepLink`；Intent/DeepLink 出现 `entry/submit` 等 | 出现即拒绝，不静默忽略 | J |
| E5-CFG-05 | `entry` 校验 | 缺失、非 object、非 number、越界、NaN/Infinity | 拒绝；只接受 0.0～1.0 有限数值 | J |
| E5-CFG-06 | `intent`/`extras` 校验 | 缺 component；component 不以目标包开头；含 `/`、空白、控制字符；extras 超 16、key 非法/重复、type 非法、value 非字符串 | 明确拒绝；不执行；不跳过非法 extra | J |
| E5-CFG-07 | Extra 类型与占位符 | 非 string 含 `{keyword}`；无任何含 `{keyword}` 的 string；int/long/boolean/float 非法字面量 | 加载期或执行期明确失败；不静默转 string | J |
| E5-CFG-08 | Deep Link 校验 | 缺 `{keyword}`、无 scheme、模板 >2048、空白/控制字符；packageName 非法或与目标包不等 | 拒绝；不在运行时启动 | J |
| E5-CFG-09 | 长度边界 | Extra 模板 256/257；最终值 512/513；URI 模板 2048/2049；最终 URI 4096/4097；搜索动作序列 40/41 | 边界内通过、边界外失败；不截断；搜索动作序列上限不是既有 Macro 的 20 步上限，二者不得混用 | J |
| E5-CFG-10 | 未知字段/重复键 | 任意层未知字段；同页重复 Search 键 | 未知字段拒绝；重复键 `JSON_DUPLICATE_KEY` | J |
| E5-CFG-11 | 页面级选源 | 用户同键整文件替换默认；损坏用户文件 | 只替换该页；损坏时明确失败，不回退默认 | J/I |

### 8.2 GENERAL 测试

| ID | 目的 | 输入/条件 | 预期 | 方式 |
|---|---|---|---|---|
| E5-GEN-01 | 正常执行 | 唯一命中、entry 合法、`submit=false` | 步骤：Tap(entry) → SetText(converted)；无提交键 | J/I |
| E5-GEN-02 | 提交 | `submit=true` | 末尾 `PressKey(DPAD_CENTER)`；断言不是 ENTER | J/I |
| E5-GEN-03 | 关键词转换 | `queryFormat` 三种格式 | 送入 SetText 的文本符合 E3；不二次转换 | J/I |
| E5-GEN-04 | 入口点击失败 | entry Tap 明确失败 | `SEARCH_ENTRY_TAP_FAILED`；停止，不继续 SetText | J/I |
| E5-GEN-05 | SetText 失败 | 焦点不在输入框/不可编辑/拒绝 | `SEARCH_SET_TEXT_FAILED`；停止，不提交 | J/I |
| E5-GEN-06 | 提交失败 | DPAD_CENTER 失败 | `SEARCH_SUBMIT_FAILED`；不重试 | J/I |
| E5-GEN-07 | 焦点就绪/等待 | 点击后 300ms 内焦点未就绪的真实页面 | 记录为 T1 事实；不新增“等待条件”字段、不闭环观察；失败即报告 | T |

### 8.3 EXPLICIT_INTENT 测试

| ID | 目的 | 输入/条件 | 预期 | 方式 |
|---|---|---|---|---|
| E5-EI-01 | APP 通道正常 | 合法 component/extras；`execution=APP` | 构造 ComponentName、NEW_TASK、按 type putExtra；启动请求被接受；不检查页面 | J/I |
| E5-EI-02 | ROOT 通道正常 | 合法 component/extras；`execution=ROOT` | 固定 argv：`runcon u:r:shell:s0 am start -n ...`；按 `--es/--ei/--el/--ez/--ef` 传参；检查退出码/输出 | J/I |
| E5-EI-03 | 组件缺失/导出限制 | ActivityNotFound/SecurityException/不存在 | 明确失败；不改组件导出、不绕过权限 | J/T |
| E5-EI-04 | 参数错误 | component 不属于目标包；extras 重复/非法/类型转换失败 | 执行前失败；不跳过 extra；不启动 | J |
| E5-EI-05 | 目标包限制 | 显式 targetPackage ≠ 前台包；component 前缀不符 | 拒绝；不启动、不跨应用搜索 | J/I |
| E5-EI-06 | 启动失败特征 | `am start` 输出 `Error:`/`does not exist`/`Permission Denial`/`AVC: denied` | `SEARCH_INTENT_LAUNCH_FAILED` / `SEARCH_ROOT_SELINUX_DENIED` 等明确失败 | J |
| E5-EI-07 | top-most Warning | 输出 `Warning: Activity not started, intent has been delivered to currently running top-most instance.` | 视为启动请求被接受；不重试 | J |
| E5-EI-08 | 通道固定 | APP 失败；ROOT 失败 | 不切换到另一通道；不尝试 Deep Link | J/I |
| E5-EI-09 | API 25 Extra 类型 | `--el` / `--ef` | 若 T1 不支持，明确记录并失败；不静默降级为 string | J/T |

### 8.4 DEEP_LINK 测试

| ID | 目的 | 输入/条件 | 预期 | 方式 |
|---|---|---|---|---|
| E5-DL-01 | 模板替换 | 含 `{keyword}` 的合法 URI 模板 | 替换全部占位符；只编码关键词，不对模板静态部分二次编码 | J |
| E5-DL-02 | 特殊字符编码 | 关键词含中文、空格、`&`、`=`、`?`、`#` | 使用 `Uri.encode`；最终 URI 合法；不手动拼接未编码值 | J |
| E5-DL-03 | APP 通道 | `execution=APP` | `Intent(ACTION_VIEW, uri)` + `setPackage(targetPackage)` + NEW_TASK；启动请求被接受 | J/I |
| E5-DL-04 | ROOT 通道 | `execution=ROOT` | `am start -a android.intent.action.VIEW -d <uri> -p <package>`；固定 argv；不拼接 shell | J/I |
| E5-DL-05 | 包名限制 | 省略 packageName；显式等于 targetPackage；显式不等 | 省略时用 targetPackage；相等允许；不等加载期/运行时拒绝 | J |
| E5-DL-06 | URI 非法 | 无 scheme、超长、控制字符、编码异常 | `SEARCH_DEEP_LINK_URI_INVALID`；不启动 | J |
| E5-DL-07 | 目标 Activity 不存在 | 无处理应用/启动失败 | 明确失败；不尝试其他 method/通道 | J/T |
| E5-DL-08 | 长度边界 | 模板 2048/2049；最终 URI 4096/4097 | 边界内通过、边界外失败；不截断 | J |

### 8.5 VIRTUAL_KEYBOARD 测试

| ID | 目的 | 输入/条件 | 预期 | 方式 |
|---|---|---|---|---|
| E5-VK-01 | 配置引用 | 页面 `keyboardProfile` 合法 | 只加载该档案；profile ID 与文件名匹配 | J/I |
| E5-VK-02 | 入口与键盘 | entry + 可选 switch + 字符 + 可选提交 | 顺序符合 V2 §6.4；不插入未配置动作 | J/I |
| E5-VK-03 | 字符映射 | 全拼/首字母/数字 | 每字符查到按键；缺键零点击 | J |
| E5-VK-04 | 提交 | `submit=true` | 点击档案 `submitButton`；失败 `SEARCH_SUBMIT_FAILED` | J/I |
| E5-VK-05 | 缺键预检查失败（情况 A） | 关键词含档案未登记且无大小写回退的字符 | `SEARCH_KEYBOARD_KEY_MISSING`；预检在入口/切换/字符/提交任何点击之前完成并失败；零点击；不产生部分输入 | J/I |
| E5-VK-06 | 不重新观察 | 执行过程中 | 不调用页面观察、不重新匹配、不动态修改宏计划 | I |
| E5-VK-07 | 与 E4 联动 | 使用 E4 通过 T1 验收后的档案/坐标 | 只验证执行链路；坐标有效性属 E4 T1 | I/T |
| E5-VK-08 | 执行期字符 Tap 失败（情况 B） | 入口/切换成功后，第 N 个字符 Tap 失败 | 立即停止；`SEARCH_KEY_TAP_FAILED`；不重试、不退格、不清空；允许已成功 Tap 留下部分关键词；不要求页面恢复 | J/I |
| E5-VK-09 | 提交 Tap 失败（情况 C） | 全部字符 Tap 已成功，提交 Tap 失败 | `SEARCH_SUBMIT_FAILED`；关键词可能已完整留在输入框但未提交；不自动清空、回滚或重试 | J/I |
| E5-VK-10 | 取消/整体超时（情况 D） | 等待或字符输入中取消；整体超时 | 取消继续抛出；超时按任务状态报告；details 标 `partialInputPossible=true`；允许部分输入保留；不自动清理或恢复页面 | J/I |

补充：

- `SEARCH_KEYBOARD_KEY_MISSING` 与 `SEARCH_KEY_TAP_FAILED` 必须分开验证：前者零点击、无部分输入；后者可能已有部分输入，不得要求“回滚”“清空”或“无半截关键词”。
- 提交 Tap 失败使用 V2 错误码表中的 `SEARCH_SUBMIT_FAILED`，不得与字符 Tap 的 `SEARCH_KEY_TAP_FAILED` 混用；V2 §6.4 对“任一 Tap”的概括表述以 §12.2 的专门提交错误码为准。
- 取消/超时保留 `CANCELLED`/`TIMEOUT` 任务状态，不转换成搜索失败；`partialInputPossible=true` 只表示可能存在部分输入，不表示已回滚页面。

### 8.6 专用方式隔离测试

| ID | 断言 | 预期 |
|---|---|---|
| E5-X-01 | 一个页面只使用自己配置的 method | 其他页面的 method 不参与 |
| E5-X-02 | 专用方式失败 | 不自动尝试其他 method |
| E5-X-03 | APP 通道失败 | 不自动切 ROOT |
| E5-X-04 | ROOT 通道失败 | 不自动切 APP |
| E5-X-05 | Root 是否被写成 method | 不得存在 `method=ROOT`；Root 只是 `execution` |
| E5-X-06 | GENERIC 是否被写成 method | 不得存在 `method=GENERIC`/`AUTO` |
| E5-X-07 | 应用专用 Activity/坐标/Extra 是否硬编码在 Kotlin | 不得硬编码；只来自 JSON 配置 |
| E5-X-08 | `MacroBuilder` 旧 `targetPackage` 拒绝是否被测试覆盖 | 直接调用仍拒绝；新路径必须在进入前证明前台一致 |

### 8.7 Root 执行前置检查与参数边界测试

> 适用于 `EXPLICIT_INTENT` / `DEEP_LINK` 的 `execution=ROOT`。以下用例使用可记录调用的 `RecordingRootShellGateway`（记录 `checkAvailability()`、`hasCommand(name)`、`execute(argv, timeoutMs)` 的顺序与参数）和假启动器；**每个用例都必须断言实际调用序列**，不能只凭最终 `am start` 成功或失败推断前置检查是否正确。
>
> 执行期 Root 前置检查失败属于**专用搜索执行失败**：结果 `success=false`，`route=DEDICATED`、`configState=DEDICATED_PRESENT`，并带对应 `SEARCH_ROOT_*` 错误码；不得把 `route` 改成 `FAIL`（`FAIL` 只用于路由/配置/页面阶段失败），也不得进入 `GENERIC`。

| ID | 场景/输入（Gateway 替身） | 预期结果 | 调用顺序断言 | 方式 |
|---|---|---|---|---|
| E5-RC-01 | Root 不可用：`checkAvailability()` 返回非 `AVAILABLE` 的不可用状态（如 `SU_NOT_FOUND`） | `route=DEDICATED`（执行期失败不改变路由）；`SEARCH_ROOT_UNAVAILABLE`；不执行启动命令 | 仅 `checkAvailability()` 1 次；`hasCommand` 0 次、`execute` 0 次 | J/I |
| E5-RC-02 | Root 被拒绝/授权失败：`checkAvailability()` 返回 `DENIED` | `route=DEDICATED`（执行期失败不改变路由）；`SEARCH_ROOT_PERMISSION_DENIED`；不执行启动命令 | 仅 `checkAvailability()` 1 次；`hasCommand` 0 次、`execute` 0 次 | J/I |
| E5-RC-03 | `su` 不存在：`checkAvailability()` 明确返回 `SU_NOT_FOUND` | `route=DEDICATED`（执行期失败不改变路由）；`SEARCH_ROOT_UNAVAILABLE`；不执行启动命令 | 仅 `checkAvailability()` 1 次；`hasCommand` 0 次、`execute` 0 次；若实现另有 `su` 检查，也必须在此步失败 | J/I |
| E5-RC-04 | Root 状态未知：`checkAvailability()` 返回 `UNKNOWN`；或 `checkAvailability()` 抛出异常 | `route=DEDICATED`（执行期失败不改变路由）；`SEARCH_ROOT_UNAVAILABLE`；不执行启动命令 | `checkAvailability()` 1 次；`hasCommand` 0 次、`execute` 0 次；异常不得吞掉为成功 | J/I |
| E5-RC-05 | `am` 命令不存在：availability `AVAILABLE`，`hasCommand("am")` 返回 `false` | `route=DEDICATED`（执行期失败不改变路由）；`SEARCH_ROOT_COMMAND_NOT_FOUND`；不执行启动命令 | 顺序：`checkAvailability()` → `hasCommand("am")`；`execute` 0 次；不得先执行 `runcon ... id` 探测 | J/I |
| E5-RC-06 | UID 不为 0：探测 `execute(["runcon","u:r:shell:s0","id"])` 返回 stdout 无 `uid=0`（如 `uid=2000`） | `route=DEDICATED`（执行期失败不改变路由）；`SEARCH_ROOT_PERMISSION_DENIED`；拒绝执行实际 Root 操作 | `checkAvailability()` → `hasCommand("am")` → `execute(probe)`；实际 `am start` 0 次 | J/I |
| E5-RC-07 | SELinux domain 不符合要求：探测 stdout 含 `uid=0` 但域不是 `u:r:shell:s0`（如 `u:r:untrusted_app:s0`），或 stderr 含 SELinux 拒绝特征 | `route=DEDICATED`（执行期失败不改变路由）；`SEARCH_ROOT_SELINUX_DENIED`；拒绝执行实际 Root 操作 | 同 E5-RC-06；实际 `am start` 0 次 | J/I |
| E5-RC-08 | 所有检查通过：availability `AVAILABLE`、`hasCommand("am")=true`、探测 stdout 含 `uid=0` 且域为 `u:r:shell:s0` | 允许进入实际 Root 操作；成功时 `route=DEDICATED`、`configState=DEDICATED_PRESENT`；最终结果按实际 `am start` 退出码/输出映射；成功也不等于搜索成功 | 严格顺序且各 1 次：`checkAvailability()` → `hasCommand("am")` → `execute(probe)` → `execute(actual am start)`；probe 必须在 actual 之前 | J/I |
| E5-RC-09 | 前置检查成功后再次执行 | 成功缓存生效；第二次不重复执行不必要的检查，直接进入实际 Root 操作 | 第一次完整序列；第二次仅 `execute(actual am start)`（或仅保留实现明确的必要操作），`checkAvailability()`、`hasCommand("am")`、`runcon id` 探测均不再调用；记录缓存命中 | J/I |
| E5-RC-10 | 前置检查失败后再次执行（含成功缓存后实际执行失败） | 失败或执行失败必须清除成功缓存；第二次重新执行检查，不得直接 `am start` | 第一次在失败步骤停止或在实际 Root 操作失败；第二次从 `checkAvailability()` 重新开始，按 `hasCommand("am")` → probe 顺序重复检查；不得跳过失败检查 | J/I |
| E5-RC-11 | argv 数量超过 64：构造 65 个 argv 元素 | `route=DEDICATED`（执行期失败不改变路由）；明确失败；在调用 `RootShellGateway.execute()` **之前**拒绝；不执行启动命令 | `execute()` 0 次；`checkAvailability`/`hasCommand` 可按前置检查顺序发生，但不得调用 `execute()`；错误码按 V2/E2 最终定义记录，不得用总长错误码冒充数量错误 | J |
| E5-RC-12 | 任一单个参数长度超过 4096：构造 4097 字符的单个参数 | `route=DEDICATED`（执行期失败不改变路由）；明确失败；在调用 `execute()` **之前**拒绝；不截断 | `execute()` 0 次；`checkAvailability`/`hasCommand` 可按前置检查顺序发生，但不得调用 `execute()`；字段更严上限（Extra/URI 等）仍优先 | J |
| E5-RC-13 | 引用拼接后命令总长超过 16384 | `route=DEDICATED`（执行期失败不改变路由）；`SEARCH_ROOT_COMMAND_TOO_LONG`；在调用 `execute()` **之前**拒绝；不截断 | `execute()` 0 次；使用与 Gateway 相同的引用规则做纯长度计算；不得先拼接执行 | J |

补充：

- E5-RC-01～E5-RC-10 必须通过调用日志证明三项前置检查的顺序与停止位置；`am start` 最终失败不能反向证明前置检查正确。
- V2 的 `RootShellAvailability` 没有单独的“Root 不可用”枚举；E5-RC-01 与 E5-RC-03 分别验证“通道整体不可用”和“`su` 缺失”两种输入构造，预期均为 `SEARCH_ROOT_UNAVAILABLE`，但两个场景必须独立记录，不得合并。
- 本节所称“Gateway 未被调用”特指 `RootShellGateway.execute(argv, timeoutMs)` 未被调用；`checkAvailability()` 与 `hasCommand()` 属于前置检查，按 E5-RC-01～E5-RC-10 的序列规则记录，不得混淆。
- E5-RC-11～E5-RC-13 若先执行前置检查，仍必须遵守 E5-RC-08 的顺序；参数边界拒绝必须发生在 `execute()` 之前，不得先发出启动命令再报错。
- 表中 `route/configState` 属集成层断言；若某用例只在 `RootSearchIntentLauncher` 单测层验证错误码与调用序列，必须另在 coordinator 集成层补充 `route=DEDICATED`/`configState=DEDICATED_PRESENT` 断言。
- 成功缓存与失败清除策略必须与既有按键注入器的 `verified` 策略一致：成功缓存、失败清除重检；不得把一次失败永久缓存为“已检查”，也不得在失败后继续执行实际启动。
- V2 §10.4 只对命令总长给出 `SEARCH_ROOT_COMMAND_TOO_LONG`；argv 数量与单参数长度超限的专用错误码尚未在 V2 错误码表中单列。E5-RC-11/12 先以“Gateway 零调用 + 明确失败”为硬性验收点，具体错误码留待 E2 与 V2 评审确认，不得自行发明新错误码。
- V2 §10.2 没有为“探测 stdout 的域不是 `u:r:shell:s0` 且 stderr 无 SELinux 特征”单列错误码；E5-RC-07 暂按 `SEARCH_ROOT_SELINUX_DENIED` 记录，具体映射待 E2/V2 评审确认，不自行新增错误码。

### 8.8 E5 T1 真机测试

| ID | 目的 | 操作/输入 | 预期 | 证据 |
|---|---|---|---|---|
| E5-T1-01 | GENERAL 真机 | 真实页面、合法 entry、`submit=false/true` | Tap 聚焦、SetText、可选 DPAD_CENTER；记录焦点是否就绪、是否提交；点击成功不等于输入正确 | 截图、日志 |
| E5-T1-02 | EXPLICIT_INTENT APP | 央视频真实组件/Extra（或已确认测试应用） | 启动请求被接受/明确失败；结果页人工观察 | 截图、日志 |
| E5-T1-03 | EXPLICIT_INTENT ROOT | 生产 `SuRootShellGateway` 从配置驱动执行 | 记录前置检查链（availability → `am` 存在 → `runcon ... id`）的实际结果与顺序，以及 UID/域/退出码/stdout/stderr；与独立命令对照；不改 SELinux | 日志、命令记录 |
| E5-T1-04 | DEEP_LINK | 可用真实/测试 URI | 启动请求被接受/明确失败；不检查结果页 | 截图、日志 |
| E5-T1-05 | VIRTUAL_KEYBOARD | 真实键盘档案 | 逐字符点击、可选提交；记录实际页面表现与耗时 | 截图、日志、计时 |
| E5-T1-06 | 通道失败不降级 | 故意让 APP/ROOT 失败 | 不切换通道、不换 method；明确失败 | 日志 |
| E5-T1-07 | 配置驱动完整链 | Loader → HelperResolver（内部 PageMatcher）→ Coordinator → 执行 | 配置选择与执行一致；无手工命令替代生产链路 | 日志、PageSnapshot |
| E5-T1-08 | 长度/超时实测 | 长 Extra/URI、Root 命令链、VK 动作数 | 记录实际耗时、长度、失败位置；不擅自放宽全部上限 | 记录表 |

---

## 9. E6：银河奇异果完整流程测试

### 9.1 进入 E6 的前置条件（缺一不可）

1. 项目负责人已确认银河奇异果**真实安装包名**；占位 `com.qiyi.video` 已替换；所有同步位置（页面目录、键盘档案 `packageName`、`intent.component`、`deepLink.packageName`）一致。
2. 已完成 T1 搜索能力调查：入口、Activity/Extra/Deep Link、搜索框形态、键盘类型、提交方式、搜索结果页特征。
3. 已采集真实页面快照：搜索入口页、搜索页、搜索结果页、详情页、选集/播放页（按实际应用流程）。
4. 已准备该应用页面级 Search/Targets/Player 配置及键盘档案（如使用 VK），均来自真实采集。
5. Targets/Player 与结果识别能力按 E5/M5-G 的交付状态确认；未交付则 E6 只能验收搜索段，不能宣称完整业务目标通过。

**在上述条件满足前，E6 全部用例标记“未开始/阻塞”，不得用占位包名或编造数据预填。**

如完整流程需要银河奇异果处于前台，应由既有 `LaunchApp` 意图或人工前置启动完成；`SearchMedia` 本身不得自动启动应用，也不得改写用户意图。

### 9.2 完整流程测试用例

流程：

```text
用户 SearchMedia 请求
  -> 获取当前页面
  -> 解析目标应用
  -> 加载页面配置
  -> 匹配当前页面
  -> 选择 Search Helper
  -> 执行搜索入口
  -> 拼音转换
  -> 输入关键词
  -> 提交搜索
  -> 识别搜索结果
  -> 选择目标
  -> 播放目标内容
```

| ID | 目的 | 输入/条件 | 预期 | 方式 |
|---|---|---|---|---|
| E6-01 | 正常搜索 | 已确认真实应用、当前页唯一命中、合法 Search 配置 | 搜索动作按配置完成；记录结果页是否出现（人工观察） | T |
| E6-02 | 不同关键词 | 至少两个合法关键词 | 分别执行；失败/成功均记录；不自动换关键词 | T |
| E6-03 | 全拼关键词 | `queryFormat=PINYIN_FULL` 的配置与词表 | 转换值正确送入执行；结果人工观察 | T/J |
| E6-04 | 首字母关键词 | `queryFormat=PINYIN_INITIALS` | 转换值正确；大小写实际表现记录 | T/J |
| E6-05 | 搜索结果不存在 | 无结果关键词 | Enhanced Search 仍可能“执行完成”；结果页人工观察为空；不得声称目标达成 | T |
| E6-06 | 搜索结果选择 | 结果页存在目标/非目标项 | 按 Targets 配置选择；记录选择动作成功与页面实际变化 | T |
| E6-07 | 目标内容播放 | 已进入目标详情/播放 | 按 Player 配置选集/播放；记录实际播放状态（人工验证） | T |
| E6-08 | 搜索入口失败 | 入口点击失败/找不到 | 明确失败；不尝试其他 method；不重试 | T/J |
| E6-09 | 输入预检失败（情况 A） | VK 关键词含档案未登记字符、档案缺失/无效、缺提交按钮等点击前可判定错误 | 在入口/切换/字符/提交任何点击前明确失败；`SEARCH_KEYBOARD_KEY_MISSING` / 档案错误码；不产生部分输入；GENERAL 的 SetText 失败按 E5-GEN-05 单独记录，不混入 VK 部分输入语义 | T/J |
| E6-10 | 提交失败（情况 C） | VK `submitButton` 或 GENERAL `DPAD_CENTER` 失败 | `SEARCH_SUBMIT_FAILED`；不重试；若关键词已输入完成，可能仍留在输入框，不描述为自动清空或回滚 | T/J |
| E6-11 | 页面变化 | 搜索入口点击后页面变化/加载慢 | 非闭环设计不重新观察；按固定间隔执行；失败即报告；记录是否因等待不足失败 | T |
| E6-12 | 当前页无 Search Helper | `CONFIG_LOADED` 且唯一命中页未声明 `helpers.search` | 进入 `GENERIC`（`PAGE_HELPER_ABSENT`）；不跨页借用；若页面零命中/冲突则按 V2 失败 | T/J |
| E6-13 | 配置缺失 | 包级 `CONFIG_MISSING` | `route=GENERIC`、`configState=PACKAGE_CONFIG_MISSING`；不调用 HelperResolver/PageMatcher | T/J |
| E6-14 | 配置无效 | `CONFIG_INVALID` | `route=FAIL`、`configState=CONFIG_INVALID`；`SEARCH_CONFIG_INVALID`；不进入通用 | T/J |
| E6-15 | 目标包不一致/未安装 | 显式目标包 ≠ 前台包；未安装 | `route=FAIL`、`configState=null`（配置尚未加载）；对应失败码；不自动启动其他应用 | T/J |
| E6-16 | 完整目标 | 搜索、结果、选择、播放全链路 | 只有结果出现 + 目标选择 + 实际播放均有证据时，才可判整体目标通过 | T |
| E6-17 | 执行期输入失败/部分输入（情况 B） | 前面若干字符 Tap 已成功，第 N 个字符 Tap 失败 | 立即停止；`SEARCH_KEY_TAP_FAILED`；不重试、不退格、不清空；允许部分关键词保留，不要求页面恢复 | T/J |
| E6-18 | 取消/整体超时（情况 D） | 搜索过程中取消或整体超时 | 任务状态为 `CANCELLED`/`TIMEOUT`；details 标 `partialInputPossible=true`；允许部分输入保留；不自动清理或恢复页面 | T/J |

### 9.3 E6 分层判定

| 层级 | 判定内容 | 证据 | 不能替代 |
|---|---|---|---|
| E6-L1 | Enhanced Search 搜索动作完成 | 宏/动作日志、PageSnapshot、启动结果 | 搜索结果出现 |
| E6-L2 | 搜索结果页出现且识别成功 | 人工观察 + 结果页快照/截图 | 目标选择成功 |
| E6-L3 | 目标项选择成功 | 选择动作记录 + 页面变化 | 播放成功 |
| E6-L4 | 播放动作成功 | 播放页/播放状态人工观察 | 整体目标已验证 |
| E6-L5 | 整体目标已验证 | L2+L3+L4 证据齐全 | 任何单一 `success=true` |

E6 验收结论必须逐层写清楚；打开搜索页不等于完整目标成功；Enhanced Search 本身不负责 L2～L5。

- L2～L5 的业务验证由 Targets/Player 或人工证据独立表达，但不得改写 Enhanced Search 结果中的 `goalVerified`/`searchResultVerified`；这两个字段在 Enhanced Search 成功结果中始终为 `false`，也不得被当作 L2～L5 的达成依据。

---

## 10. E7：央视频第二应用验证

### 10.1 已知事实与边界

| 项 | 内容 |
|---|---|
| 包名 | `com.newtv.cboxtv` |
| Activity | `com.newtv.cboxtv.plugin.search.SearchActivity` |
| Extra | `search_key`（string） |
| 独立命令测试 | `adb shell su 0 runcon u:r:shell:s0 am start -n com.newtv.cboxtv/com.newtv.cboxtv.plugin.search.SearchActivity --es search_key xiyouji` |
| `XYJ` / `xiyouji` | 结果页出现《西游记》（人工观察） |
| 中文“西游记” | 未得到搜索结果（原因未确定） |

边界：

- 独立命令测试只证明该 Activity/Extra 在该测试方式下可用；**不证明生产 APP/ROOT 通道已经通过**。
- 生产 `SuRootShellGateway` 的 `su -c` 路径必须单独测试；`su -c` 与 `su 0 runcon` 是否等价尚未验证。
- 普通 APP `Context.startActivity()` 的可用性取决于组件导出状态，尚未验证；不得修改组件的导出属性。

### 10.2 E7 测试用例

| ID | 目的 | 操作/输入 | 预期 | 方式 |
|---|---|---|---|---|
| E7-01 | APP 通道 `XYJ` | 生产 APP `startActivity` + `search_key=XYJ` | 启动请求被接受或明确失败；不把异常吞掉；结果页人工观察 | T |
| E7-02 | APP 通道 `xiyouji` | 同上 | 启动请求被接受或明确失败；记录结果 | T |
| E7-03 | 生产 ROOT 通道 `XYJ` | 配置驱动 `RootSearchIntentLauncher` → 生产 `SuRootShellGateway`（`su -c`） | 记录 UID/域/退出码/stdout/stderr；与独立命令对照；不自动改用 APP | T |
| E7-04 | 生产 ROOT 通道 `xiyouji` | 同上 | 同上 | T |
| E7-05 | 中文关键词实际表现 | `search_key=西游记`（APP/ROOT 分别如有条件） | 记录实际结果；不得断言应用不支持中文或编码问题；原因未确定则记录未确定 | T |
| E7-06 | 配置驱动完整链 | Loader → HelperResolver（内部 PageMatcher）→ EnhancedSearchCoordinator → Root/APP 通道 | 配置选择、目标包、组件、Extra 一致；不以手工命令替代生产链 | T |
| E7-07 | 目标包限制 | 显式 targetPackage ≠ 前台包；目标包错误 | 失败；不启动、不跨应用操作 | T/J |
| E7-08 | 通道失败不降级 | APP/ROOT 单独失败 | 不切换通道；不尝试其他 method；明确失败 | T |
| E7-09 | 搜索结果识别/后续选择 | 结果页出现后，按 Targets/Player 能力执行 | 有配置/能力则记录选择与播放；未交付或不可用则标记未验证，不伪造成功 | T |
| E7-10 | 证据归档 | 上述测试 | 保存日志、截图、PageSnapshot、人工观察记录；标注独立命令 vs 生产链路 | T |

### 10.3 跨应用复用判定

E7 通过的必要条件：

1. 央视频使用与银河奇异果**同一套** Enhanced Search 路由、执行器与配置 Schema，只为央视频增加配置，不为它修改通用执行器或新增 Kotlin 专用分支。
2. 至少一种生产执行通道（APP 或 ROOT）在真实 T1 上得到可复现结果；另一种通道若不可用，必须有明确原因与证据。
3. 若央视频需要当前不支持的 method/键盘能力，应记录为配置/能力缺口，提交设计评审；不得在本阶段私自扩展 V2。
4. 中英文关键词差异、`XYJ`/`xiyouji` 可用性、中文无结果现象均按实际记录，不与“生产链路通过”混写。

E7 不强制要求央视频完成选片/播放（V2 §15）；若测试结果识别/选择，属条件验证，不能替代搜索通道验收。

---

## 11. 回归测试

> 回归的目标是证明 M5-E 没有破坏 M4～M5-D 已验收能力，不是重新设计这些模块的测试体系。

| ID | 回归对象 | 测试内容 | 方式 |
|---|---|---|---|
| RG-01 | M4 IntentParser | 既有文本样例仍解析为相同 `VoiceIntent`；`SearchMedia` 的 query/targetPackage 不被改写 | J/R |
| RG-02 | M4 PinyinMatcher | `PinyinMatcherTest` 原样通过；不改变语义、阈值、大小写/汉字范围行为 | J/R |
| RG-03 | M5-A 页面观察 | `PageSnapshot` 结构、稳定性、`activity=null` 现状、无障碍服务未启用/未连接错误不变 | J + T1 关键项 |
| RG-04 | M5-B Loader/Validator/PageMatcher | 既有 Schema v1 校验、配置选源、原子发布、页面匹配 0/1/多命中语义不变 | J/R |
| RG-05 | M5-C HelperResolver | `NotFound/InvalidConfig/UnsupportedConfig/Matched(def=null)/PageMatchFailed` 语义不变 | J/R |
| RG-06 | M5-C MacroBuilder | 非搜索动作、通用搜索、`targetPackage` 拒绝、`SEARCH_HELPER_UNSUPPORTED` 等既有测试不变 | J/R |
| RG-07 | M5-D DefaultMacroExecutor | 顺序执行、失败即停、取消/超时、全局间隔读取一次不变 | J/R |
| RG-08 | Android 原生动作 | LaunchApp、SetVolume、AdjustVolume 既有测试不变 | J/R |
| RG-09 | Accessibility 动作 | Tap/SetText/Back/Home 既有测试与关键 T1 行为不变 | J + T1 关键项 |
| RG-10 | Root 按键 | `MacroKey` 路由、`SuMacroRootKeyInjector`、`runcon`/退出码判定不变；DPAD 基线不退化 | J + T1 关键项 |
| RG-11 | 手机伴侣正常语音指令 | 正常语音指令提交、轮询、结果展示链路不被 M5-E 改动；key-test 旁路不要求改造 | J（如改动 `:mobile`）/既有证据 |
| RG-12 | 生产装配 | `AppContainer` 仍使用真实执行器；搜索组件只新增装配，不替换既有 Loader/Observer/Executor | I/源码核对 |
| RG-13 | API 24/25 兼容 | 不引入 API 26+ 调用（如 `Process.waitFor(timeout)`、`WindowMetrics`）；T1 API 25 运行；不抬高 minSdk | 静态检查 + lint + T |
| RG-14 | 构建/静态检查 | `:tv:assembleDebug`、`:tv:lintDebug` 通过；无新增未解决问题 | 构建/lint |

回归执行规则：

- 每个阶段结束运行与改动范围对应的测试；E2～E7 每阶段至少保证 `:tv` 全量单元测试不下降。
- 只有在本阶段修改 `:mobile` 时才运行 `:mobile:testDebugUnitTest`；默认不改手机伴侣。
- T1 回归按既有验收项目执行，不新增与本阶段无关的真机实验。
- key-test 并发机制不属于本轮必测改造；不得以回归为名修改 M5-D。

---

## 12. 阶段验收标准

### 12.1 通用规则

1. 每个阶段必须有：测试环境、输入、执行步骤、预期、实际、通过/失败、证据（日志/截图/PageSnapshot）。
2. JVM 测试通过、构建通过、lint 通过只是阶段条件之一；涉及真机的能力必须完成 T1 测试。
3. 未执行或未验证的项目必须标记“未验证”，不得写成通过。
4. 测试发现的问题先分类：实现缺陷、测试环境问题、设备兼容问题、设计问题。不得擅自修改 V2 架构决策；确需修改设计时先提交问题与建议，等待确认。
5. 阶段验收结论写入阶段报告，不直接改写 V2；动态状态按项目规则更新 `PROJECT_STATUS.md`，本测试计划不负责进度更新。

### 12.2 E2 验收

| 条件 | 必须满足 |
|---|---|
| JVM 路由 | RT-01～RT-18 全部通过，尤其 RT-05/06/07 的调用次数断言 |
| JVM E2 | E2-01～E2-20 中与本阶段实现范围对应的用例全部通过；E1-Q8 条件用例按最终决策执行 |
| 页面级 Helper | PH-01～PH-10 通过 |
| 集成 | 观察 1 次、加载 1 次、Resolver 0/1 次、PageMatcher 0/1 次；通用/专用互斥；失败不重试 |
| T1 | E2-T1-01～T1-04 完成并记录；生产 Root/APP 通道如失败，必须有明确证据与原因，不得用独立命令冒充 |
| 证据 | 测试日志、调用记录、配置输入、T1 截图/快照 |
| 未完成项 | 可带条件进入下一阶段的项目（如 DEEP_LINK 后移）必须在阶段报告明确登记，并确认未实现字段会拒绝/标记未支持 |
| 下一阶段 | 允许进入 E3；若路由/调用次数/分支互斥不通过，不允许以“后续再修”进入 E3 |

### 12.3 E3 验收

| 条件 | 必须满足 |
|---|---|
| JVM 转换 | E3-01～E3-20 全部通过（与当前实现范围对应）；示例词表输出精确匹配 |
| M4 回归 | RG-01、RG-02 通过；`PinyinMatcher` 未被修改 |
| 集成 | E5 或 E6 的专用路径能正确使用转换结果；GENERIC 不转换（E3-20） |
| T1 | E3 本身不强制单独真机；转换后的实际应用行为在 E4/E5/E6/E7 记录 |
| 证据 | 词表测试输出、失败码、M4 回归结果 |
| 未确认项 | 多音字语义、英文大小写应用接受度如未验收，必须记录为待确认，不得写“正确” |
| 下一阶段 | 允许进入 E4；若 M4 回归失败或转换器改动 M4，禁止进入 |

### 12.4 E4 验收

| 条件 | 必须满足 |
|---|---|
| 档案/Schema | E4-01～E4-16 全部通过 |
| 预检/动作 | E4-17～E4-34 全部通过；缺键零点击；执行期点击失败立即停止且允许部分输入；动作数/长度边界正确；35 步搜索动作序列不得被误当作 35 步 Macro |
| T1 | E4-T1-01～T1-08 完成；26 键真实坐标与输入流程通过；缺键预检查与执行期 Tap 失败分别记录；T9 明确不支持项有证据 |
| 时序 | 32 字符动作数与总耗时记录；未超过限制或已登记设计问题；不擅自放宽 M5-D |
| 证据 | 坐标采集表、截图、PageSnapshot、动作日志、计时记录 |
| 未完成项 | 未采集的坐标只能 TODO，不得进入正式资产；T9 不支持必须明确记录 |
| 下一阶段 | 允许进入 E5；若 26 键真实输入未验证，不得宣称 VK 能力通过 |

### 12.5 E5 验收

| 条件 | 必须满足 |
|---|---|
| 配置 | E5-CFG-01～E5-CFG-11 全部通过；不适用字段/未知字段/长度边界严格拒绝 |
| 四方式 | GENERAL、EXPLICIT_INTENT、DEEP_LINK、VIRTUAL_KEYBOARD 各自 JVM/集成用例通过；VK 预检/执行期/提交/取消覆盖 E5-VK-01～E5-VK-10；`DEEP_LINK` 若按任务书后移，必须有明确未实现标记与拒绝行为 |
| Root 前置检查 | E5-RC-01～E5-RC-13 全部通过；三项检查调用顺序、成功缓存、失败清除重检、argv 数量/单参数/总长边界均有调用日志证据 |
| 隔离 | E5-X-01～E5-X-08 全部通过；Root 不是 method；无自动回退/换通道 |
| T1 | E5-T1-01～E5-T1-08 中适用于本阶段交付的项完成；APP/ROOT 生产通道分别记录 |
| 证据 | 配置样例、执行日志、启动命令、T1 截图/快照、长度/耗时记录 |
| 未完成项 | 独立命令结果不得替代生产链路；失败通道必须有原因与限制记录 |
| 下一阶段 | 允许进入 E6；若四方式配置/执行契约不完整，E6 不得以“应用问题”掩盖实现缺口 |

### 12.6 E6 验收

| 条件 | 必须满足 |
|---|---|
| 前置 | 真实包名已确认并替换占位；真实 Activity/Extra/页面/坐标均有 T1 证据 |
| 搜索段 | E6-01～E6-05、E6-08～E6-15、E6-17、E6-18 按范围通过；Enhanced Search 搜索动作与结果观察分开记录；输入预检失败与执行期部分输入分别记录 |
| 完整段 | E6-06、E6-07、E6-16 通过；搜索结果出现、目标选择、播放均有证据 |
| 分层 | E6-L1～L5 结论分开记录；打开搜索页不等于完整目标成功 |
| 证据 | 每个关键步骤的 PageSnapshot、截图、动作日志、人工观察记录 |
| 未完成项 | 若 Targets/Player 或结果识别未交付，只能记录“搜索段通过、完整目标未验证”；不得宣布 E6 完整通过 |
| 下一阶段 | 只有完整流程通过或项目负责人明确批准有限范围时，才允许进入 E7 |

### 12.7 E7 验收

| 条件 | 必须满足 |
|---|---|
| 真实事实 | 使用 `com.newtv.cboxtv`、`SearchActivity`、`search_key`；不使用占位值 |
| 通道 | APP 与 ROOT 生产通道分别测试；至少一条通道有可复现结果；失败通道有明确证据 |
| 关键词 | `XYJ`、`xiyouji` 实际表现记录；中文“西游记”现象记录，不臆测根因 |
| 跨应用 | 与银河奇异果共用同一套路由/执行器/Schema，仅配置不同；无央视频专用 Kotlin 分支 |
| 回归 | RG-01～RG-14 全部通过（按改动范围）；无未记录的阻塞问题 |
| 证据 | 独立命令与生产链路的证据分开归档；标注执行通道与环境 |
| 结论 | 明确区分“独立命令可启动”“生产 APP 通道”“生产 ROOT 通道”“结果页人工观察”；不得合并成单一“通过” |

---

## 13. 最终验收标准

### 13.1 最终检查表

| ID | 条件 | 判定依据 |
|---|---|---|
| FA-01 | 四种专用搜索方式按配置正确执行 | E5 四方式用例 + T1 通道记录 |
| FA-02 | 通用搜索两个入口按设计正确路由 | RT-05、RT-07、E2 集成用例；调用次数与 `configState` 正确 |
| FA-03 | 页面级 Helper 隔离有效 | PH-01～PH-10 全部通过 |
| FA-04 | 拼音全拼和首字母达到验收要求 | E3 词表测试 + E6/E7 实际输入记录 |
| FA-05 | 键盘输入达到 V2 范围验收要求 | 26 键 E4 全流程通过；缺键预检查零点击；执行期 Tap/提交失败立即停止且不自动回滚，允许部分输入并如实记录（取消/超时 `partialInputPossible=true`）；T9 按 V2 明确不支持并有可复核结论 |
| FA-06 | 银河奇异果完整搜索和播放流程通过 | E6 完整段 E6-06/07/16 + 分层证据 |
| FA-07 | 央视频第二应用验证通过 | E7 真实包名/Activity/Extra + 生产通道可复现结果；中文例外已记录 |
| FA-08 | APP/ROOT 执行通道能力与限制有明确记录 | E2/E5/E7 生产通道测试；E5-RC-01～E5-RC-13 Root 前置检查/缓存/参数边界；独立命令与生产链路分开 |
| FA-09 | M4～M5-D 回归测试通过 | RG-01～RG-14 全部通过 |
| FA-10 | 不存在未记录的阻塞问题 | 阶段报告问题清单；所有未验证项均有明确标记与责任/条件 |

关于 T9 的口径：V2 明确将 T9 多击/候选/预测排除在第一版 `VIRTUAL_KEYBOARD` 范围之外。因此 FA-05 对 T9 的“验收要求”是**明确拒绝或报告不支持、零点击、不进入字符输入**，不是 T9 输入成功；若项目负责人要把 T9 纳入范围，必须先修订 V2 并重新评审，本测试计划不得自行扩大。

关于搜索成功字段的口径：FA-02、FA-06、FA-07 等任何“搜索通过”结论都不得把 Enhanced Search 成功结果中的 `goalVerified`/`searchResultVerified` 写成 `true`。这两个字段恒为 `false`；L2～L5 的业务验证结论只能由 Targets/Player 或人工证据独立表达，且不得改写 Enhanced Search 的结果字段。

### 13.2 未验证与有限范围

- 因设备、应用版本、组件导出、Root 授权、页面不可达等外部条件无法验证的项目，必须标记“未验证”，**不得直接判定通过**。
- 项目负责人可以明确批准“有限范围验收”，但必须在最终报告中写清：
  - 哪些能力已验证；
  - 哪些能力未验证；
  - 未验证的原因；
  - 对用户使用的影响；
  - 是否允许进入下一阶段。
- 以下情况不能作为整体通过：
  - 只有单元测试通过；
  - 只有启动请求被接受；
  - 只打开了搜索页；
  - 只有 `success=true` / `EXECUTED`；
  - 用独立 `adb` 命令代替生产 APP/ROOT 链路；
  - 用占位包名代替真实银河奇异果包名。

### 13.3 最终证据包

最终验收至少归档：

1. 本计划中标记为 J/I 的关键测试结果（测试类、用例数、失败数）。
2. `:tv` 全量单元测试、`assembleDebug`、`lintDebug` 结果；如改动 `:mobile`，附其测试结果。
3. E2～E7 的 T1 测试记录：环境、输入、步骤、预期、实际、截图/PageSnapshot、日志摘要。
4. Root/APP 通道记录：生产链路与独立命令分开，含退出码、UID/域、输出摘要。
5. 未验证项清单与项目负责人确认记录。
6. 不包含 Token、Cookie、Authorization、配对 Token、完整 Extra 值集合或完整 Root 命令敏感内容。

---

## 附录 A：单次测试记录模板

| 字段 | 内容 |
|---|---|
| 用例 ID | 如 RT-05、E6-01 |
| 测试层次 | J / I / T / R |
| 测试环境 | 设备、Android 版本、应用版本、配置版本、构建号 |
| 前置条件 | 当前前台应用、页面、无障碍/Root 状态、配置状态 |
| 输入 | query、targetPackage、配置/档案路径、动作参数 |
| 实际步骤 | 逐条记录 |
| 预期结果 | 路由、configState、错误码、动作序列、调用次数 |
| 实际结果 | 与预期逐项对应 |
| 结论 | 通过/失败/阻塞/未验证 |
| 证据 | 日志、截图、PageSnapshot、命令输出、计时 |
| 问题分类 | 实现缺陷/测试环境/设备兼容/设计问题 |

## 附录 B：仍需用户提供或真机采集的数据

| 数据 | 状态 | 说明 |
|---|---|---|
| 银河奇异果真实包名 | 待用户确认 | 当前 `com.qiyi.video` 仅为占位，不得写入正式资产 |
| 银河奇异果 Search Activity/Extra/Deep Link | 待 T1 调查 | 当前无任何实测记录 |
| 银河奇异果搜索框/键盘类型/提交方式 | 待 T1 调查 | 决定 GENERAL/VK 等配置 |
| 银河奇异果搜索页/结果页/详情页/播放页快照与截图 | 待 T1 采集 | E6 必需 |
| 银河奇异果键盘坐标 | 待 T1 采集 | 不得按截图目测作为正式坐标 |
| 央视频 APP 通道组件导出状态与 `startActivity()` 结果 | 待 T1 验证 | 已知仅独立命令可用 |
| 央视频生产 ROOT `su -c` 路径 | 待 T1 验证 | 与独立 `su 0 runcon` 对照 |
| Android 7.1 对 `am --el/--ef` 的支持 | 待 T1 验证 | 不支持时必须明确失败 |
| `DPAD_CENTER` 提交效果 | 待 T1 验证 | 通用分支固定不提交；专用 GENERAL 由配置控制 |
| 央视频中文“西游记”无结果原因 | 待调查 | 当前仅有现象，不得臆测 |
| T1 真实页面配置资产 | 待准备 | 先测试资源，E5 后才正式资产 |
| 测试证据目录 | 待建立 | 实施时创建，不在本轮创建 |

## 附录 C：与设计文档的对应关系

| 本计划内容 | 依据 |
|---|---|
| 路由矩阵、调用次数 | V2 §5.2、§5.3、§5.5、§15 |
| 通用搜索两入口 | V2 §5.5、§5.6、§5.10 |
| 页面级 Helper | V2 §4 |
| 拼音转换 | V2 §8 |
| 虚拟键盘（含失败/取消/部分输入） | V2 §6.4、§9.5、§9.6、§11.4 |
| 四种方式与 Root | V2 §6、§7、§10 |
| Root 前置检查、缓存与参数边界 | V2 §10.2、§10.4、§12.2、§13.2 |
| 结果语义与固定验证字段 | V2 §12.1、§12.3、§16.1 D17 |
| 暂定安全值 | V2 §13 |
| 模块边界与 E1-Q8 | V2 §14 |
| 阶段边界 | V2 §15 |
| 源码/真机事实 | Source Investigation §2～§9 |

---

> **本次任务边界**：本次修订只修改 `docs/M5_E_Test_Plan.md`；未修改生产代码、测试代码、`AGENTS.md`、
> 开发大纲、`PROJECT_STATUS.md`、`M5_E1_Source_Investigation.md`、`M5_E1_Enhanced_Search_Design_V2.md`；
> 未开始 E2；未运行 Gradle 构建、单元测试或 lint；未连接 T1。
