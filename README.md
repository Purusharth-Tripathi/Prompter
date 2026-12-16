# Prompter: teleprompter video recorder (iPhone + Android)

A native app (built with Capacitor) that scrolls your script next to the camera lens while recording video with sound.

## What the app does about permissions

| Situation | What happens |
|---|---|
| First launch | A welcome screen explains why camera and mic are needed. **Allow access** shows the system pop-ups. |
| User taps "Don't allow" | The app shows **Access is turned off**, with steps for that phone and an **Open Settings** button that goes straight to Prompter's settings page. |
| User comes back from Settings | Android: the app checks again and continues on its own. iPhone: iOS restarts apps whose permissions changed, so the app opens ready to record. |
| Access removed later | Pressing **Open camera** sends the user back to the same screen. |

Already set up in the project:
- **iOS** `ios/App/App/Info.plist`: camera, microphone and photo-library usage texts (iOS needs these for the pop-up), Files-app sharing, portrait only.
- **Android** `android/app/src/main/AndroidManifest.xml`: CAMERA, RECORD_AUDIO, MODIFY_AUDIO_SETTINGS, WAKE_LOCK, legacy storage for Android 9 and below, portrait only.
- Capacitor hands the web view's camera and mic requests to the OS permission system, so the system pop-up appears only once.

No app can turn its own camera permission on: iOS and Android don't allow it. The **Open Settings** button is the shortest route the systems allow.

## Project layout

```
www/index.html        the whole app (UI, prompter, recorder, permissions, saving)
android/              Android Studio project (generated, permissions added)
ios/                  Xcode project (generated, permissions added)
assets/               icon + splash source images
capacitor.config.json app id com.puru.prompter, name "Prompter"
.github/workflows/    cloud build of the Android app
```

After you edit `www/index.html`, run `npx cap sync` to copy it into both native projects.

## Build for Android

**Option A: no software needed (GitHub builds it)**
1. Create a private GitHub repo and upload this folder (not `node_modules`).
2. Open the **Actions** tab. The *Build Android app* workflow runs on every push, or you can start it with *Run workflow*.
3. When it finishes (about 5 min), download **Prompter-android** from the run page and unzip it to get `app-debug.apk`.
4. Send the APK to your phone, open it, and allow "install unknown apps" when asked.

**Option B: Android Studio**
```
npm install
npx cap sync android
npx cap open android      # then press ▶ Run with your phone connected via USB
```
To publish on Google Play: *Build › Generate Signed App Bundle* in Android Studio, then upload to the Play Console (one-time $25 developer fee).

## Build for iPhone (needs a Mac with Xcode)
```
npm install
npx cap sync ios
npx cap open ios
```
In Xcode: select the **App** target › *Signing & Capabilities* › choose your Team (sign in with your Apple ID), connect your iPhone and press ▶.
- With a free Apple ID the app runs on your own phone for 7 days at a time.
- With an Apple Developer account ($99/yr) you can install it permanently, share it via TestFlight, or publish it on the App Store.
- No Mac? Cloud services such as Codemagic or Ionic Appflow can build the iOS app from this repo.

## Saving videos
- **Save / Share** opens the phone's share sheet: *Save Video* (iPhone Photos), Google Photos, WhatsApp, Drive, etc.
- **Save to Files** keeps a copy in Files › On My iPhone › Prompter (iPhone) or the Documents folder (Android).
- iPhone records MP4. Android records MP4 on recent System WebView versions, otherwise WebM.
