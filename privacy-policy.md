<p align="center">
  <img src="assets/icon.png" width="96" height="94" alt="Dues app icon">
</p>

<p align="center">
  <img src="assets/gaps-it-logo-on-dark.svg" width="220" alt="GAPS IT">
</p>

# Privacy Policy for Dues

**Last updated:** December 17, 2026
**Effective date:** December 17, 2026

**App:** Dues (Android package name: `com.gapsit.dues.app`, version 1.0.0)
**Developer / Operator:** GAPS IT, Bangladesh
**Contact:** [sales@gapsit.bd](mailto:sales@gapsit.bd)
**Website:** [https://gapsit.bd](https://gapsit.bd)

Dues is a local-first ledger for the money and items you borrow or lend. This policy explains what the app handles, where it stays, and the choices you have. In short, everything you enter stays on your device.

> **Statement of data held — December 17, 2026.** **0** records held by GAPS IT. Everything you enter into Dues stays in a local database on this device. There is no account to create, and no copy exists on our side.
>
> Shared with others: **None**. Sold or rented: **None**. Used for ads: **Never**.
>
> **Fully settled.** Reminders run locally. See Section 8 for how device backup works.

---

## 1. Introduction and summary

Dues ("the App", "we", "us", "our") is a local-first tracker for money and items that you borrow or lend. This Privacy Policy explains what information the App handles, where it is stored, how it is used, and the choices you have.

**In plain terms:**

- **No account or sign-in is required.** The App has no user accounts, no login, and no backend server.
- **The App does not collect or transmit your data to us.** There is no analytics, no advertising, no crash reporting, no tracking, and no cloud sync.
- **Everything you enter is stored only on your device**, in a private local database inside the App's sandboxed storage.
- **You are in control.** You can edit or delete your data in the App at any time, export a backup file to a destination you choose, import a backup, or delete all data at once.

For clarity: "data" in this policy means the information you voluntarily enter into the App. Because that information never leaves your device through the App, we (GAPS IT) never receive it.

---

## 2. Information the app stores on your device

All of the following is stored locally in a SQLite database file named `dues.db` located in the App's private, sandboxed storage on your device. None of it is sent to the developer or any third party by the App.

| Category | What is stored | Why it is stored |
|---|---|---|
| **People** | Name, optional note, created and updated timestamps | To identify the people you record dues with. You enter names manually; the App does **not** access your device's contacts. |
| **Dues** | Direction (borrowed / lent), type (money / item), amount in minor units (e.g. cents) and currency code (for money dues), item name and optional description, optional quantity, optional category, optional due date, optional note, optional reminder schedule (frequency, time, weekday/day of month), archived flag, manually-settled marker, created and updated timestamps | To record, display, summarize and remind you about each due. |
| **Payments** | Amount in minor units, currency code, optional note, payment date, created timestamp | To track partial or full payments against money dues. |
| **Item returns** | Return type (quantity or status), quantity or status mark (partial / full), optional note, return date, created timestamp | To track quantities or status of returned item dues. |
| **Categories** | Category names (a set of default categories seeded on first launch, plus any categories you add) | To let you organize your dues. |
| **Preferences and app state** | Default currency code, theme preference (system / light / dark), notifications enabled switch, first-run prompt flags (e.g. whether the battery optimization dialog was shown), last reminder catch-up timestamp | To remember your settings and behave correctly between launches. |
| **Record identifiers** | Randomly generated UUIDs for records (people, dues, payments, returns, categories) | Internal record identifiers only. They are generated locally with a random UUID function and are **not** derived from your device's hardware identifiers or any advertising identifier. |

**What is not stored:** The App does not create user profiles, does not store your email address, phone number, password, payment card details, bank credentials, location, health data, or device identifiers, and does not access your contacts, calendar, SMS, call logs, photos, camera, microphone, or other apps. The App does not process any payments; it only records amounts you type in manually.

---

## 3. Information we do not collect

Based on a review of the App's source code, dependencies, configuration and release build, the App does **not** collect, transmit, sell, or share any of the following:

- Personal identifiers such as your name, email address, phone number, or account credentials (the names and notes you type into the App stay on your device and are never sent anywhere);
- Device identifiers such as IMEI, MAC address, Android ID, or advertising ID;
- Push notification tokens (the App does not register for remote push notifications);
- Precise or approximate location data;
- Contacts, calendar, SMS, call logs, photos, videos, audio, or microphone data;
- Installed application lists;
- Usage analytics, behavioral data, telemetry, or crash reports;
- Advertising or tracking data.

The App contains **no advertising SDK, no analytics SDK, no crash-reporting SDK, no authentication SDK, and no backend server integration**.

---

## 4. Android permissions and why they are used

The release build of the App declares the following Android permissions. The first group is used directly by the App's reminder features; the second group comes from the App's bundled framework and notification libraries and is not used by the App's code to collect or transmit your data.

### 4.1 Permissions used for local reminders

| Permission | Purpose | When it is requested |
|---|---|---|
| `POST_NOTIFICATIONS` | Show reminder notifications for dues you set reminders on. | Android 13+ system prompt on first launch / when notifications are enabled. |
| `SCHEDULE_EXACT_ALARM` and `USE_EXACT_ALARM` | Schedule reminders to fire at the exact time you selected. | Declared at install (exact-alarm access may be controlled by Android 13+ system settings). |
| `RECEIVE_BOOT_COMPLETED` | Re-register your scheduled reminders after your device restarts. | Declared at install. |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Show the system screen asking to allow the App to run reminders reliably on aggressive battery-management devices. | Offered once on first launch after notifications are granted, and available from Settings. |
| `VIBRATE` | Vibrate for reminder notifications. | Declared at install. |

### 4.2 Permissions declared in the release build by bundled frameworks

These appear in the release manifest because of the libraries bundled with the App (React Native, Expo modules, the notification module and its dependencies). The App's own code does not use them to collect, transmit, or share data:

| Permission | Note |
|---|---|
| `INTERNET`, `ACCESS_NETWORK_STATE` | Present in the manifest from the bundled React Native/Expo runtime and notification library. The App's code makes **no network requests**; there is no server, API, analytics or sync endpoint. |
| `WAKE_LOCK`, `FOREGROUND_SERVICE` | Added by bundled libraries (e.g. Firebase Cloud Messaging client bundled inside the notification module). Not used by App code for background network activity or remote messaging. |
| `com.google.android.c2dm.permission.RECEIVE`, `BIND_GET_INSTALL_REFERRER_SERVICE` | Declared by the bundled Firebase Cloud Messaging client (see Section 5.2). The App never initializes Firebase or requests push tokens. |
| `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE` | Declared in the generated Expo Android project. The App does not directly read or write shared device storage; backup export/import goes through Android's system share sheet and system document picker. |
| `SYSTEM_ALERT_WINDOW` | Declared in the generated Expo Android project. The App does not draw over other apps. |
| Launcher badge permissions (e.g. `READ_APP_BADGE`, `com.sec.android.provider.badge.permission.*`, Huawei/OPPO/Sony/HTC launcher badge permissions) | Added by the ShortcutBadger library bundled with the notification module. The App does not set launcher badges. |
| `com.gapsit.dues.app.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | Android internal permission generated by the AndroidX library for its own broadcast receivers. |

You can review and manage notification and battery permissions at any time in your device's Android Settings. The App remains usable for storing and viewing dues even if notification permissions are declined.

---

## 5. Third-party SDKs and services

### 5.1 No advertising, analytics, or tracking services

The App contains no AdMob or other advertising SDK, no Google Analytics or Firebase Analytics, no crash-reporting service (such as Crashlytics or Sentry), no attribution SDK, no social login or authentication provider, and no backend service.

### 5.2 Firebase Cloud Messaging library (bundled but not used for data collection)

The App's notification module (`expo-notifications`) includes the Google Firebase Cloud Messaging client library (`com.google.firebase:firebase-messaging:24.0.1`) as a transitive dependency, which is why some Firebase-related declarations appear in the Android manifest.

However, the App:

- does **not** include a `google-services.json` file or any Firebase project configuration;
- does **not** initialize Firebase and does **not** request an FCM or Expo push token;
- does **not** send or receive remote push notifications; all notifications are **local notifications** scheduled and delivered on your device;
- never calls the push-token or remote-message APIs.

Accordingly, the App does not send any data to Google/Firebase for messaging purposes. All reminders are generated locally from data stored on your device.

### 5.3 Open-source and Expo libraries that process data locally only

The App is built with React Native and Expo SDK 54. The following libraries operate entirely on your device and are used only for the stated functions:

- **expo-sqlite** — local SQLite database storage;
- **expo-file-system**, **expo-sharing**, **expo-document-picker** — create an exported backup file and invoke Android's system share sheet / document picker;
- **expo-notifications** — schedule and display local reminder notifications;
- **expo-background-task**, **expo-task-manager** — periodic local reminder catch-up checks (for example, after aggressive battery management delayed a reminder);
- **expo-intent-launcher** — open the Android system battery-optimization screen for this App;
- **expo-crypto** — generate random local UUIDs for records;
- **expo-splash-screen**, **expo-constants**, **expo-status-bar** — App startup and display of App version information;
- **@expo/vector-icons**, **react-native-svg** — locally bundled icons and logo;
- **@react-navigation/native**, **@react-navigation/bottom-tabs**, **@react-navigation/native-stack**, **react-native-safe-area-context**, **react-native-screens** — in-app navigation.

No over-the-air update service is enabled (`expo.modules.updates.ENABLED` is `false` and no update client is included).

### 5.4 System sharing, file picker, and external website

- **Export backup:** When you tap "Export backup", the App creates a JSON file containing your data in its temporary cache and opens Android's system share sheet via `expo-sharing`. The file is delivered only to the app or destination **you choose** (for example, a file manager, cloud drive, or messaging app). Those destinations handle the file under their own privacy policies. The App does not upload the file anywhere itself.
- **Import backup:** When you tap "Import backup", the App opens Android's system document picker via `expo-document-picker`. The App reads only the JSON file you select.
- **External link:** Tapping the GAPS IT logo in the App's Settings screen opens `https://gapsit.bd` in your device's web browser. No personal data is passed by the App to the website. The website is governed by its own privacy practices.

---

## 6. How your information is used

All data processing happens locally on your device, solely to provide the App's features:

- displaying your people, dues, payments, returns and categories;
- calculating outstanding and paid amounts per due, per person, and per currency;
- determining overdue, unpaid, partially paid, settled, returned and archived statuses;
- scheduling and delivering local reminder notifications, including grouped reminders and local catch-up checks;
- remembering your preferences (default currency, theme, notifications switch);
- exporting or importing a JSON backup at your request.

We do **not** use your information for profiling, advertising, marketing, analytics, automated decision-making, or any purpose other than operating the local features you use.

---

## 7. Sharing and disclosure

- **We do not sell, rent, trade, or share your personal information.** We never receive it.
- **No third-party service providers** receive data from the App.
- Data leaves your device only when **you explicitly initiate** an action: exporting and sharing a backup file to a destination you select, or opening the external GAPS IT website in your browser. You choose what to share and with whom.
- **Device backup:** Your device's operating system may include App data in device-level backups you have enabled (see Section 8).
- **Legal requirements:** Because we do not hold or have access to any of your data, we cannot disclose it to authorities or third parties.

---

## 8. Device backup (Android Auto Backup)

The App's Android manifest sets `android:allowBackup="true"`, which is the default for apps generated with Expo. This means your device's operating system may include the App's local data (including the local database) in device backups and device-to-device transfers if you have enabled backup on your device.

- Such backups are performed by your operating system and your chosen backup provider (for example, your Google account's device backup), not by GAPS IT.
- They are governed by your device settings and your backup provider's terms and privacy policy.
- We do not receive, access, or store any copies of these backups.
- You can turn off device backup or exclude app data in your device's backup settings, and you can remove existing backups through your backup provider's controls.

---

## 9. Data retention and deletion

### 9.1 Retention

Your data is retained on your device until you delete it. We do not retain any copy of it on any server because we do not receive it.

- Deleted dues are soft-deleted to support the Undo action and are automatically purged from the local database after 24 hours (or at next app start after that period).
- Payments, returns, people and categories deleted by you are removed from the local database immediately (deleting a person also deletes their related dues, payments and returns).
- Temporarily exported backup files created in the App's cache remain in app-private cache storage until cleared by the App/Android or the app is uninstalled, unless you share/save them elsewhere. Shared backup files exist wherever you saved them and remain until you delete them.
- App preferences and internal flags remain until you delete all data, clear the App's storage, or uninstall the App.

### 9.2 How to delete your data

- **Delete individual items:** Delete people, dues, payments, returns or categories directly in the App.
- **Delete everything:** Go to **Settings > Data > Delete all data** and confirm. This permanently deletes every person, due, payment, return, category, setting and local app state from the App's database on your device and reschedules/clears local reminders.
- **Uninstall the App:** Uninstalling Dues removes its private app data from your device (subject to any device-level backup copies described in Section 8).
- **Exported backups:** Delete any exported backup files you shared or saved using your file manager or the destination app's controls, since those copies are outside the App's private storage.

### 9.3 Deletion requests

Because we have no access to and hold no copy of your data, we cannot delete device data on your behalf; the actions above are the complete and immediate way to delete it. If you have questions about deletion, contact us at **sales@gapsit.bd**.

---

## 10. Security

- Your data is stored in the App's private, sandboxed storage on your device, protected by Android's application sandbox and your device's lock screen and encryption.
- Because the App does not transmit your data over the internet, there is no server-side database or cloud account of yours that could be breached on our side.
- **Exported backup files are not encrypted.** They are plain JSON containing your data. Anyone who obtains the file can read it. Store and share backup files only with people and services you trust, and delete them when no longer needed.
- **Notifications may show details on your screen.** Reminder notifications can display person names, amounts, currency and item names on your lock screen or notification shade. You can control notification visibility on your device (lock-screen notification settings, notification permissions, or turning notifications off in the App's Settings).
- No method of storage or transmission is completely secure, but we design the App to minimize risk by keeping data local and not collecting it.

If you discover a security issue, please report it to **sales@gapsit.bd**.

---

## 11. Children's privacy

The App is intended for a general audience and is not directed to children under the age of 13 (or the minimum age required in your jurisdiction). We do not knowingly collect personal information from anyone, including children. Any data entered into the App by a user remains on that user's device. If you have a concern about a child's use of the App, contact us at **sales@gapsit.bd**.

---

## 12. International users and data transfers

The App is developed and operated by GAPS IT in Bangladesh. Because the App does not transmit your data to us or to any server, there is no transfer of your data to Bangladesh or any other country by us.

If you choose to export and share a backup file, or if your device's backup service copies app data, the destinations and providers you or your device use may process that data in other countries under their own privacy policies.

---

## 13. Your rights and choices

Depending on where you live (for example, under the GDPR, UK GDPR, CCPA/CPRA or similar laws), you may have rights regarding your personal information, such as access, correction, deletion, portability, restriction, objection, and the right not to be discriminated against for exercising your rights.

Because the developer does not collect or hold your personal information, these rights are exercised directly on your device:

- **Access and correction:** View and edit all stored data in the App.
- **Portability:** Use **Settings > Data > Export backup** to export your data as a JSON file.
- **Deletion:** Use **Settings > Data > Delete all data**, delete individual entries, or uninstall the App.
- **Notifications:** Turn reminders off in the App's Settings or revoke notification permission in Android Settings.
- **Do Not Sell or Share:** We do not sell or share personal information, and there is no targeted advertising or cross-site tracking in the App.

If you contact us about a privacy rights request, we will confirm that we hold no data about you; we cannot access or act on data that exists only on your device.

---

## 14. Google Play Data Safety summary

For the Google Play Data Safety form, this App is designed to make the following accurate:

- **Data collected:** None by the developer. Data you enter is stored only on your device and is not transmitted off the device.
- **Data shared:** None.
- **Data sold:** None.
- **Security practices:** Data is not transmitted by the App, and there is no server-side processing. Local data is protected by Android's app sandbox and device security.
- **Data deletion:** Users can delete all data in-app via **Settings > Data > Delete all data**, or delete individual entries, or uninstall the App. (The developer holds no data to delete on its side.)
- **Data types:** The App's local features involve user-entered financial-tracking records (amounts, currency, item names, people names, notes). These are stored on-device only and are never collected or shared by the developer.

Developers are responsible for the final answers submitted in Play Console; this summary reflects the code of App version 1.0.0 reviewed on December 17, 2026.

---

## 15. Changes to this privacy policy

We may update this Privacy Policy from time to time to reflect changes in the App or applicable law. When we do, we will revise the "Last updated" date at the top of this page and publish the updated policy. If changes are material, we will take reasonable steps to make them clear (for example, through the App's store listing or an updated policy page). Continued use of the App after an update means you accept the updated policy.

---

## 16. Contact us

<p>
  <img src="assets/gaps-it-logo-on-dark.svg" width="180" alt="GAPS IT">
</p>

If you have questions, concerns, or requests about this Privacy Policy or the App's privacy practices, contact:

**GAPS IT**
Bangladesh
Email: **sales@gapsit.bd**
Website: **https://gapsit.bd**

---

## Appendix: Basis of this policy (verification notes)

This policy was prepared by inspecting the App's actual implementation (version 1.0.0, package `com.gapsit.dues.app`):

- All frontend source code under `src/` and `App.tsx`;
- `package.json` and the bundled dependency tree;
- `app.json`, `eas.json` and the native Android project under `android/`, including the merged release `AndroidManifest.xml`;
- The release database schema (SQLite schema in `src/database/db.ts`);
- The backup export/import implementation (`src/services/backup.ts`);
- The notification scheduling, permission and catch-up code (`src/notifications/`).

Verified findings:

- No `fetch`, `axios`, `XMLHttpRequest`, `WebSocket`, or other network calls exist in the App's source code; no API endpoints or server URLs exist beyond the external GAPS IT website link opened only on user tap.
- No Firebase configuration file (`google-services.json`) is present, no Firebase initialization is called, and no push-token APIs are invoked. The Firebase Cloud Messaging library is present only as a transitive dependency of `expo-notifications`.
- No analytics, crash-reporting, advertising, attribution, or authentication SDKs are present in the dependencies.
- Data is persisted solely in the local SQLite database `dues.db` and app settings tables in the App's private storage.

---

<p align="center">
  <img src="assets/icon.png" width="44" height="43" alt="Dues app icon">
  &nbsp;&nbsp;
  <img src="assets/gaps-it-logo-on-dark.svg" width="130" alt="GAPS IT">
</p>

<p align="center"><sub>Privacy Policy for Dues &middot; Last updated December 17, 2026 &middot; &copy; 2026 GAPS IT. All rights reserved.</sub></p>
