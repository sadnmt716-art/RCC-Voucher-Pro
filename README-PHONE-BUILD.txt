RCC Voucher Pro Android Cloud Build project

PHONE-ONLY BUILD
1. Extract this ZIP on Android.
2. Create a new public or private GitHub repository named RCC-Voucher-Pro.
3. Upload the contents of this folder to the repository root (not the enclosing folder).
4. Make sure .github/workflows/build-apk.yml is included. If your file picker hides dot-folders, create this file in GitHub using Add file > Create new file and enter the path:
   .github/workflows/build-apk.yml
   Paste the workflow from this project.
5. Open the repository Actions tab. Allow GitHub Actions if asked.
6. Run "Build RCC Voucher Pro APK" (or wait for the push workflow).
7. Open the successful workflow run, scroll to Artifacts, download RCC-Voucher-Pro-debug-APK, extract it, and install app-debug.apk.

APP CONTENT
- Local voucher storage, manual entry, CSV import/export, JSON backup/restore.
- 2/3 column preview for 80mm paper.
- Android Bluetooth Classic plugin integration for paired SPP printers.
- Basic text ESC/POS test print.

IMPORTANT
- Pair BRINT in Android Settings before scanning in the app.
- This is an initial debug APK build. Test with the actual BRINT printer.
- The plugin's print API accepts a string. This first bridge test sends basic English ESC/POS text; exact printer output, code page, density and cut/feed behaviour must be verified on hardware.
- Direct voucher print in this starter currently sends voucher text in a simple sequential receipt layout; the 2/3-column preview is currently browser-print layout. Native ESC/POS two/three-column formatting is a next iteration.
- Ruijie Cloud API is NOT connected. Do not paste cloud passwords, API tokens or secrets into app.js. Confirm official API access and endpoints before implementing.
- Debug APK is not a production-signed release APK.
