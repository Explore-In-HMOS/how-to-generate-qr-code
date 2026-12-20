# How to generate QR Code

HarmonyOS smart watch codelab that turns user text into a QR code in two ways: the built-in ArkUI `QRCode` component, and Scan Kit `generateBarcode.createBarcode`, which returns a `PixelMap` shown in an `Image`. The input page has a text area and two buttons that push the two result pages on a `Navigation` stack with the text as parameter. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `navDestination` builder map (no route map file) |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Scan Kit (`generateBarcode`, `scanCore`), Image Kit (`image.PixelMap`), ArkUI `QRCode` component |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/QRInputPage.ets` | Entry page: `TextArea`, "By Component" and "By Scan Kit" buttons, `Navigation` host with `PageMap` |
| `entry/src/main/ets/pages/QRGenerateComponentPage.ets` | `NavDestination` rendering `QRCode(text)` |
| `entry/src/main/ets/pages/QRGenerateKitPage.ets` | `NavDestination` calling `generateBarcode.createBarcode` (220 px, margin 3, error level H), releases the `PixelMap` in `aboutToDisappear` |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `pages/QRInputPage` |
| `entry/src/ohosTest/`, `entry/src/test/` | Template Hypium tests only |

## Gotchas

- The Scan Kit image is not rendered in the Previewer; test that page on a watch or the emulator.
- Each result page reads its text with `pageStack.getParamByName('<PageName>')[0]`; keep the route name and the `PageMap` branch in sync when renaming.
- Release the Scan Kit `PixelMap` when the page goes away.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
