# QuoteKick for Android

Quote a job in a minute, text it to the customer, and get reminded to follow up on days 2, 5 and 10.

## Get the APK without a computer (GitHub builds it for you)

1. Make a free account at github.com and create a new repository named `QuoteKick` (public or private).
2. Upload every file and folder from this zip into it, keeping the folders as they are, including the hidden `.github` folder.
3. Open the **Actions** tab. The "Build QuoteKick APK" job starts by itself and takes about 3–5 minutes.
4. When it shows a green check, open the run and download **QuoteKick-apk** under Artifacts. Unzip it to get `app-debug.apk`.
5. On your Android phone, open the APK and allow "Install unknown apps" for your browser or Files app when asked.

## Or build it on a computer

Open this folder in Android Studio and choose **Build > Build App Bundle(s) / APK(s) > Build APK(s)**.

## What's inside

- `app/src/main/assets/index.html` is the whole app: screens, prices and follow-up texts. Edit it to change anything.
- `MainActivity.java` wraps it in a full-screen Android app. It opens the Messages app with the quote already typed in, copies to the clipboard, and saves quotes on the phone.

## Before selling it on Google Play

- Build a signed **release** bundle (.aab) instead of the debug APK.
- Raise `compileSdk` and `targetSdk` in `app/build.gradle` to 36 (and the Android plugin in `build.gradle` to a version that supports it). Google Play currently requires new apps to target Android 16 (API 36).
- Pay for a Google Play developer account ($25 one time). New personal accounts must run a closed test with at least 12 testers for 14 days before going public. An organization account, such as one under an LLC with a D-U-N-S number, skips that test.
- Add cloud sync and logins if contractors will use it on more than one phone.
