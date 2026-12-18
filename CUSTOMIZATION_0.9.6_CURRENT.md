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
| Four-item item extent | 59.578 dp |
| Four-item crowded overlap | 8.25 dp |
| Four-item minimum lens width | 78.12 dp |
| Icon size | 22.51 dp |
| Four-item label | Hidden visually; semantics retained |
| Resting lens width scale | 88% |
| Resting lens height scale | 85% |
| Pressed lens width/height scale | 76.5% |

### Four-item bar width — exact constraint

The 12 dp value is the **outer screen-edge margin**, not the bar width. The previous implementation only put a `maxWidth` ceiling on a loosely constrained child. A maximum constraint does not force the child to occupy that width, so changing the ceiling alone did not guarantee a visible width change.

The four-item bar now receives a tight `SizedBox` width. Its width is calculated as:

`Wbar = 4 × E + 4 × P`

Where:
- `E = 59.578 dp` is the per-item extent.
- `P = 3.72 dp` is the internal padding on each side of each of the four item slots.

Calculation:
- Item area: `4 × 59.578 = 238.312 dp`
- Internal padding: `4 × 3.72 = 14.880 dp`
- **Exact four-item bar width: `238.312 + 14.880 = 253.192 dp`**

This is the visible pill's layout width, including its internal horizontal padding. The external 12 dp screen-edge margins are outside this width and are not added to the pill width.

### Screen-width behavior

Let `S` be the available screen width:
- Outer horizontal margins reserve `12 + 12 = 24 dp`.
- Available width for the bar: `S - 24 dp`.
- Actual width: `min(253.192 dp, S - 24 dp)`.
- If `S >= 277.192 dp`, the bar is exactly `253.192 dp` wide and centered.
- If `S < 277.192 dp`, Flutter's parent constraints reduce the tight width to fit the available `S - 24 dp`; the 12 dp outer margins remain.

The four-item width is forced by `SizedBox(width: 253.192)`, not merely suggested by `ConstrainedBox(maxWidth: 253.192)`. This is the key correction that makes the target width effective.

### Height calculation
- Floating pill height: `50.5 dp` (reduced by exactly 2 dp from 52.5 dp).
- Top shadow room: `8 dp`.
- Bottom safe-area margin: `max(12 dp, system bottom inset)`.
- Total dock layout height: `8 + 50.5 + bottom safe-area margin`.

## Floating dock layout and visual behavior
- Four-item row is centered.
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
