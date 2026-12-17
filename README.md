# Brain Blast

A mobile HTML5 visual-novel prototype.

For the game, open `game/index.html`. Project notes and story documentation are in `dock/PROJECT.md`.

To publish on GitHub Pages, set the Pages source to the `/game` folder on the main branch, or move the contents of `game/` to the repository root.

## Android APK automation

The repository includes `.github/workflows/android-apk.yml`.
Follow `dock/ANDROID_BUILDS.md` once to configure the permanent signing key in GitHub Actions secrets.
After that, each push to `main` builds a signed APK artifact automatically.
