# How to Build Multilingual Watch

HarmonyOS smart watch codelab for an internationalized watch face ("i18n Watch Face Codelab"). On start it reads the system language, preferred languages, region, 24-hour setting and RTL state with `@ohos.i18n`, picks the best of four app locales (`en-US`, `de-DE`, `zh-CN`, `ar-EG`) and shows a round dial with the time, the full localized date and three complications (steps, battery %, today's spend). A language picker and a 24-hour toggle change the dial live, Arabic mirrors the dial (RTL), and a "Live regional format preview" table renders the same time, number, currency and decimal separator in all four locales. Complication labels come from locale resource folders; the dial strings are assembled on a Worker thread every second. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/Index`), one `ThreadWorker` |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); `AppScope/app.json5` also sets `minAPIVersion`/`targetAPIVersion` 12 |
| Kits | Localization Kit (`@ohos.i18n`, `@ohos.intl`, `resourceManager.getOverrideResourceManager`), `@ohos.worker`, `@Sendable` class for the worker payload, Ability Kit |
| Permissions | None |
| Bundle | `com.hmosdemos.wearable.how_to_build_multilingual_watch` |
| Tested on | Huawei Watch 5, HarmonyOS wearable emulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | System locale summary, dial, locale buttons, 24-hour toggle, preview table; starts the worker and a 1 s ticker |
| `entry/src/main/ets/workers/format.worker.ets` | Formats time, date, steps, battery and spend for the active locale (registered in `entry/build-profile.json5` `sourceOption.workers`) |
| `entry/src/main/ets/model/SendableResources.ets` | `@Sendable SendableResource` (locale, currency, three labels) and a per-locale cache class `SendableResourceManager` (app code, not the Localization Kit `sendableResourceManager`) |
| `entry/src/main/ets/model/Globalization.ets` | `@ohos.i18n` wrapper: system info, RTL check, best-locale match |
| `entry/src/main/ets/model/LocaleFormatter.ets` | `Intl` wrapper used by the preview table |
| `entry/src/main/ets/model/LocaleCatalog.ets` | `SUPPORTED_LOCALES` (tag, resource qualifier, label, currency) |
| `entry/src/main/ets/model/StringResources.ets` | Resource manager helper; not used |
| `entry/src/main/ets/components/` | `WatchDial` (300 x 300 dial, honors `isRTL`), `Complication`, `FormatPreview` |
| `entry/src/main/resources/{en_US,de_DE,zh_CN,ar_EG}/element/string.json` | `label_steps`, `label_battery`, `label_spend`, `greeting` per locale |

## How localization works

- Labels for a locale are read once through `getOverrideResourceManager` with that locale and cached; switching locale in the app does not change the system language.
- The UI thread posts `{ resource, hour12, timestamp, values }` to the worker every second and copies the result into `@State`.
- To add a locale: add an entry to `SUPPORTED_LOCALES`, a matching `resources/<qualifier>/element/string.json` with the same keys, and check that its currency code is valid for `Intl.NumberFormat`.
- The preview table's `sampleTime` is taken at build time, so its time column does not tick.
- The ticker is cleared and the worker terminated in `aboutToDisappear`; keep both.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (SDK API 21); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`. Release builds enable obfuscation (`entry/obfuscation-rules.txt`).
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Every locale folder must define the same string keys as `base`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
