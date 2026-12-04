# ATF LOCK

An Android app that locks other apps behind the phone's biometric prompt (face or fingerprint, with the screen-lock PIN as fallback).

## What it does

- **Setup:** biometric check, then phone number, then SMS code, then two Android permissions.
- **Apps list:** every installed app with a launcher icon appears automatically. The list is re-read each time you open ATF LOCK, and a background service also reacts to installs and uninstalls.
- **Lock controls:** lock or unlock one app at a time, or use Lock all / Unlock all.
- **New apps:** a newly installed app is locked automatically (can be switched off on the home screen).
- **Opening apps:** tapping an app in ATF LOCK asks for biometrics, then launches it. Opening a locked app from anywhere else shows the ATF LOCK lock screen on top of it.
- **Re-lock:** an app locks again when you leave it or the screen turns off.

## Open and run

1. Install Android Studio (current stable). Choose **Open** and select this `ATF-LOCK` folder. Let Gradle sync; Android Studio creates the Gradle wrapper and will offer to update version numbers if needed.
2. Run on a **real phone** (emulators can't do face unlock reliably).
3. In a **debug build** with no Firebase set up, the SMS code is simply `123456`. **Release builds refuse** to continue until Firebase is configured, so verification can't be skipped.

## Real SMS codes (Firebase)

1. Create a project at https://console.firebase.google.com and add an Android app with package name `com.atflock.app` (or your own).
2. Add your debug and release SHA-1 and SHA-256 fingerprints (`./gradlew signingReport`).
3. Enable **Authentication > Sign-in method > Phone**.
4. Download `google-services.json` into `app/`. The build picks it up automatically.
5. Phone Auth SMS beyond the free quota needs the Blaze (pay-as-you-go) plan.

## Before publishing

- **Package ID:** `applicationId` is `com.atflock.app`. It must be unique on Google Play; change it in `app/build.gradle.kts` if Play says it is taken.
- **Icon:** the ATF LOCK logo is already in place (`res/drawable-nodpi/ic_launcher_foreground.png`). Upload `store-assets/play-store-icon-512.png` as the Play Console app icon.
- **Build a signed bundle:** Build > Generate Signed App Bundle > Android App Bundle (.aab). Keep the keystore file and passwords safe; losing them means you can't update the app.
- **Play Console** (needs a developer account, $25 one-time):
  - Create the app, upload the .aab to an internal testing track first.
  - Complete the **Data safety** form: phone number is collected for account verification; biometric data is NOT collected (handled by the OS).
  - Publish a **privacy policy** URL.
  - Permission declarations: `PACKAGE_USAGE_STATS` and `SYSTEM_ALERT_WINDOW` are used for the app-lock core function; `FOREGROUND_SERVICE_SPECIAL_USE` is declared in the manifest with an explanation. Describe these plainly in the listing and be ready for review questions. App locks are an accepted category, but the review is strict about disclosure.
  - New personal developer accounts must run a closed test with testers for a period before production access; check Google's current requirements.

## Known limits (be honest with users)

- A user can uninstall ATF LOCK or revoke its permissions in Settings. Android doesn't let a normal app prevent that. (Device-admin protection could be added later.)
- Detection polls usage stats about 3 times per second, so a locked app can flash briefly before the lock screen covers it.
- Battery-saver "optimization" on some brands (Xiaomi, Oppo, Vivo, Huawei, Samsung) can kill the service. Users on those phones should set ATF LOCK to "Unrestricted" battery use and allow auto-start.
- Android 11+ hides some apps from the list unless they have a launcher icon; that's intentional (system services aren't lockable anyway).
- "Face ID" is Apple's name. On Android, which face/fingerprint method appears depends on the phone.
- This code has not been compiled or tested on a device. Expect to fix small build errors or version mismatches on first sync.
