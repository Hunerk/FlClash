# FlClash 定制历史基准（0.9.4 – 0.9.6 整合）

> 本文件由原 `CUSTOMIZATION_0.9.4_BASELINE.md`、`CUSTOMIZATION_0.9.5_CURRENT.md` 与 `CUSTOMIZATION_0.9.6_CURRENT.md` 整合而成，作为只读历史记录保留。当前 `v0.9.7` 定制规范见 `CUSTOMIZATION_0.9.7_CURRENT.md`。

---

## 一、FlClash 0.9.4 修改基准（只读）

### 悬浮底栏
- 高度：52.5 dp；四项总宽：242 dp，居中
- 内边距：3.72 dp；两侧边距：12 dp
- 最大菜单项宽：60.078 dp；选中框最小宽：78.12 dp
- 图标：22.51 dp；隐藏菜单文字
- 静止选中框：宽、高均按原始计算尺寸缩小 15%
- 长按动态框：宽、高均按原始计算尺寸缩小 15%

### 普通 NavigationBar
- 高度：48 dp
- 指示框：64 × 26 dp
- 图标与文字间距：1 dp
- 导航文字：上移 2 dp

---

## 二、FlClash 0.9.5 最终修改记录

> 最终标签：FlClash `hunerk-0.9.5-final`，`prism_ui` 同名标签。

### 悬浮底栏
- 高度：52.5 dp；四项总宽：242 dp，居中
- 内边距：3.72 dp；两侧边距：12 dp
- 最大菜单项宽：60.078 dp；选中框最小宽：78.12 dp
- 图标：22.51 dp；隐藏菜单文字
- 静止选中框：宽 88%（乘数 0.88），高 85%（乘数 0.85）
- 长按动态框：宽、高均为原始计算尺寸的 76.5%（乘数 0.765）

### 普通 NavigationBar（固定底栏）

代码位置：`plugins/prism_ui/lib/navigation_bar.dart`（子模块，仓库 `Hunerk/prism_ui`）。FlClash 中使用位置为 `lib/pages/home.dart`，系统栏设置在 `lib/manager/theme_manager.dart`。
两个版本均满足：背景色 `#F7F7F7`；底栏外层 `Surface` + `SafeArea`；每个菜单项等宽（`Expanded`）、点击区覆盖整个格子（`PressRegion`）。

#### 版本一：带文字版（旧版，最终数值）
回退方式：FlClash 回到提交 `e5ea08e`（对应 `prism_ui` 提交 `8b40580`），或按以下数值手动修改 `navigation_bar.dart`。

| 项目 | 数值 |
|---|---|
| 整体高度 `_height` | 49 dp |
| 选中框 `_indicator` | 45 × 30 dp，胶囊形（`AppShape.full`） |
| 图标 `_iconSize` | 26.75 dp |
| 图标与文字间距 `_gap` | 1.5 dp |
| 内容离底边 `_bottomInset` | 2 dp |
| 文字 | `AppTextStyle.caption2`（11 sp，行高 13），`emphasized: true`，单行，超出省略 |

- 内容排列：选中框（内含图标，居中）在上，文字在下，用 `Column`（`mainAxisSize: min`）放进 `Align(bottomCenter)` + `Padding(bottom: 2)`，固定在底边往上 2 dp 处。
- 高度核算：选中框 30 + 间距 1.5 + 文字 13 = 44.5 dp；49 − 44.5 − 2 = 离底栏顶边 2.5 dp。
- 选中框颜色（与悬浮底栏选中框同色）：取 `colorScheme.secondary` 的色相和色度，亮度（tone）浅色模式 90、深色模式 4，透明度 85%（`withValues(alpha: 0.85)`），显示为淡蓝色。
- 选中框动画：500 ms，`Curves.easeInOutCubicEmphasized`；透明度 0→1，横向缩放 0→1（`scaleX`）。
- 颜色：选中图标 `primary`，未选中图标 `onSurfaceVariant`；选中文字 `onSurface`，未选中文字 `onSurfaceVariant`。
- 无障碍：未单独设置标签（文字本身可读）。

#### 版本二：不带文字版（新版）
回退点：FlClash 提交 `b3c16d2` 起（`prism_ui` `f1c7883`，黑色方块选中框）；0.9.5 最终对应 `prism_ui` 提交 `348c6bf`；椭圆 57 × 38.3 版本为 `ab95a78`；选中框 45 × 40 版本为 `b267c4f`。

| 项目 | 数值 |
|---|---|
| 整体高度 `_height` | 46 dp |
| 选中框 `_box` | 宽 55 × 高 38 dp，实心填充，形状同悬浮底栏选中框（`AppShape.full`，圆角超椭圆） |
| 图标 `_iconSize` | 28 dp |
| 文字 | 无；`Semantics.label` 仍用菜单名（读屏用） |

- 内容排列：仅图标，`Center` 居中，选中框与图标叠放（`Stack`）。
- 参考：悬浮底栏四个菜单时，静止选中框约 57 × 38.3 dp。
- 选中框颜色（与悬浮底栏选中框同色，淡蓝）：取 `colorScheme.secondary` 的色相和色度，亮度浅色模式 90、深色模式 4，透明度 85%（`withValues(alpha: 0.85)`）。
- 图标颜色：选中为 `colorScheme.primary`（蓝），未选中为 `colorScheme.onSurface`（黑）。
- 选中框动画：300 ms，`Curves.easeInOutCubicEmphasized`；透明度 0→1，整体缩放 0.85→1（`scale`）。
- 历史选中框样式（均为 `prism_ui` 提交）：黑色圆角方块 40×34 `f1c7883`；36×37 圆角 9 `92054b5`；黑色圆环 `4b18e88`、`d4a6d0a`、`8d8e276`；淡蓝圆环 `6edecce`；深蓝圆环 `7431845`。

#### 系统栏设置
- `theme_manager.dart` 中 `systemNavigationBarContrastEnforced: false`：系统导航栏透明、关闭对比度遮罩，底栏背景延伸到三键栏下方，与系统栏融为一体，无分界线。

---

## 三、FlClash 0.9.6 修改记录

基于上游 `concord-net/FlClash` v0.9.6（提交 `dc3f620`），按 0.9.5 最终记录仅保留底栏定制并恢复 0.9.5 应用图标，不做外部资源入口的恢复。

### 同步说明
- 上游 0.9.6 将核心迁移为 `concord` 子模块（Rust），移除旧版 `core/Clash.Meta`。
- `plugins/prism_ui` 继续使用 `Hunerk/prism_ui`：合入上游 `prism_ui` `be31102` 后保留底栏定制。唯一冲突为悬浮底栏的两个常量，保留定制值（`_crowdedOverlap` 8.25、`_minFourLens` 78.12；上游为 20、94）。
- 0.9.6 构建环境：Flutter 3.50.2、Go 1.27.3、NDK r28c，新增下载 CA 证书步骤（`concord/assets/ca-certificates.crt`）。

### 底栏与系统栏参数
- 悬浮底栏与固定底栏 `NavigationBar`、系统栏设置均沿用 0.9.5 最终版（见第二节）。

> 注：后续 `0.9.6` 分支归档曾将悬浮底栏高度调整为 `50.5 dp`、`_maxItemExtent` 调整为 `59.578 dp`、四项及以上宽度固定为 `241 dp`（三项保持紧凑），这些最终参数已完整沿用至 `CUSTOMIZATION_0.9.7_CURRENT.md`。

### 应用图标（恢复 0.9.5 图标）
- 撤回 0.9.6 新图标（彩色玻璃渐变），Android 启动图标恢复为 0.9.5 的蓝紫色三条加圆点样式。
- 恢复文件：`android/app/src/main/res/` 下 `mipmap-*` 的 `ic_launcher*.webp` 与 `ic_launcher*.xml`、`drawable/ic_launcher_foreground*.xml`、`values/ic_launcher_background.xml`；`assets/images/icon.png`、`assets/images/icon.ico`；`assets_source/images/icon/` 下 `glyph.svg`、`status_1.svg` 至 `status_3.svg`。
- 移除的 0.9.6 专用资源：`drawable-xxxhdpi/ic_launcher_art.webp`、`drawable/ic_launcher_monochrome.xml`、`drawable/ic_launcher_plate.xml`。
- 保留 `assets_source/images/icon/app.svg`，因 `tool/generate_app_icons.dart` 引用该路径；运行该工具会覆盖恢复的定制图标，不要运行。
- 0.8.99 图标与 0.9.5 接近（中间一条更深），如需切换可从标签 `v0.8.99` 取同名文件。

---

## 维护规则
- 本文件作为 `0.9.4 – 0.9.6` 历史基准只读保留。
- 当前版本与后续版本的定制变更记录在 `CUSTOMIZATION_0.9.7_CURRENT.md`（或新版本对应的 `CUSTOMIZATION_<version>_CURRENT.md`）。
