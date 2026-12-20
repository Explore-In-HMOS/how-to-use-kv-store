# How to store key-value data

HarmonyOS smart watch codelab for the ArkData distributed KV store used locally. An `ArcList` page has a text input and **Add Data**, **Read Data** and **Delete Data** buttons that put, get and delete the key `name` in a single-version KV store; a `dataChange` subscription (local) appends every insert, update and delete of that key to a history list shown below. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page with `ArcList`/`ArcListItem` |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkData (`distributedKVStore`), ArkUI (`ArcList`), Basic Services Kit |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.how_to_use_kv_store` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Creates the `KVManager` with `createKVManager` and registers the singleton |
| `entry/src/main/ets/lib/KVManager.ets` | Singleton wrapper: lazy `getKVStore` (`storeID`, SINGLE_VERSION, S3, no encryption, no auto sync), `setValue`, `getValue`, `remove`, `deleteStore` |
| `entry/src/main/ets/pages/Index.ets` | UI, `dataChange` subscription in `onPageShow`, change history |

## Data flow

- `KVManager.getInstance(kvManager)` must run in `EntryAbility` before the page is built; the page calls `getInstance()` without an argument and gets `undefined` otherwise.
- The store is created lazily by `getStore()` on first page show.
- `onPageShow` subscribes to `dataChange` each time it runs and never unsubscribes; returning to the page adds another listener.
- The `bundleName` passed to `createKVManager` in `EntryAbility.ets` and the app id in `deleteStore()` are hard-coded strings; they must match the bundle name in `AppScope/app.json5`.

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
