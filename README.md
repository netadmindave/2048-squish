# 2048 Squish

Ad-free, permission-free soft-body merge game for Android. No internet access, no accounts, no tracking.

- Pick a numbered blob from the tray at the top, drag to aim, release to fling it into the box (a quick tap drops it where you tap)
- Blobs are squishy: they deform, pack together and roll, numbers rotate with them
- Two blobs with the same number squish into one worth double; the game ends if a blob stays over the rim for ~3 s
- Score and best score, sound and vibration toggles, game auto-saves and resumes

The whole game lives in `app/src/main/assets/index.html` (custom position-based soft-body physics on a canvas);
the Java side is a thin WebView wrapper with a haptics bridge.
Pushing to `main` builds a signed APK via GitHub Actions and attaches it to a release.
