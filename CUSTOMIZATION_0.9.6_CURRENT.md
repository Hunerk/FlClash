# FlClash 0.9.6 Customization — Current

## Build baseline
- FlClash: official v0.9.6, base commit `dc3f620159197a3bfeb99f6d70185266d314de42`.
- Flutter: 3.50.2
- Go: 1.27.3
- Android NDK: r28c (`28.2.13676358`)
- Android target: ARM64 release APK, built with `dart tool/package.dart android --arch arm64 --env stable -v`.
- Prism UI base: `be311026e8951345a39a9152559aa924fd9dc021`, with this repository's custom changes.

## Floating navigation dock

### Fixed parameters
| Parameter | Value |
|---|---:|
| Bar height | 50.5 dp |
| Horizontal outer edge margin | 12 dp per side |
| Top shadow room | 8 dp |
| Internal bar padding | 3.72 dp per side |
| Floating bar width | 251 dp (all destination counts) |
| Four-item crowded overlap | 8.25 dp |
| Four-item minimum lens width | 78.12 dp |
| Icon size | 22.51 dp |
| Four-item label | Hidden visually; semantics retained |
| Resting lens width scale | 88% |
| Resting lens height scale | 85% |
| Pressed lens width/height scale | 76.5% |

### Floating bar width — fixed at 251 dp

The previous implementation had a special branch for five or more destinations:
- Four destinations received a tight width calculated from item extents.
- Five or more destinations received `width: null`, so the floating bar expanded to the available row width.
- When the actual navigation list entered that five-item branch, changing the four-item width value had no visible effect, even though the bar height changed.

The width is now applied uniformly to every destination count using both a maximum constraint and a tight `SizedBox(width: 251)`. This changes the actual layout width rather than only changing an unused four-item cap.

- Target pill width: **251 dp** for Android mobile navigation, including five-item layouts.
- Outer screen-edge margins: **12 dp per side**, outside the pill width.
- On a screen too narrow to fit 251 dp plus both margins, Flutter constrains the bar to the available width.

### Height calculation
- Floating pill height: `50.5 dp` (reduced by exactly 2 dp from 52.5 dp).
- Top shadow room: `8 dp`.
- Bottom safe-area margin: `max(12 dp, system bottom inset)`.
- Total dock layout height: `8 + 50.5 + bottom safe-area margin`.

## Floating dock layout and visual behavior
- Floating row is centered.
- No visible destination labels; accessible semantics labels remain.
- Resting selection lens: 88% width and 85% height.
- During press/lift: lens width and height scale to 76.5%.
- Keep the existing spring, drag, hover, and lens behavior unchanged.

## Standard navigation bar
- Background: `#F7F7F7`
- Height: 46 dp
- Selected indicator: 55 × 38 dp
- Icon: 28 dp
- Animation: 300 ms
- Selected indicator uses the HCT-derived theme color.
- System navigation bar remains visually blended with the app bar; contrast enforcement disabled.

## App icon resources
- Restore the customized 0.9.5 launcher icon assets and Android mipmap resources.
- Keep the 0.9.6 `assets_source/app.svg` entry point.
