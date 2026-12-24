# FlClash 0.9.7 定制说明（当前版本）

## 构建基准
- FlClash：官方 `v0.9.7`，上游基准提交 `d488ab617865816df06690b39a98f5a14c9b7f46`。
- Flutter：`3.50.3`
- Go：`1.27.3`
- Android NDK：r28c（`28.2.13676358`）
- Android 构建目标：ARM64 Release APK，构建命令为 `dart tool/package.dart android --arch arm64 --env stable -v`。
- `concord` 子模块：官方 `v0.9.7` 固定提交 `75f4014f32e149732979cf167485820199263400`。
- `plugins/prism_ui` 子模块：已合入上游 `v0.9.7` 更新并保留定制导航栏实现，子模块提交 `2327f0ed516d03c2ecde9cf933d5a0676583eef6`。

## 悬浮底栏（Floating Navigation Dock）

代码位置：`plugins/prism_ui/lib/navigation_dock.dart`（子模块仓库 `Hunerk/prism_ui`）。

| 参数 | 数值 |
|---|---:|
| 底栏高度 `_barHeight` | 50.5 dp |
| 左右外边距 `_edgeMargin` | 每侧 12 dp |
| 顶部阴影空间 `_shadowRoom` | 8 dp |
| 底栏内边距 `_barPadding` | 每侧 3.72 dp |
| 单个菜单项最大宽 `_maxItemExtent` | 59.578 dp |
| 悬浮底栏宽度 | 3 项：193.614 dp；4 项及以上：241 dp |
| 四项拥挤重叠 `_crowdedOverlap` | 8.25 dp |
| 四项最小选中框宽度 `_minFourLens` | 78.12 dp |
| 图标大小 `_iconSize` | 22.51 dp |
| 菜单文字 | 视觉隐藏，保留无障碍 `Semantics.label` |
| 静止选中框宽度缩放 | 88%（`0.88`） |
| 静止选中框高度缩放 | 85%（`0.85`） |
| 按压/抬起时选中框宽、高缩放 | 76.5%（`0.765`） |

### 宽度规则
- **3 项菜单**：紧凑宽度 = `3 × 59.578 + 4 × 3.72 = 193.614 dp`（已修正旧文档中的算术笔误 `194.974 dp`）。
- **4 项及以上菜单**：固定最大宽度 **`241 dp`**。
- 屏幕左右外边距始终为每侧 `12 dp`（在胶囊底栏宽度之外）。
- 在较窄屏幕上，Flutter 允许将底栏宽度约束至目标宽度以下。

### 高度计算
- 悬浮胶囊高度：`50.5 dp`。
- 顶部阴影空间：`8 dp`。
- 底部安全边距：`max(12 dp, 系统底部 inset)`。
- 总布局高度：`8 + 50.5 + 底部安全边距`。

### 布局与动画
- 悬浮底栏内容居中，隐藏文字标签，仅保留图标与读屏 `Semantics.label`。
- 保持原有弹簧、拖拽、悬停及透镜（lens）交互不变。
- 静止选中框缩放为宽 `88%`、高 `85%`。
- 按压/抬起期间，选中框宽、高按 `lift` 插值缩放至 `76.5%`。

## 固定底栏（Standard NavigationBar）

代码位置：`plugins/prism_ui/lib/navigation_bar.dart`。

- 背景色：`#F7F7F7`
- 高度：46 dp
- 选中指示器：55 × 38 dp（`AppShape.full`）
- 图标大小：28 dp
- 动画时长：300 ms（`Curves.easeInOutCubicEmphasized`，透明度 0→1，整体缩放 0.85→1）
- 选中指示器颜色：基于 HCT 的主题次色（`colorScheme.secondary` 的色相与色度，浅色模式 tone `90`、深色模式 tone `4`，透明度 `0.85`）
- 仅显示图标，保留无障碍 `Semantics.label`

## Android 系统导航栏

代码位置：`lib/manager/theme_manager.dart`。

- 保持应用底栏与系统导航区域视觉融合。
- 设置 `systemNavigationBarContrastEnforced: false`。

## 应用图标资源
- 在 `v0.9.7` 源码基础上恢复定制的 `0.9.5` 启动图标与 Android `mipmap` 资源。
- 恢复 `android/app/src/main/res/` 下的：`mipmap-*` 图标图片与 XML、`drawable/ic_launcher_foreground.xml`、`drawable/ic_launcher_foreground_tv.xml`、`values/ic_launcher_background.xml`（`#F7F9FB`）。
- 恢复 `assets/images/icon.png`、`assets/images/icon.ico` 与 `windows/runner/resources/app_icon.ico`。
- 恢复定制源 SVG：`assets_source/images/icon/glyph.svg` 以及 `status_1.svg` 至 `status_3.svg`。
- 保留 `assets_source/images/icon/app.svg` 原路径，不要移动至仓库根目录。
- **不要运行 `tool/generate_app_icons.dart`**，否则会重新生成新版上游图标并覆盖已恢复的定制启动图标资源。
- 移除与恢复的 `0.9.5` 启动图标冲突或不再被引用的资源：`drawable-xxxhdpi/ic_launcher_halo.webp`、`drawable/ic_launcher_art.xml`、`drawable/ic_launcher_glyph.xml`、`drawable/ic_launcher_monochrome.xml` 与 `drawable/ic_launcher_plate.xml`。保留与启动图标无关的开屏资源（`ic_splash.xml`、`ic_splash_glyph.xml`）。

## 版本与维护规则
- 本文件记录当前 `v0.9.7` 的实际定制实现，作为后续版本升级的定制参照。
- `0.9.4 – 0.9.6` 的历史定制记录已整合至 `CUSTOMIZATION_BASELINE.md`，只读保留。
