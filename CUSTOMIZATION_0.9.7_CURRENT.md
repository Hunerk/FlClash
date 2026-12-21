# FlClash 0.9.7 Customization — Current

## Build baseline
- FlClash: official v0.9.7, base commit `d488ab617865816df06690b39a98f5a14c9b7f46`.
- Flutter: 3.50.3
- Go: 1.27.3
- Android NDK: r28c (`28.2.13676358`)
- Android target: ARM64 release APK, built with `dart tool/package.dart android --arch arm64 --env stable -v`.
- Concord submodule: official v0.9.7 pin `75f4014f32e149732979cf167485820199263400`.
- Prism UI: upstream v0.9.7 updates merged with the customized navigation implementation; submodule commit `2327f0ed516d03c2ecde9cf933d5a0676583eef6`.

## Floating navigation dock
Use `CUSTOMIZATION_0.9.6_BRANCH_ARCHIVE.md` as the source of truth for customization values.

| Parameter | Value |
|---|---:|
| Bar height | 50.5 dp |
| Horizontal outer edge margin | 12 dp per side |
| Top shadow room | 8 dp |
| Internal bar padding | 3.72 dp per side |
| Floating bar width | 194.974 dp for 3 destinations; 241 dp for 4+ |
| Four-item crowded overlap | 8.25 dp |
| Four-item minimum lens width | 78.12 dp |
| Icon size | 22.51 dp |
| Four-item label | Hidden visually; semantics retained |
| Resting lens width scale | 88% |
| Resting lens height scale | 85% |
| Pressed lens width/height scale | 76.5% |

### Width behavior
- 3 destinations: compact width = `3 × 59.578 + 4 × 3.72 = 194.974 dp`.
- 4 or more destinations: fixed maximum width = **241 dp**.
- Outer screen-edge margins remain 12 dp per side, outside the pill width.
- On narrow screens Flutter may constrain the bar below these target widths.

### Layout and animation
- Floating row is centered; destination labels are visually hidden while semantics labels remain.
- Keep existing spring, drag, hover and lens behavior unchanged.
- Resting selection lens: 88% width and 85% height.
- During press/lift: lens width and height scale to 76.5%.

## Standard navigation bar
- Background: `#F7F7F7`
- Height: 46 dp
- Selected indicator: 55 × 38 dp
- Icon: 28 dp
- Animation: 300 ms
- Selected indicator uses the HCT-derived theme color.

## Android system navigation bar
- Keep the app dock and system navigation area visually blended.
- `systemNavigationBarContrastEnforced: false`.

## App icon resources
- Restore the customized 0.9.5 launcher icon assets and Android mipmap resources on top of the v0.9.7 source.
- Restore Android launcher resources under `android/app/src/main/res/`: `mipmap-*` launcher images/XML, `drawable/ic_launcher_foreground.xml`, `drawable/ic_launcher_foreground_tv.xml`, and `values/ic_launcher_background.xml`.
- Restore `assets/images/icon.png`, `assets/images/icon.ico`, and `windows/runner/resources/app_icon.ico`.
- Restore customized source SVGs: `assets_source/images/icon/glyph.svg` and `status_1.svg` through `status_3.svg`.
- Keep the v0.9.6 app SVG entry point at `assets_source/images/icon/app.svg`. This is the actual path in this repository; do not move it to the repository root.
- Do not run `tool/generate_app_icons.dart`, because it regenerates the newer upstream icon set and overwrites the restored customized launcher resources.
- Remove v0.9.7-only launcher art/glyph/monochrome resources that conflict with the restored 0.9.5 launcher setup. Keep unrelated splash-screen resources.

## Version and maintenance rule
- This record documents the v0.9.7 implementation.
- Historical files `CUSTOMIZATION_0.9.4_BASELINE.md`, `CUSTOMIZATION_0.9.5_CURRENT.md`, and `CUSTOMIZATION_0.9.6_CURRENT.md` remain unchanged.
- Use `CUSTOMIZATION_0.9.6_BRANCH_ARCHIVE.md` as the customization reference for subsequent version upgrades.
