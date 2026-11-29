# 题屿 UX 改进路线图

> **给接手人**：这是一份「下一步做什么」的清单，不是实现说明。
>
> | 你想知道 | 去哪看 |
> |---|---|
> | 现在是什么样 | [README.md](README.md) |
> | 为什么写成这样 | [CHANGELOG.md](CHANGELOG.md) |
> | **接下来做什么、为什么做、做完怎么算完成** | **本文** |
>
> 本文档基于 2026-11-29 对本仓库源码的逐文件实测写成，参考对象是第三方开源应用 Kasumi 及其开源基座 Sonify。
> 每一条改进项都标了「现状证据」，**均来自本仓库真实代码**，不是推测。
> 标 ⚠️ 的条目是本项目历史上做砸过、**不要再重做**的方向。

---

## 一、摘要

| 优先级 | 编号 | 事项 | 工作量 | 动依赖树？ |
|---|---|---|---|---|
| **P0** | R1 | 弹簧参数体系统一 | 0.5 天 | 否 |
| **P0** | R2 | 设备真实屏幕圆角自适应 | 0.5 天 | 否 |
| **P0** | R3 | 加载态与骨架屏 | 1 天 | 否 |
| **P1** | R4 | 玻璃自适应亮度 | 1.5 天 | 否 |
| **P1** | R5 | 玻璃双层描边（iOS 27 观感） | 2 天 | 否 |
| **P2** | R6 | 玻璃组件 UI 回归测试 | 1.5 天 | 否（需建 androidTest） |
| **P3** | R7 | 多玻璃叠加（Haze） | 3 天+ | **是**（BOM 版本墙） |
| ⚠️ | — | 渐进式模糊 | **不要做** | — |

**P0 + P1 合计约 6 天，全部不引入新依赖、不触碰工具链，风险可控。**

---

## 二、现状基线（动手前先看这节，避免重复劳动）

### 2.1 已经具备的能力 —— 不要重做

| 能力 | 落点 | 证据 |
|---|---|---|
| 按压高光 | `ui/glass/GlassKit.kt`、`ui/glass/GlassBottomBar.kt` | 已接 backdrop 的 `highlight` 能力 |
| 共享元素转场 | `ui/nav/AppRoot.kt`（`SharedTransitionLayout`）、`screens/common/Common.kt`（`LocalSharedTransitionScope` + `heroSearchField.sharedElement`） | 搜索框 Hero 动画已实装 |
| 系统「移除动画」开关 | `ui/glass/GlassKit.kt:129`（读 `Settings.Global.ANIMATOR_DURATION_SCALE`）、`rememberReducedMotion()` | 已处理，不是空白 |
| iOS 式过冲回弹 | `ui/glass/Bounce.kt`（`BounceState` / `rememberPressScale`） | 266 行，已成熟 |
| 页面转场 / 逐字对焦 / 弹性靠拢 / 结果逐条浮现 | 见 README「交互与视觉」 | 解析逐字 56 字/秒、错题本弹性靠拢、搜索结果 55ms 递进浮现 |
| 连续曲率形状（G2 圆角） | `com/kyant/shapes/`（已 vendor，`Capsule` / `RoundedRectangle`） | 11 个文件，官方同款 |
| 多玻璃的正确做法 | README「液态玻璃实现」 | 走 `exportedBackdrop` 导出方案 |
| 玻璃分层降级 | `GlassRuntime.enabled` + 安全模式 + 崩溃报告屏 | 三层防御已建 |
| 真折射与纯 Compose 双通道 | `refracts = true` / `glassMaterial()` | 记录层内一律走无采样分支 |

### 2.2 ⚠️ 已证伪 —— 不要再重做

**渐进式模糊（v2.19.12 已整体移除）**

`ui/glass/ProgressiveBlur.kt` 连同四个版本、十余次尝试全部删除，五个 Tab 页挂载点一并摘掉。四次实现的完整失败原因见 README「渐进式模糊」节（伪影闪烁 / per-pixel 成本过高 / 真机满屏横线 / 用户嫌耗电且观感不对）。

> **外部项目 Sonify 里有 `TitleBarProgressiveBlur.kt`，不要照抄。**
> 根因是本项目底栏玻璃折射的本来就是**已模糊的内容层**，再叠一层是纯成本；
> 且「推导上更正确」≠「看起来更好」。**若日后要重做，先回答"它在解决什么问题"——这个前提至今没有被证明过。**

### 2.3 ⚠️ 改玻璃代码前的硬约束

**记录层（`layerBackdrop`）内禁止 `drawBackdrop` 采样。**
官方 issue Kyant0/AndroidLiquidGlass#54：记录层内若存在采样同一 backdrop 的 `drawBackdrop` 节点（内容绘制自身）构成循环引用，会在 RenderThread 触发 `SIGSEGV` native 崩溃 —— **Java 层 catch 不到，表现为首启闪退**。

- 页面内容流一律 `glassMaterial()`（无采样）；真折射只允许用在记录层**之外**的浮动元素；
- 玻璃叠玻璃走 `drawBackdrop(exportedBackdrop = ...)` 导出方案，**不要嵌套采样**；
- R4 / R7 若引入新的采样点，同样受此约束。

### 2.4 外部参考的来源与许可边界

调研对象：**Kasumi v1.3.4**（第三方网易云音乐 APP，**未开源**）→ 其开源基座 **[Sonify](https://github.com/XiaoZhi0729/Sonify)**（`XiaoZhi0729`，**GPL-3.0**）→ 上游：Haze / mochi-compose / Kyant0 AndroidLiquidGlass / Cresto / Pear-Wall / Capsule / ConfettiKit。

> ⚠️ **许可边界**：Sonify 是 GPL-3.0，且其源文件**不带 SPDX 许可头**。本仓库是 Apache-2.0，**逐行复制 Sonify 源码会造成 GPL 传染**。
> 可行的三种做法：① 只借鉴「做什么」不抄「怎么写」，自己实现；② 改用 Apache-2.0 上游原库实现同样效果；③ 抄带 SPDX 头的 Apache-2.0 项目（mochi）。
> 另：**mochi-compose 0.3.0 要求 Kotlin 2.3**，本仓库 Kotlin 2.2.20 —— 只为抄 45 行弹簧而升级 Kotlin 不划算。

---

## 三、改进项清单

> 格式：**目标 → 用户价值 → 现状证据 → 参考实现 → 落点 → 工作量 → 风险 → 验收**

### R1 · 弹簧参数体系统一（P0）

- **目标**：把散落的动画弹簧参数收敛成一套 iOS 语义档位。
- **用户价值**：同类动效在不同页面手感一致；新增动画时不用现编参数。
- **现状证据**：`spring(stiffness = 200f)` 全仓库**仅 2 处硬编码**（`ui/glass/Bounce.kt:176`、`:202`），其余动画调用走默认参数 —— 同类交互在不同页面力度不一。
- **参考实现**：`mochi-compose/anim/MochiSprings.kt`（**45 行，Apache-2.0，带 SPDX 头**）提供 `smooth` / `crisp` / `snappy` / `bouncy` 四档；参数模型就是 iOS 的 `(durationMillis, bounce)`，内部按 `stiffness = (2π/d)²`、`damping = 1-b`（负 bounce 时 `1/(1+b)`）反推。
- **落点**：新建 `ui/glass/Motion.kt` 承载档位；`Bounce.kt` 两处硬编码 + 各页 spring 调用统一引用。
- **工作量**：0.5 天。
- **风险**：低。注意 `rememberReducedMotion()` 为真时应直接走无动画分支，不要用弹簧。
- **验收**：① 四档参数在玻璃组件与主要页面统一引用；② 系统「移除动画」开启后无弹簧残留。

### R2 · 设备真实屏幕圆角自适应（P0）

- **目标**：贴边元素按设备实际屏幕圆角裁切，而不是固定 22/24dp。
- **用户价值**：圆角屏上不再出现"方角压着圆角屏"的违和感；直角屏/平板也不受影响。
- **现状证据**：各页**硬编码** `cornerRadius = 22.dp` / `24.dp`（`screens/HomeScreen.kt:351/469/579/617` 等）；全仓库只处理了 `WindowInsets.navigationBars`，**没有**按设备圆角裁切。
- **参考实现**：Sonify `ui/theme/DeviceRoundedCornerShape.kt`（38 行，读系统资源 `getCornerRadiusTop`）+ `ScreenCornerRadius.kt`（105 行，维护「系统圆角是否可用 / 最大圆角 / 手动兜底」三态与采样）。
- **落点**：新增 `ui/theme/DeviceCorner.kt`；`ui/theme/Theme.kt` 统一取圆角，各页改为引用。
- **工作量**：0.5 天。
- **风险**：低。注意贴边元素需要 `clip()` 到设备圆角，而不是只改 `cornerRadius`。
- **验收**：圆角屏 / 直角屏 / 平板三种设备各截一张，贴边元素不越界、不留方角。

### R3 · 加载态与骨架屏（P0）

- **目标**：所有「等一下」的瞬间都有明确反馈。
- **用户价值**：导入大题库、搜索、首屏加载时不再像卡死。
- **现状证据**：全仓库**没有** `CircularProgressIndicator` / `LinearProgressIndicator`；题库导入只有一行文字「导入中…」（`screens/BankImportSheet.kt:376`）。
- **参考实现**：Sonify `ui/widgets/basic/DetailSkeleton.kt` + `Skeleton.kt` + `CoverPreloader.kt`。
- **落点**：① 导入进度条（按 CSV 行数 / 图片数计量，分阶段文案：解析 → 建索引 → 落库）；② 搜索结果加载骨架。
- **工作量**：1 天。
- **风险**：低。进度计算别放主线程。
- **验收**：导入 800 题 + 图片时可见分段进度，界面不卡；中途取消能回滚。

### R4 · 玻璃自适应亮度（P1）

- **目标**：玻璃的明暗对比随背景自动调整，浅色/深色主题下都读得清。
- **用户价值**：暖夜深色主题下玻璃卡片与文字不再糊成一片。
- **现状证据**：`glassMaterial()` 是固定半透明渐变 + 顶部高光 + 轻阴影（README 材质层），**不随背景明暗变化**。
- **参考实现（思路自研，勿逐行抄）**：Sonify `ui/widgets/basic/BackdropAdaptiveLuminance.kt`（349 行）—— 在 `BackdropEffectScope` 内采样背景亮度，驱动 `brightness` / `contrast` / `blurPx` / `veilAlpha` 四个参数。
- **落点**：`ui/glass/GlassKit.kt` 的 `glassMaterial()` / `glass()`。
- **工作量**：1.5 天。
- **风险**：**中**。采样点必须在记录层之外（见 2.3），否则触发 #54 首启闪退。
- **验收**：同一页面在浅色/深色主题下玻璃内文字对比度都达标；真机冷启动首帧不崩。

### R5 · 玻璃双层描边（P1）

- **目标**：玻璃边缘从「一条高光线」变成「有厚度的双层结构」（内层亮 + 外层暗），拿到 iOS 27 那种立体感。
- **用户价值**：这是「看起来像不像高级」的**最直观一项** —— 玻璃边缘一旦有厚度，整屏质感立刻上一个档。
- **现状证据**：`ui/glass/Acrylic.kt`（76 行）只有单层描边笔刷 `acrylicStrokeBrush`；README 材质层写的是「顶部高光描边 + 轻阴影」。
- **参考实现（思路自研）**：Sonify `ui/widgets/liquid/Ios27GlassEdge.kt`（536 行）—— 多层 Paint 合成：`bevelPaint` / `clearPaint` / `rimSrcOverPaint` / `rimColorBurnPaint` / `darkInnerShadowPaint`。
- **落点**：`ui/glass/Acrylic.kt`。
- **工作量**：2 天（**先做纯 Paint 版**；完整 AGSL 版另算）。
- **风险**：中。依赖 `AbsoluteRoundedCornerShape`（Compose 1.7+，本仓库 BOM 2025.06.01 对应 1.8.x，可用）。**第一版不要碰 shader。**
- **验收**：玻璃边缘在浅底与深底下都能看出内外两层结构，且不出现锯齿/色偏。

### R6 · 玻璃组件 UI 回归测试（P2）

- **目标**：给最容易静默失效的部分补上自动验证。
- **用户价值**：改玻璃不再靠"发版后看用户反馈"。
- **现状证据**：有 `app/src/test`（单测），但**没有 `androidTest`**；`scripts/static_check.py` 只做括号平衡 + 必备引用检查，**不做行为验证**；玻璃一旦"静默无输出"（见 2.3 的 artifact 坑）只能靠真机肉眼看。
- **参考实现**：Sonify 有 6 个玻璃相关 androidTest：`PersonalFmGlassStageTest` / `LiquidDropdownLifecycleTest` / `GlassBlurSliderSwitchTest` / `SonifyDialogTest` / `SliderSwitchRecompositionTest` / `ScreenCornerRadiusStateTest`。
- **落点**：`app/src/androidTest/java/.../ui/glass/`。
- **工作量**：1.5 天。
- **风险**：低，收益高。
- **验收**：CI 增加一次玻璃冒烟；README 里"玻璃改动必须真机冷启动验证首帧"这条人工要求，至少部分固化为测试。

### R7 · 多玻璃叠加（Haze）（P3）

- **目标**：多层玻璃（底栏 + 悬浮卡 + 弹窗）各自采样、互不串色。
- **用户价值**：这是「和 Kasumi 看起来不一样」的**主要来源** —— 目前弹窗展开是 OverlayBlur 全局模糊内容层，不是每层各自采样。
- **现状证据**：README 材质层/弹窗层描述为 OverlayBlur 联动；`com/kyant/backdrop` 已具备 `exportedBackdrop` 能力但组件层未用。
- **参考实现**：[Haze](https://github.com/chrisbanes/haze)（Apache-2.0，`dev.chrisbanes.haze:haze` / `haze-blur` / `haze-blur-materials` 2.1.0）。
- **工作量**：3 天 **+ 不可预见的工具链升级成本**。
- **风险**：**高**。两条硬墙：
  1. **版本墙** —— 本仓库 compose-bom 停在 `2025.06.01`（Compose 1.8.x），Haze 2.x 对 Compose 有最低要求；升 BOM 会牵动 AGP 9 / Gradle 9 / 内置 Kotlin 迁移（README「工具链升级边界」已写明代价）。
  2. **#54 硬约束** —— Haze 的多层玻璃若实现成嵌套采样会 native 崩溃，必须走 `exportedBackdrop`。
- **建议**：**先在独立分支只做兼容性验证**（能否在不升 BOM 的前提下引 Haze，或升 BOM 的实际代价有多大），验证结论出来之前不要动视觉改造。
- **验收**：三层玻璃同时出现时互不串色，且真机冷启动首帧不崩。

---

## 四、版本墙与许可红线（动手前必读）

### 4.1 版本墙

| 想要的东西 | 上游要求 | 本仓库现状 | 结论 |
|---|---|---|---|
| Haze（材质层） | Compose 版本下限未在 README 明示，需实测 | compose-bom **2025.06.01**（Compose 1.8.x） | ⚠️ 先验证，可能牵动 AGP 9 / Gradle 9 / 内置 Kotlin 迁移 |
| mochi-compose 0.3.0 | **Kotlin 2.3**、compileSdk 36、minSdk 23 | Kotlin **2.2.20**、compileSdk 36 ✓、minSdk 31 ✓ | ⚠️ 仅 Kotlin 不满足；只抄 45 行弹簧不值得升，建议自研 |
| Kyant0 shapes | maven AAR 要 compileSdk 37 + AGP 9.1 | 已源码 vendor | ✅ 已解决 |
| Kyant0 backdrop | **不要用官方 maven artifact** | 已源码 vendor | ⚠️ artifact 缺 `obtainGraphicsLayer()` 按需建层路径 → `drawBackdrop` 走「直采」分支 → **玻璃层无输出且不报错** |

### 4.2 许可红线（本仓库 Apache-2.0）

| 上游 | 许可 | 能否直接依赖 |
|---|---|---|
| Kyant0 AndroidLiquidGlass（backdrop / shapes） | Apache-2.0 | ✅ 已 vendor（见 NOTICE） |
| mochi-compose | Apache-2.0 | ✅（需 Kotlin 2.3）；只抄 `MochiSprings.kt` 最划算 |
| Haze | Apache-2.0 | ✅（版本墙另算） |
| Cresto / Pear-Wall / ConfettiKit / Accompanist Lyrics | Apache-2.0 / MIT | ✅ 可借鉴思路 |
| **Sonify 源码本身** | **GPL-3.0** | ❌ **不可逐行复制**（且其文件无 SPDX 头，来源难自证） |
| **ComposeOverscroll** | **GPL-3.0** | ❌ 传染 —— 本项目 `Bounce.kt` 已覆盖 |
| **NexioSchedule** | **AGPL-3.0** | ❌ 传染 —— 顶栏玻璃圆钮 / 灵动岛只能读源码自研 |

---

## 五、建议排期

| 周次 | 内容 | 理由 |
|---|---|---|
| 第 1 周 | R1 + R2 + R3 | 零依赖、零传染。手感一致性、贴边正确性、信息反馈三件事立刻见效 |
| 第 2 周 | R4 + R5 | 玻璃质感两项。R4 受 #54 约束，需真机冷启动验证 |
| 第 3 周 | R6 | 把前两周的成果固化进测试，防止回归 |
| 之后 | R7 | 等兼容性验证结论；不与前面的视觉改造混做 |

---

## 六、通用验收口径

无论做哪一项，都遵守：

1. 玻璃相关改动**必须在真机（API 31+）冷启动验证首帧**（模拟器绿不代表真机不崩 —— 见 README 2.3）；
2. 动画相关改动要在**系统「移除动画」开启**的状态下再过一遍；
3. 改完跑 `python3 scripts/static_check.py`，与改前基线对比；
4. 发版严格走 README 的「四处同步 + static_check + push main」流程；
5. 每项完成后在本文件对应条目下补一行「已落地（版本号）」，保持路线图与实际同步。

---

## 七、参考索引

| 参考 | 许可 | 可借鉴什么 | 不可借鉴的原因 |
|---|---|---|---|
| [Sonify](https://github.com/XiaoZhi0729/Sonify)（`ui/widgets/liquid/`、`ui/widgets/basic/`、`ui/theme/`） | GPL-3.0 | **只借鉴思路**：文件划分方式、组件分层、主题分层 | 不可逐行复制 |
| [mochi-compose](https://github.com/feice11/mochi-compose) `anim/MochiSprings.kt` | Apache-2.0（含 SPDX 头） | 四档 iOS 弹簧参数 | — |
| [mochi-compose](https://github.com/feice11/mochi-compose) `anim/MochiReduceMotion.kt` | Apache-2.0 | 系统动画开关的完整处理（本项目已有基础实现） | — |
| [Haze](https://github.com/chrisbanes/haze) | Apache-2.0 | 材质层、多玻璃叠加方案 | 版本墙 + #54 采样约束 |
| [Kyant0/AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass) | Apache-2.0 | 液态玻璃底座（本项目已 vendor） | 官方 artifact 有坑，见 4.1 |
| Kasumi v1.3.4 | 未开源 | 仅作**观感参照**，无法读码 | 其致谢页列出的上游即本文参考来源 |

---

*本路线图由 2026-11-29 的源码实测调研产出。后续维护：做完一项就在对应条目下补「已落地（版本号）」；若某项被证伪，请把结论写回 README 的对应章节，不要只删条目 —— 本项目的价值一半在"为什么这么写"里。*
