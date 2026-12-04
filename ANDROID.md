# Building the HireTire Android app

## Option A: cloud build (no Android Studio needed)
1. Push this project to GitHub.
2. Repo -> Settings -> Secrets and variables -> Actions: add each VITE_* value from `.env.example` as a secret.
3. Repo -> Actions -> "Build Android APK" -> Run workflow.
4. Download `HireTire-debug-apk` from the finished run, unzip, and install `app-debug.apk` on your phone.

## Option B: local build
    npm install
    npm run apk          # output: android/app/build/outputs/apk/debug/app-debug.apk
    npm run cap:open     # or open the project in Android Studio

## Firebase
Add `localhost` to Firebase Console -> Authentication -> Settings -> Authorized domains.
Email/password login works in the app. Google sign-in uses a popup, which Android WebViews block;
it needs the @capacitor-firebase/authentication plugin (native Google sign-in) to work.
