MALAYQUEST V6.3 — ANDROID TEST PROJECT
This is source code, not a prebuilt APK. It launches the existing HTTPS
MalayQuest site in a browser Custom Tab. The site, Firebase project, rules,
question bank and user progress are not modified. The website must already
be deployed and accessible. No generated audio is included in the wrapper.

BUILD WITHOUT ANDROID STUDIO (GITHUB ACTIONS)
1. Extract ZIP. Create a separate repository named MalayQuest-Android.
2. Upload app/ and the three Gradle files at the repository root.
   Include .github/workflows/build-apk.yml. If the web uploader omits the
   hidden .github folder, use Add file > Create new file and type
   .github/workflows/build-apk.yml, then paste its contents. Commit.
3. Open Actions > Build MalayQuest APK > Run workflow > Run workflow.
4. When successful, open the run, scroll to Artifacts and download
   MalayQuest-APK. Extract its ZIP to get MalayQuest_V6.3_Test.apk.
5. Transfer APK to Android phone, open it with Files, and allow install from
   that source if prompted. This debug build is for testing only.

The workflow uses GitHub-hosted Linux runners, Java 17, Gradle 8.9,
Android Gradle plugin 8.7.3 and Android SDK 35. GitHub usage limits apply.
It requires an enabled Actions service and network access on the runner.
No secrets, Google service account keys or new Firebase rules are needed.
The APK is signed with the ephemeral runner debug key; later builds may
require uninstalling the older test APK before installation. Cloud data
remains in Firebase. For stable APK updates, use a securely stored release
keystore and never commit its private key or password.

LOCAL BUILD (OPTIONAL)
Install JDK 17, Gradle 8.9 and Android SDK 35 with SDK Build Tools 34/35.
Set ANDROID_HOME or configure local.properties with sdk.dir. Run:
  gradle :app:assembleDebug
Output: app/build/outputs/apk/debug/app-debug.apk

TEST CHECKLIST
- Launch using icon, confirm actual site URL and expected V6.3 UI.
- Login with existing email/password and verify XP.
- Test Google Login, custom photo picker, quiz, dark mode, leaderboard,
  notifications and admin access. Browser compatibility can vary.
- Check quiz saving and reload on another device.

LIMITATIONS
- Browser address bar may appear. This is a browser-backed test APK,
  not a native/offline implementation or a verified full-screen TWA.
- Google Login is routed through a supported browser, not a WebView;
  real login and file-picker behavior have not been tested on a phone.
- Google login requires the existing Firebase Google provider and authorized
  web domain to be enabled. No Android OAuth credentials are required for
  the existing web auth flow. The browser determines session sharing.
- Requires internet. Updates to the website apply without rebuilding APK.
- A future full-screen TWA needs Digital Asset Links at the domain root,
  not merely under the /MalayQuest/ repository path.
- This project was not compiled in the authoring environment because the
  Android SDK/Gradle were not available and downloads were blocked.
