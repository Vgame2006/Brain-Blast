# Automatic Android APK Builds

## What happens
Every push to the `main` branch starts GitHub Actions. The workflow packages the `game/` web app into an Android app with Capacitor, signs a release APK, and uploads it as a workflow artifact. You can also start a build manually from the Actions tab.

## One-time signing setup
Android updates must use the same application ID and the same signing key as every previous release. The app ID is `com.vgamemaster.brainblast`.

1. Create a keystore on your computer and keep a secure backup. Never commit it to Git:
   `keytool -genkeypair -v -keystore brainblast-release.jks -alias brainblast -keyalg RSA -keysize 2048 -validity 10000`
2. Convert the keystore file to Base64.
   - macOS/Linux: `base64 -i brainblast-release.jks | tr -d '\n'`
   - PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes('brainblast-release.jks'))`
3. In GitHub, open Settings → Secrets and variables → Actions → New repository secret.
4. Add these secrets:
   - `ANDROID_KEYSTORE_BASE64`: Base64 text from step 2
   - `ANDROID_KEYSTORE_PASSWORD`: keystore password
   - `ANDROID_KEY_ALIAS`: `brainblast` (or your chosen alias)
   - `ANDROID_KEY_PASSWORD`: key password

Keep the original `.jks` file and passwords safe. If the signing key is lost, Android will not accept future APKs as updates to the installed app.

## Getting each APK
1. Push changes to `main` (or run the workflow manually in Actions).
2. Open the repository's Actions tab.
3. Open the newest successful **Build Android APK** run.
4. Download the `Brain-Blast-Android-...` artifact and extract `app-release.apk`.

## Updating an installed game
Every release uses the same app ID and keystore. The workflow increments Android `versionCode` automatically using the GitHub Actions run number. On the phone, open the downloaded APK; Android's installer should offer **Update**. The installed app and its local save data remain in place.

You still have to download/open the new APK and confirm the update. Android does not allow a normal app to silently replace itself from a GitHub Actions build. This workflow does not publish to Google Play or push updates to phones automatically.

## Important
- Never change `appId` after publishing the first installable release.
- Never generate a new keystore for later versions.
- Do not uninstall the previous version before updating.
- The current browser prototype stores saves in browser `localStorage`. Native app storage migration/persistence should be tested on the first Android release before distributing updates.
