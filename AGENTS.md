# Istanbul Travel Lite

Offline city guide for SportWatch with 14 Istanbul museums, palaces, towers and mosques. The home page lists the places with photos and a category filter; the detail page shows description, address, opening hours and similar places; "Buy Ticket" opens a page with a QR code of the ticket link to scan with a phone. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, `apiType: faMode`). No ArkTS, no `module.json5` |
| SDK | `compatibleSdkVersion` 5.1.0(18), `targetSdkVersion` 6.0.1(21) |
| System modules | `@system.device` (window width), `@system.file` (raw file source), `@ohos.router` |
| Permissions | None |
| Supported devices | GT 4/5/6, GT 4/5 Pro, Fit 3/4, D2, Ultimate (README device list) |

## Layout

Paths are under `entry/src/main/js/MainAbility/` unless they start with `entry/`.

| Path | Role |
|---|---|
| `pages/index/` | Place list, filtered by the selected category |
| `pages/category/` | Category picker |
| `pages/detail/` | Place details, similar places, screen-size specific widths |
| `pages/qr/` | `qrcode` component with the ticket link |
| `common/fileUtils.js` | Chooses the data source |
| `common/fileUtilsInline.js` | All places as a JS array; the active source |
| `common/fileUtilsRawfile.js` | Reads the places from raw files |
| `common/images/places/<n>.jpg` | Photo of place `n` |
| `entry/src/main/resources/rawfile/places/` | `manifest.json` (`count`), `<n>.json` per place, `template.json` for new ones |

## Before it runs

- `common/fileUtils.js` imports `./fileUtilsInline`, which works on the simulator. Its comment says to switch the import to `./fileUtilsRawfile` for physical devices.

## Data model

- A place has no stored index: `pages/index/index.js` sets `originalIdx` from the array position, and that number selects the photo. Order in `fileUtilsInline.js`, raw file names and photo names must therefore match.
- To add a place: append it to `fileUtilsInline.js`, add `<n>.json` and `<n>.jpg`, and raise `count` in `manifest.json`.
- `type` must be one of `allCategories` in `pages/index/index.js`: Archaeology, Palace, Tower, Museum, Fortress, Mosque.
- An empty `ticketPurchaseLink` hides the ticket button. A night opening time of `00:00` means no night hours.
- `detail.js` also parses full description, coordinates, night hours and contact data, but the page does not show them.
- Route params are strings: places are passed with `JSON.stringify` and parsed in `onInit`. Pages use `router.replace`, so "back" is an explicit replace on right swipe.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later and let it sync.
2. `signingConfigs` in `build-profile.json5` is empty. For a physical watch, configure signing in DevEco Studio and do not commit the result.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on the SportWatch emulator: [Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator). Physical watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Keep the inline and raw file copies of the places in step.
- Lite JS only: `@system.*` modules and `@ohos.router`; no `@kit.*` imports, no ArkUI components.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
