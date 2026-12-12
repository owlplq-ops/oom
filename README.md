# oom — VyseTV Android build

Builds a modified [VyseTV](https://github.com/ayman700-UX/VyseTV) for an
Android phone (arm64 only) with GitHub Actions.

Changes over upstream, in `patches/vysetv-orientation-arm64.patch`:

- Settings > Appearance > Player > **Video orientation**: Auto / Portrait /
  Landscape. Auto is the default.
- Portrait is YouTube-like: the video stays pinned at the top and the
  episode list scrolls below it while it plays, with `E1`, `E2`, ... badges,
  episode titles and air dates.
- Landscape stays full screen. Live TV follows the same setting.
- Native libraries are trimmed to arm64-v8a only.

The workflow in `.github/workflows/build-android.yml` clones upstream at a
pinned commit, applies the patch, analyzes the code and builds the APK.
Download it from the workflow run's **vysetv-android-arm64** artifact.

This build uses the example server settings, so accounts, Party and the
automatic updater are off; everything else works.
