# ⌚ Lupus WearOS Patches

Patches for Wear OS apps I use, built with the [Morphe](https://morphe.software) patcher.

## 📥 How to use these patches

Add this repo as a patch source in Morphe Manager:

`https://github.com/LWLupus/Lupus-WearOs-Patches`

Or use the button below:

<a href="https://morphe.software/add-source?github=LWLupus/Lupus-WearOs-Patches">
  <img src=".github/assets/add-to-morphe.svg" alt="Add to Morphe" height="48">
</a>

The apps in `PulledSplitApks` are split APKs (base + `split_config.*.apk`). Either feed Morphe Manager
an `.apks` / `.xapk` bundle made from the split folder, or let Morphe Desktop merge the splits before patching.

## 🩹 Patches list

<!-- PATCHES_START -->

| App | Package | Supported version | Patch | What it does |
|---|---|---|---|---|
| Wrist Chess | `net.kusik.wristchess` | 1.12.0 (197) | **Unlock Pro** | Treats the RevenueCat `pro` entitlement as active, removing the Pro paywall and enabling the Pro features. |
| FingerGun-MotionGame | `com.MustBeFun.FingerGunMotionGame` | 0.5.1 (21) | **Unlock VIP (Pro)** | Treats the one-time VIP purchase as owned, removing the Pro paywall and unlocking all VIP games. Requires the `armeabi-v7a` split with `libil2cpp.so`. |

> **Asphalt Track Star** (`com.gameloft.android.GloftA6GP`, 1.1.6) was also inspected, but no patch is
> included: the app is free with no ads and no in-app purchases (its embedded J2ME jar is the `NONIGP`
> build and the manifest has no `INTERNET` permission), so there is no premium tier to unlock.

<!-- PATCHES_END -->

## 🔍 Patch details

### Wrist Chess — Unlock Pro

Wrist Chess checks Pro through RevenueCat. The helper `cf6.d(CustomerInfo)` returns whether the `pro`
entitlement is active; its result feeds `StoreState.isPro`, which drives the Pro state of the app.
The patch replaces that method with `return true`. Because it runs on every customer-info update, the
cached entitlement (offline start) and freshly fetched purchases both report Pro.

The fingerprint anchors on the `"pro"` entitlement lookup in `LinkedHashMap.get` rather than on the
obfuscated class/method name, so it keeps working after R8 renames classes in a new release.

### FingerGun-MotionGame — Unlock VIP (Pro)

FingerGun is a Unity IL2CPP game. Its native code lives in `lib/armeabi-v7a/libil2cpp.so`, inside
`split_config.armeabi_v7a.apk`.

`MainUI.OnEnable()` reads `InGamePurchaseProcesser.get_IsLock()`, stores `!IsLock` as the global Pro
flag, and every `GameModeLevelManager` uses that flag (`CanPlayThisGame()` → `LockUI.SetLockState()`).
The patch replaces two ARM32 functions in `libil2cpp.so`:

- `InGamePurchaseProcesser.get_IsLock()` → always `false`
- `InGamePurchaseProcesser.CheckIfProductPurchased(string)` → always `true`

Each function is located by a unique byte signature taken from its compiled body. If a future version
changes those bytes the patch fails with a clear error instead of corrupting the library.

## 🛠️ Building locally

Requirements: JDK 21 and the Android SDK (the Morphe patches Gradle plugin resolves the rest).

```bash
./gradlew buildAndroid
```

The bundle is written to `patches/build/libs/patches-*.mpp` and can be loaded in Morphe Desktop or
Morphe Manager like any other patch bundle.

Useful tasks:

- `./gradlew generatePatchesList` — regenerate `patches-list.json` from the built bundle.
- `./gradlew generateSigningKey` — create a release signing key pair (see the Morphe documentation).

Releases are created by `.github/workflows/release.yml` from semantic commits (`feat:`, `fix:`,
`chore:`) on `dev` (pre-release) and `main` (stable). Do not edit generated files
(`patches-list.json`, `patches-bundle.json`, `PATCHES.md`, `CHANGELOG.md`) by hand.

## 📜 License

Lupus WearOS Patches are licensed under the [GNU General Public License v3.0](LICENSE).

This project is not affiliated with or endorsed by Morphe, Google, Gameloft, Kusik, or MustBeFun.
All app names and trademarks belong to their respective owners. Patches are provided for personal
use on apps you own; you are responsible for how you use them.
