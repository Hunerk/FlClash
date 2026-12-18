# FlClash 0.9.6 当前修改记录

基于上游 concord-net/FlClash v0.9.6（提交 `dc3f620`），按 `CUSTOMIZATION_0.9.5_CURRENT.md` 只带底栏定制，并恢复 0.9.5 应用图标；不做外部资源入口的恢复。0.9.5 最终版见 `CUSTOMIZATION_0.9.5_CURRENT.md`（FlClash 标签 `hunerk-0.9.5-final`，prism_ui 同名标签）。

## 0.9.6 同步说明
- 上游 0.9.6 把核心改成 `concord` 子模块（Rust），旧的 `core/Clash.Meta` 已移除。
- `plugins/prism_ui` 继续使用 Hunerk/prism_ui：先把上游 prism_ui `be31102` 合并进来，再保留下面的底栏定制。合并时唯一冲突是悬浮底栏的两个常量，保留定制值（`_crowdedOverlap` 8.25、`_minFourLens` 78.12；上游为 20、94）。
- 构建流程 `.github/workflows/build-arm64-apk.yml` 已按 0.9.6 更新：Flutter 3.50.2、Go 1.27.3、NDK r28c，新增下载 CA 证书的步骤（`concord/assets/ca-certificates.crt`），标签 v0.9.6。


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
回退点：FlClash 提交 `b3c16d2` 起（prism_ui `f1c7883`，黑色方块选中框）；当前版本对应 prism_ui 提交 `348c6bf`；椭圆 57 × 38.3 的版本为 `ab95a78`；选中框 45 × 40 的版本为 `b267c4f`。

| 项目 | 数值 |
|---|---|
| 整体高度 `_height` | 46 dp |
| 选中框 `_box` | 宽 55 × 高 38 dp，实心填充，形状同悬浮底栏选中框（`AppShape.full`，圆角超椭圆，看起来像圆角长方形） |
| 图标 `_iconSize` | 28 dp |
| 文字 | 无；`Semantics.label` 仍用菜单名（读屏用） |

- 内容排列：只有图标，`Center` 居中，选中框与图标叠放（`Stack`）。
- 参考：悬浮底栏四个菜单时，静止选中框约 57 × 38.3 dp。
- 选中框颜色（与悬浮底栏选中框同色，淡蓝）：取 `colorScheme.secondary` 的色相和色度，亮度浅色模式 90、深色模式 4，透明度 85%（`withValues(alpha: 0.85)`）。
- 图标颜色：选中为 `colorScheme.primary`（蓝），未选中为 `colorScheme.onSurface`（黑）。
- 选中框动画：300 ms，`Curves.easeInOutCubicEmphasized`；透明度 0→1，整体缩放 0.85→1（`scale`）。
- 历史选中框样式（可按提交回退，均为 prism_ui）：黑色圆角方块 40×34 `f1c7883`；36×37 圆角 9 `92054b5`；黑色圆环 `4b18e88`、`d4a6d0a`、`8d8e276`；淡蓝圆环 `6edecce`；深蓝圆环 `7431845`。

### 两个版本相同的系统栏设置
- `theme_manager.dart` 里 `systemNavigationBarContrastEnforced: false`：系统导航栏透明、关闭对比度遮罩，底栏背景延伸到三键栏下方，与系统栏融为一体，无分界线。

## 应用图标（恢复 0.9.5 的图标）
- 0.9.6 新图标（彩色玻璃渐变）已撤回，Android 启动图标换回 0.9.5 的蓝紫色三条加圆点。
- 恢复的文件：`android/app/src/main/res/` 下 `mipmap-*` 的 `ic_launcher*.webp` 和 `ic_launcher*.xml`、`drawable/ic_launcher_foreground*.xml`、`values/ic_launcher_background.xml`；`assets/images/icon.png`、`icon.ico`；`assets_source/images/icon/` 下 `glyph.svg`、`status_1~3.svg`。
- 删除的 0.9.6 专用资源：`drawable-xxxhdpi/ic_launcher_art.webp`、`drawable/ic_launcher_monochrome.xml`、`drawable/ic_launcher_plate.xml`（0.9.5 的图标不引用它们）。
- 保留 `assets_source/images/icon/app.svg`，只因为 `tool/generate_app_icons.dart` 引用它；运行该工具会重新生成 0.9.6 图标，不要运行。
- 0.8.99 的图标与 0.9.5 很接近（中间一条更深），如要换成 0.8.99 的，取标签 `v0.8.99` 里同名文件即可。

## 后续变更
- 以后所有修改只追加/更新本文件；0.9.4 基准和 0.9.5 最终记录保持不变。
