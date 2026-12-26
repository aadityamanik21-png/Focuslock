# FocusLock v1.0 (Complete — Phases 1–7)

FocusLock is an original, clean-room native Android digital wellbeing, app blocker, Reels/Shorts shield, focus timer, and strict-mode productivity companion built in **Kotlin + Jetpack Compose (Material 3)**.

## Complete Feature Set
1. **Phone-Only Cloud Build Pipeline (`.github/workflows/build-apk.yml`):** Push to GitHub and download a real `.apk` in ~2–3 minutes — zero PC needed.
2. **Room SQLite Database & DataStore Preferences:** 6 normalized tables (`app_rules`, `focus_sessions`, `website_rules`, `schedules`, `short_form_rules`, `daily_goals`) + persistent user preferences.
3. **Live Permissions & OEM Battery Hub:** Live status checks, one-tap System Settings launchers, Android 13–16 Restricted Settings guide, and OEM-specific battery whitelist instructions.
4. **Drift-Proof Focus Timer & Offline Ambient Audio:** Pomodoro (4-cycle), Countdown, Stopwatch, `SystemClock.elapsedRealtime()` drift-free engine, 6 custom timer themes, interactive Foreground notification, pause logging, Strict Focus sessions, and 5 real-time procedural PCM ambient soundscapes (Brown Noise, Pink Noise, Rain, Focus Drone, Soft Wind).
5. **Accurate Screen Time Insights & Streaks:** Raw `UsageStatsManager.queryEvents()` parser (immune to Android daily-bucket drift), Productive/Neutral/Distracting buckets, 7-day interactive Screen/Focus chart, phone pickups, per-app launch counts, and a 14-day streak strip.
6. **App Blocker & Quotas:** Always Block, Focus-Session Shield, Daily Minute Quotas with 5-second live foreground watchdog, Daily Open Limits, and native full-screen `SYSTEM_ALERT_WINDOW` intervention overlay.
7. **Reels & Shorts Blocker + Browser/Adult Web Filter:** 250ms-debounced `AccessibilityService` detection for YouTube Shorts, Instagram Reels, Facebook Reels, and Snapchat Spotlight with user-editable JSON View-ID config, optional daily allowance, repeat-tap escalation, mobile browser short-form blocking, Adult Site Filter, and custom domain/keyword blocking across 13 Android browsers.
8. **Strict Mode Anti-Bypass & Reboot-Safe Schedule Planner:**
   - `DeviceAdminReceiver` uninstall lock.
   - Settings guard blocking FocusLock App Info, Force Stop, Accessibility deactivation, Device Admin removal, and Date & Time tampering while Strict Mode is active.
   - Multi-window / Split-screen & floating-window bypass protection.
   - Repeating day-bitmask **Schedule Planner** supporting overnight schedules (e.g., 22:30–06:30), exact `AlarmManager` triggers, and `BOOT_COMPLETED` / `TIME_SET` / `TIMEZONE_CHANGED` auto-recovery.

## How to Build Your APK From Your Phone
1. Create a new empty repository on GitHub (e.g. `FocusLock`).
2. Extract `FocusLock-Phase7-Complete.zip` and upload all files to the repository root (ensure `.github/workflows/build-apk.yml` is included).
3. Open the **Actions** tab → **Build FocusLock Debug APK** → wait for the green checkmark → download **FocusLock-v1.0-debug-apk**, unzip, and install `app-debug.apk`.
4. Open **FocusLock → Permissions Hub** to grant permissions (on Android 13–16, unlock **Allow restricted settings** in App Info `⋮` menu before enabling Accessibility).
5. **Testing Strict Mode Safely:** Always test Strict Mode with the **1m (Safe Test)** preset first before using multi-hour locks!
