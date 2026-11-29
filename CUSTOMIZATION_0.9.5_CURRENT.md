# FlClash 0.9.5 当前修改记录

## 悬浮底栏
- 高度：52.5 dp；四项总宽：242 dp，居中
- 内边距：3.72 dp；两侧边距：12 dp
- 最大菜单项宽：60.078 dp；选中框最小宽：78.12 dp
- 图标：22.51 dp；隐藏菜单文字
- 静止选中框：宽 88%（乘数 0.88），高 85%（乘数 0.85）
- 长按动态框：宽、高均为原始计算尺寸的 76.5%（乘数 0.765）

## 普通 NavigationBar（固定底栏）

代码位置：`plugins/prism_ui/lib/navigation_bar.dart`（子模块，仓库 Hunerk/prism_ui）。FlClash 里用它的是 `lib/pages/home.dart`，系统栏设置在 `lib/manager/theme_manager.dart`。
两个版本都是：背景色 #F7F7F7；底栏外层 `Surface` + `SafeArea`；每个菜单项等宽（`Expanded`）、点击区是整个格子（`PressRegion`）。

### 版本一：带文字版（旧版，最终数值）
回退方式：FlClash 回到提交 `e5ea08e`（对应 prism_ui 提交 `8b40580`）。也可以按下面数值手动改 `navigation_bar.dart`。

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
- 选中框颜色（与悬浮底栏选中框同色）：取 `colorScheme.secondary` 的色相和色度，亮度（tone）浅色模式 90、深色模式 4，透明度 85%（`withValues(alpha: 0.85)`）。显示为淡蓝色。
- 选中框动画：500 ms，`Curves.easeInOutCubicEmphasized`；透明度 0→1，横向缩放 0→1（`scaleX`）。
- 颜色：选中图标 `primary`，未选中图标 `onSurfaceVariant`；选中文字 `onSurface`，未选中文字 `onSurfaceVariant`。
- 无障碍：未单独设置标签（文字本身可读）。

### 版本二：不带文字版（新版，当前使用）
回退方式：FlClash 提交 `b3c16d2` 及之后（对应 prism_ui 提交 `f1c7883`）；选中框 36 × 37、圆角 9 的版本对应 prism_ui 提交 `92054b5`；圆环选中圈（46 dp 高、留白 1.5、线宽 2.5、深一些的蓝，当前）对应 prism_ui 提交 `7431845`；线宽 2.5、淡蓝（亮度 90，透明度 85%）的版本为 `6edecce`；46 dp 高、留白 1.5、线宽 3.5、黑色的版本为 `8d8e276`；48 dp 高、留白 1、线宽 3 的版本为 `d4a6d0a`；线宽 2 dp 的版本为 `4b18e88`。

| 项目 | 数值 |
|---|---|
| 整体高度 `_height` | 46 dp |
| 选中圈 `_ring` | 圆环，外径 36 dp（图标 28 + 2 × (留白 1.5 + 线宽 2.5)），离图标 1.5 dp，线宽 2.5 dp |
| 图标 `_iconSize` | 28 dp |
| 文字 | 无；`Semantics.label` 仍用菜单名（读屏用） |

- 内容排列：只有图标，`Center` 居中，选中框与图标叠放（`Stack`）。
- 选中圈：只描边不填充，`BoxShape.circle` + `Border.all(width: 2.5)`；颜色为与原版选中框同色相的深一些的蓝：取 `colorScheme.secondary` 的色相，色度不低于 36，亮度浅色模式 70、深色模式 60，不透明。
- 颜色：选中和未选中图标都是 `onSurface`（黑色）；选中时由蓝色外圈区分。
- 选中框动画：300 ms，`Curves.easeInOutCubicEmphasized`；透明度 0→1，圆圈整体缩放 0.85→1（`scale`）。

### 两个版本相同的系统栏设置
- `theme_manager.dart` 里 `systemNavigationBarContrastEnforced: false`：系统导航栏透明、关闭对比度遮罩，底栏背景延伸到三键栏下方，与系统栏融为一体，无分界线。

## 后续变更
- 以后所有修改只追加/更新本文件；0.9.4 基准文件保持不变。
