# RCC Voucher Pro — Android build project

This project wraps the supplied RCC Voucher Pro local web app in an Android WebView and adds a basic Bluetooth Classic SPP ESC/POS bridge.

## Build APK on GitHub Actions

1. Create an empty GitHub repository.
2. Upload the **contents of this folder** (not the ZIP file) to the repository root.
3. Commit to `main` or `master`.
4. Open the repository's **Actions** tab.
5. Select **Build RCC Voucher Pro APK** and wait for the workflow to finish successfully.
6. Open the successful run and download the artifact named `RCC-Voucher-Pro-debug-apk`.
7. Extract the downloaded artifact ZIP and install `app-debug.apk` on Android.

You can also run the workflow manually using **Actions → Build RCC Voucher Pro APK → Run workflow**.

## Bluetooth printer

1. Pair the BRINT printer in Android Settings → Bluetooth first.
2. Open RCC Voucher Pro.
3. Allow the Nearby devices / Bluetooth permission.
4. In Print settings, tap **Connect printer** and select the paired BRINT device.
5. Select vouchers and tap **Print via Bluetooth**.

## Important limitations / testing

- This is a first APK build candidate. It has not yet been built or tested on the user's exact BRINT printer.
- The Bluetooth bridge uses the standard Bluetooth Classic SPP UUID (`00001101-0000-1000-8000-00805F9B34FB`). The printer must support SPP.
- Output is a basic 80mm text receipt layout. Printer-specific paper feed, density, code page, and cut behavior may need adjustment.
- Standard ESC/POS text code pages generally do not render Myanmar Unicode. Voucher codes/passwords in ASCII/English are the safest initial test. Myanmar text printing requires confirming the BRINT model's supported font/codepage or raster printing.
- The project manages/imports voucher codes locally. It does not connect to Ruijie Cloud or automatically fetch vouchers.
- Test with one sample voucher first. Do not use important voucher batches until printer output is verified.
