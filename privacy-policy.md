# Privacy Policy — QR & Barcode Scanner

**Effective date: December 4, 2026**

QR & Barcode Scanner (“the app”) is developed by **Md Asadur Rahman**. This policy describes the app’s on-device processing and the behavior of the third-party SDKs included in the Android app.

## Information the app handles

- **Scans and QR creation:** Camera frames are processed on your device by Google ML Kit barcode scanning. The scanned image and decoded barcode/QR contents are not sent to Google by ML Kit. Scan and creation history is stored in a local database on your device. The app has no account, app server, cloud sync, or developer-operated analytics.
- **ML Kit diagnostics:** The ML Kit SDK may send limited app/device/install identifiers and usage or performance diagnostics to Google. When ML Kit auto-zoom is used, related telemetry may include a session identifier, zoom changes, and predicted barcode bounding-box information. These diagnostics are separate from the image and decoded barcode contents.
- **Wi-Fi QR codes:** If you tap “Connect to Wi-Fi”, the network name and any password from the QR code are passed to Android’s Wi-Fi settings/network interface. Android shows its system approval flow where supported and may save the network in device settings. The app does not send Wi-Fi credentials to the developer or an app server. You may instead copy the details or cancel.
- **Contacts and calendar:** A contact or event is only passed to the relevant Android system UI after you choose the corresponding save action. Calendar access is requested only when adding an event. You can cancel before saving.
- **External links and shopping searches:** A link opens only after you review it and tap Open. Product barcode searches open the retailer/search URL you select. Those third parties receive the request under their own privacy policies.
- **Export and sharing:** History exports and generated images are created locally. If you choose Share, the selected Android share target receives the file or text.

## Advertising and purchases

The app includes Google Mobile Ads and Google Play Billing SDKs, but **ads are disabled in the current build unless the publisher supplies valid AdMob identifiers and explicitly enables the ads build flag**. No ad request should be made while ads are disabled or required consent is unavailable.

If advertising is enabled in a future build, Google Mobile Ads may process information such as IP address/general location, app interactions, diagnostics, and advertising or app-set identifiers for ad delivery, measurement, fraud prevention, and related purposes. Where required, the app uses Google’s User Messaging Platform consent flow and provides privacy choices. Google’s collection and use are also governed by [Google’s privacy policy](https://policies.google.com/privacy) and [Google Mobile Ads disclosures](https://developers.google.com/admob/android/privacy/play-data-disclosure).

If you buy or restore the optional one-time Remove Ads product, Google Play handles payment. The app receives purchase status from Google Play to enable the entitlement, which is saved locally on your device. The developer does not receive your payment card details and the app has no purchase backend.

## Storage, permissions, and control

Scan/creation history, preferences, and the Remove Ads entitlement are stored locally. You can delete history from within the app or clear the app’s storage/uninstall it. Camera permission is used for live scanning. Wi-Fi handoff, contacts/calendar, and gallery access occur only when you choose those actions. The app’s included SDKs may require internet access for their own Google Play services and diagnostics.

## Children

The app is a general-purpose utility and is not designed specifically for children. It does not knowingly collect personal information through a developer-operated service.

## Changes and contact

This policy may be updated when app features or included SDK behavior changes. For privacy questions, contact **asadur.developer@gmail.com**.

### Third-party references

- [Google ML Kit Terms](https://developers.google.com/ml-kit/terms)
- [Google ML Kit Android data disclosure](https://developers.google.com/ml-kit/android-data-disclosure)
- [Google Mobile Ads privacy and Play data disclosure](https://developers.google.com/admob/android/privacy/play-data-disclosure)
- [Google privacy policy](https://policies.google.com/privacy)
