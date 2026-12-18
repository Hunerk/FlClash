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
| Bar height | 52.5 dp |
| Horizontal outer edge margin | 12 dp per side |
| Top shadow room | 8 dp |
| Internal bar padding | 3.72 dp per side |
| Maximum item extent | 59.578 dp |
| Four-item crowded overlap | 8.25 dp |
| Four-item minimum lens width | 78.12 dp |
| Icon size | 22.51 dp |
| Four-item label | Hidden visually; semantics retained |
| Resting lens width scale | 88% |
| Resting lens height scale | 85% |
| Pressed lens width/height scale | 76.5% |

### Total width calculation (four destinations)

The 12 dp value is the **outer screen-edge margin**, not the bar's own width. It reserves 12 dp on the left and 12 dp on the right. The bar width is independently limited by the four-item width constraint.

The current width cap uses:
`Wbar = N × E + 4 × P`

Where:
- `N = 4` destinations
- `E = 59.578 dp` maximum item extent
- `P = 3.72 dp` internal bar padding

Calculation:
- Four item extents: `4 × 59.578 = 238.312 dp`
- Padding allowance: `4 × 3.72 = 14.880 dp`
- **Maximum floating bar width: `238.312 + 14.880 = 253.192 dp`**

The previous `E = 60.078 dp` produced:
`4 × 60.078 + 4 × 3.72 = 255.192 dp`.

That was 2.000 dp wider than the requested calibration. The item extent is therefore calibrated to `59.578 dp`, reducing the four-item width cap by exactly 2 dp while leaving height, icon size, padding, overlap, lens behavior, and 12 dp outer margins unchanged.

### Screen-width behavior

Let the available screen width be `S`:
- Usable width after outer margins: `S - 2 × 12 = S - 24 dp`.
- Actual bar width is capped at `min(253.192 dp, S - 24 dp)`.
- When `S >= 277.192 dp`, the bar uses its 253.192 dp cap and is centered; the remaining side clearance is `(S - 253.192) / 2` on each side.
- When `S < 277.192 dp`, the bar contracts to the available `S - 24 dp`; the 12 dp outer margins remain.

The 12 dp margins therefore determine the minimum distance from the screen edges on narrow screens, but do not determine the normal four-item bar width on wider phones.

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
