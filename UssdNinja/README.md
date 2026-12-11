# 🥷 USSD Ninja — Dialer Commander

Kotlin + Jetpack Compose. Stores 6-digit numbers (Room), one 4-digit reply, one last-number,
and loops `*277*<6-digit>*<last-number>#` for N rounds, typing the reply into the USSD pop-up
via an AccessibilityService.

## ⚠️ Your network can't reach Google's/Maven's servers — use the cloud build instead
If a local build in Android Studio keeps failing with **"Read timed out"** on the same step even
after several minutes (this happens from some networks/regions where Google's Maven servers are
slow or filtered), stop retrying locally — it will keep failing the same way. Use the included
GitHub Actions workflow instead: GitHub's own servers build the APK for you with no dependency on
your internet connection at all.

1. Make a free account at github.com → click **New repository** → give it any name → Create.
2. On the new repo's page, click **Add file → Upload files**, then drag in **every file and
   folder** from the unzipped `UssdNinja` folder — including the hidden `.github` folder (on
   Windows, drag the whole unzipped folder into the browser window; on Mac, same). Commit.
3. Click the **Actions** tab at the top of the repo. You should see "Build APK" — click it, then
   click **Run workflow → Run workflow** (or just wait, it also runs automatically on upload).
4. Wait 5–10 minutes for the green checkmark.
5. Click the finished run → scroll to **Artifacts** → download **UssdNinja-debug-apk** → unzip it
   → you'll find `app-debug.apk` inside.
6. Copy that APK to your phone (via USB, Google Drive, WhatsApp to yourself, whatever's easiest)
   and tap it to install (allow "install unknown apps" when asked).

This is now the recommended way to get the APK if your local build keeps timing out.

## Build (easy mode)
1. Install Android Studio Koala (2024.1.1) or newer. Unzip this project.
2. **File → Open** → select the `UssdNinja` folder → wait for "Gradle sync" to finish (first time downloads ~1 GB; needs internet).
   The Gradle wrapper (8.9) is included. Android Studio's bundled JDK 17 is used automatically.
3. If Studio asks to install the Android SDK 35 platform, click Install/Accept.
4. Plug in your phone (USB debugging on) → press the green **Run ▶** button.
   Or build an APK: **Build → Build APK(s)**, or run `./gradlew assembleDebug` → `app/build/outputs/apk/debug/`.
5. Use a real phone with a SIM. Emulators can't do USSD.

Troubleshooting: if sync complains about the JDK, set **Settings → Build Tools → Gradle → Gradle JDK = jbr-17** (or newer).

## First run on the phone
1. Dashboard → **Setup Guide**: enable *USSD Ninja Helper* under Accessibility.
   Greyed out on Android 13+? App info → ⋮ → *Allow restricted settings*.
2. Grant Call / Notification permissions (the Start button asks too).
3. Battery → Unrestricted + Autostart (Phone Master on Infinix/Tecno, Device Care on Samsung). Lock the app in Recents.
4. Test with ONE number and 1 round first. When the reply gets typed, the guide shows "auto-typing verified ✔".

## If the OEM blocks automation
- Turn on **Compatibility mode** (accepts USSD dialogs from any window package).
- Otherwise use **Dial-only fallback**: the app dials every code in the queue, puts the reply on the clipboard, you paste + tap Send.

## Notes
- Dialing uses `TelecomManager.placeCall` (works from the foreground service). Dual-SIM: pick SIM in the Runner card.
- Progress is saved after every step, so a killed process offers "Resume" on next launch.
- 5 failures in a row auto-pauses the run so it doesn't burn through the list blindly.
- AccessibilityService apps are restricted on Google Play; this project is intended for sideloading/personal use.

## Security & branding (new)
- **App logo:** a lime shuriken ("ninja star") adaptive icon — `app/src/main/res/mipmap-anydpi-v26/` + the vector drawables it references. Shows correctly on Samsung/One UI, Infinix/Tecno and stock Android launchers, including the Android 13+ monochrome/themed-icon mode.
- **Login screen:** username `aatam` / password `#Aatam123`, checked as salted SHA-256 hashes (not stored as plain text in the compiled app). 5 wrong tries locks the session until the app is restarted.
- **Biometric unlock:** if the phone has fingerprint/face/PIN set up, a "Use fingerprint / face / PIN" button appears as a faster path in besides the password.
- **Auto re-lock:** leaving the app in the background for 2+ minutes re-locks it on return (skipped while a run is actively dialing, so flipping a setting mid-run doesn't log you out).
- **Screenshot/recording block:** `FLAG_SECURE` keeps the dashboard (reply number, last number, live USSD strings) out of screenshots, screen recordings and the Recents thumbnail.
- **Encrypted storage:** the reply number, last number, rounds and settings are stored in `EncryptedSharedPreferences` (AES-256), not plain `SharedPreferences`. Falls back to plain storage only if a device's Keystore is broken, so the app can't crash on launch.
- **Release hardening:** release builds now enable R8 minification + resource shrinking (`app/proguard-rules.pro`). Debug builds (what the GitHub Action builds) are unaffected.
- Changing the login username/password: edit the two `hash(...)` calls near the top of `Auth.kt`.
- **Scope note:** this protects against a casual snooper picking up the phone and against trivial APK-string scraping. It is not protection against someone who fully reverse-engineers the APK (a local-only check never is), and the Numbers database (Room/SQLite) itself isn't encrypted — only the single-slot settings are.

## Resilience & reliability (new)
- **Crash guard:** a process-wide uncaught-exception handler records what/when/why to encrypted storage, cleans up the wake lock and any in-flight USSD step, then hands off to Android's normal crash handling — so a crash leaves a clear trail and a resumable state instead of a silent, stuck app.
- **Error classification (`ErrorKit.kt`):** every failure (busy line, no signal, no SIM, missing permission, helper killed, OEM blocking typing, carrier timeout, storage fault) is classified, explained in plain language, and marked retryable or not — instead of a generic "it broke".
- **Pre-flight device check (`DeviceHealth.kt`):** before each dial the app checks SIM state, airplane mode and call-busy status, and waits briefly (bounded) for a transient condition to clear rather than failing instantly.
- **Classified retries:** a retryable failure (busy line, carrier timeout) gets up to 2 automatic retries with backoff before it's logged as a real failure and the run moves on.
- **Auto-fallback if the helper dies mid-run:** if the OEM kills the accessibility service while a run is active, the app detects it and switches the rest of the queue to dial-only mode automatically (clipboard + manual Send) instead of timing out step after step. The status banner flags this with a "🧩 auto-fallback" chip.
- **Full state preservation:** progress, round, ok/fail counters AND the last ~60 log lines are persisted after every single step. A process death (OEM task-killer, OOM, crash) loses at most the one step that was in flight — Resume picks up with the real counters and recent history intact, not reset to zero.
- **Graceful degradation:** if the Numbers vault (Room/SQLite) fails to open or a query throws, only the Numbers card shows a storage-fault message — Reply, Last-number and Runner settings keep working normally, because they're stored separately.
- **Environment compatibility:** the Runner card detects devices with no telephony radio (Wi-Fi-only tablets) and disables Start with a clear explanation instead of crashing on the first dial attempt.
- **Diagnostics card:** a live self-check (telephony, SIM, airplane mode, call-busy, helper connection, battery, vault health) plus crash history with a one-tap "re-run self-check" and "clear" button.

## Get the APK WITHOUT Android Studio (cloud build)
1. Create a free GitHub account → New repository → upload ALL files of this folder (including the hidden `.github` folder).
2. Open the **Actions** tab → "Build APK" → wait ~5–8 min (or press **Run workflow**).
3. Open the finished run → **Artifacts → UssdNinja-debug-apk** → download, unzip, copy `app-debug.apk` to your phone and install
   (allow "install unknown apps"). On Android 13+ then do App info → ⋮ → *Allow restricted settings* before enabling Accessibility.

## "Read timed out" while building the APK (checkDebugAarMetadata, mergeDebugResources, etc.)
Also a slow/unstable network — this time while downloading the *libraries themselves* (Room,
Compose, security-crypto, biometric...), not Gradle itself. Already-downloaded pieces are cached,
so retrying is usually fast the second time.
1. Just click **Build → Rebuild Project** again (or re-run the GitHub Action). Gradle now retries
   a stalled download up to 10 times with backoff, and a second attempt reuses whatever it already
   fetched instead of starting over.
2. Still timing out on the same library? Switch networks (mobile data vs Wi-Fi, or a different
   Wi-Fi) if one is blocking/throttling Google's or Maven Central's servers — the project also
   lists Aliyun mirrors as a fallback, which helps most from some regions/ISPs.
3. Once a sync fully succeeds, later builds that don't add new dependencies will use the local
   Gradle cache and won't need network at all.

## "Could not install Gradle distribution ... Read timed out"
Slow/blocked network, not a code error. Press Sync again (timeout is now 10 min). Still failing: download
https://services.gradle.org/distributions/gradle-8.9-bin.zip with a download manager, then set in
`gradle/wrapper/gradle-wrapper.properties`: `distributionUrl=file\:///C:/Users/YOU/Downloads/gradle-8.9-bin.zip`
