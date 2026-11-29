# App updates

Publish each signed APK as a GitHub Release asset named `DIPA-Liquor-Store-POS-v<versionCode>.apk` (for example, `DIPA-Liquor-Store-POS-v10.apk`) and tag the release with its `versionName` (for example, `v2.10`). The app checks the latest public release at startup and compares that tag with the installed app's version name.

Keep the release APK signed with the same release keystore so Android can install it as an update. Before installing an APK signed with a different key, export a full app backup; Android may require uninstalling the old build, which erases its local data.
