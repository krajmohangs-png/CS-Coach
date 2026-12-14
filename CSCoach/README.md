# CS Coach – Android app

Companies Act 2013 coach: 64 lessons that unlock one by one, with progress saved on the phone. Runs fully offline; no account needed.

## Build the APK on GitHub (no software to install)
1. Create a free account at github.com and make a new repository (Private is fine).
2. On the repository page choose "uploading an existing file" and drag in everything from this folder, including the hidden `.github` folder (upload the folder contents, keeping the structure). Commit.
3. Open the Actions tab. The "Build APK" workflow runs by itself (about 5 minutes). If it doesn't start, choose it and press "Run workflow".
4. When it finishes with a green tick, open the run and download "CSCoach-apk" under Artifacts. Unzip it to get app-debug.apk.

## Build in Android Studio
Open this folder in Android Studio, let it sync, then Build > Build App Bundle(s) / APK(s) > Build APK(s).

## Install on the phone
Copy app-debug.apk to the phone and tap it. Android will ask you to allow installs from that source (Files or Chrome); allow it once.
