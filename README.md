# NekoShelf — Privacy Policy

**Effective Date:** December 27, 2026  
**Developer:** Kashi754  
**Application:** NekoShelf (`com.kashi754.nekoshelf`)

---

## Overview

**NekoShelf** is a personal manga, light novel, manhwa, and manhua collection, volume inventory, and reading progress tracker for Android. NekoShelf does **not** host, stream, or distribute manga or book chapters.

We respect your privacy. NekoShelf does **not** require user accounts, does **not** include analytics or advertising SDKs, and does **not** collect, sell, or transmit your personal information to any developer-operated server.

---

## 1. Data Stored Locally on Your Device

All personal library data you create in NekoShelf is stored exclusively on your device in a local SQLite database and Android DataStore preferences, including:

- Your custom libraries/collections and categories
- Series you add to your libraries or wishlist, along with cached series metadata, media type, creator names, tags, cover image URLs, each edition's publisher, and whether you paused collecting missing volumes for an edition
- Owned, pre-ordered, ordered, and unowned volume selections, volume publication dates, reading status (`Unread`, `Reading`, `Read`), any extra finishes you record after the first Read, any Date Read finish dates you record for a volume, any purchase price or purchase date you record for a volume, any stored print ISBN, any retail or list price stored for a volume, any store, condition, or shelf location you record for a copy, and any borrower name, lent date, or due date you record when you lend an owned copy (prices are stored in minor units of the shelf currency you choose)
- Custom series titles, descriptions, star ratings, and cover image selections
- Photos you pick as a series cover, copied into the app's private storage. These photos stay on your device, are not uploaded, and are deleted when you delete the series or replace the cover. A library backup you export includes those photos. Android Auto Backup does not.
- App display and content preferences (e.g., Light/Dark/System theme, Grid/List view mode, app language, default title language, preferred cover locale, shelf currency, cover image cache size limit, catalog tag exclusion list, and yearly reading goal), release and loan notification preferences and local notification deduplication keys, automatic backup settings (including the folder you pick and how many weekly ZIP files to keep), cached calendar volume-cover URLs, home-screen widget library scope, local cover image and on-device translation caches, and app edition/Pro entitlement status
- Home-screen widgets, if you place them, display library titles, volume numbers, covers, and collection counts on your device. That display stays on the device.

### Backup, Export & Android Cloud Sync
- **Manual backup and export:** NekoShelf lets you export libraries as a `.zip` backup or a `.csv` spreadsheet through the Android system file picker, and import a `.zip` or an older `.json` backup. The file is saved only where you choose. A ZIP backup includes your libraries, volume progress, re-read counts, Date Read finish dates, recorded purchase prices, purchase dates, stored ISBNs, retail prices, store, condition, shelf location, loan details, edition publishers, paused collecting flags, the shelf currency, and photos you picked as covers. A CSV export includes libraries, progress, categories, re-read counts, Date Read finish dates, recorded purchase prices, purchase dates, stored ISBNs, retail prices, store, condition, shelf location, and loan details. It does not include device cover photos. An older `.json` backup still imports, without those photos.
- **Automatic weekly ZIP backups:** Pro users can turn on weekly ZIP backups to a folder they pick with the Android system folder picker. NekoShelf keeps access to that folder so it can write `nekoshelf_auto_backup_*.zip` files there and delete older automatic backups after the keep count you choose. Those files stay in the folder you picked, including after you uninstall the app, until you delete them. Automatic backups use the same ZIP contents as a manual ZIP export.
- **CSV spreadsheet import:** You can import a UTF-8 CSV file you choose. The file stays on your device. Importing a CSV replaces the chosen library with the contents of that spreadsheet. To match titles, NekoShelf may look up ISBNs and series titles with the catalog services listed below.
- **MyAnimeList and AniList import:** You can import a MyAnimeList manga XML export, or a MAL-compatible AniList XML export, that you choose. The file stays on your device. NekoShelf matches each manga title through the catalog services listed below and saves reading progress onto the library you pick. Anime entries are skipped.
- **Shelf PDF share:** You can share a library, series, or Next Needed buy list as a PDF through the Android share sheet. NekoShelf writes that PDF in app cache and hands it to the app you choose. The PDF includes the shelf contents you confirmed (titles, volume ranges, read status, and a series description when you share one series). A Next Needed PDF lists the needed titles and volume numbers from the current checklist. Recorded purchase prices are omitted. A single-series PDF can include a recorded purchase date, retail price, store, condition, and shelf location. A cover is embedded only when a copy is already on your device; sharing does not download covers, and NekoShelf does not upload the PDF.
- **Haul card share:** Pro users can share a monthly or yearly haul as a PNG through the Android share sheet. NekoShelf writes that image in app cache and hands it to the app you choose. The card includes covers, volume and series counts, optional spend if you turn spend on, and for a yearly card the volumes whose Date Read falls in that year. To fill a volume cover that is not already on the device, NekoShelf may look up that volume's stored ISBN with Apple Books, Penguin Random House, or the Open Library Covers service. The Release Calendar, Upcoming Releases widget, and release notifications can use the same ISBN cover lookup. NekoShelf does not upload the PNG.
- **Android Auto Backup & Device Transfer:** If enabled in your device's Android system settings, Android Auto Backup and device-to-device transfer may back up your local SQLite database and app preferences (`backup_rules.xml` / `data_extraction_rules.xml`) to your personal Google account's app backup storage.
- **Google Play BlockStore (Pro Entitlement Flag):** To preserve legacy paid/Pro status across app reinstalls and device upgrades without requiring user accounts, NekoShelf stores a 1-byte boolean entitlement token (`nekoshelf_pro_entitlement_v1`) via Google Play Services BlockStore with cloud backup enabled, governed by Google's privacy policy.

---

## 2. Permissions We Request

NekoShelf only declares the following permissions in its `AndroidManifest.xml`:

### Camera (`android.permission.CAMERA`)
- **Purpose:** Used exclusively for the built-in ISBN barcode scanner so you can quickly look up and add physical manga volumes by scanning the barcode on the back cover.
- **How it is processed:** Camera frames are analyzed in real time **entirely on your device** using Google ML Kit Barcode Scanning. Camera images and video are **never** saved, recorded, or transmitted off your device.
- **Optional:** You can use NekoShelf without granting camera permission by searching for series by title, `#tag`, `@author`, `*artist`, or `^publisher`, or by entering an ISBN by hand. A USB or Bluetooth handheld barcode scanner can also type an ISBN into the scan screen; that uses keyboard input already delivered by Android and does not require camera, Bluetooth, or USB permissions.

### Notifications (`android.permission.POST_NOTIFICATIONS`)
- **Purpose:** Used to post local reminders when an unowned volume in your library is approaching its English release date or has just been released, and when a lent volume is due back.
- **How it is processed:** Periodic release schedule checks and loan due-date checks (`WorkManager`) and notification evaluations run **entirely on your device**. NekoShelf does **not** use Firebase Cloud Messaging (FCM), remote push servers, or device push tokens.
- **Optional:** You can disable release notifications at any time in **Settings → Notifications & Releases**, disable loan due reminders in Settings, or turn notifications off in Android's system notification settings.

### Internet (`android.permission.INTERNET`)
- **Purpose:** Used to fetch public manga and book series metadata, volume lists, upcoming and recent publication dates, ISBN records, retail list prices, and cover art from third-party public APIs over HTTPS when you search for, add, refresh, or import a series, when on-device background release sync checks for newly announced volumes, or when downloading optional Google ML Kit on-device translation language models.

### Network State (`android.permission.ACCESS_NETWORK_STATE`)
- **Purpose:** Used solely on your device to check whether an active internet connection is available so NekoShelf can switch cleanly into offline mode without attempting failed network requests.

### Google Play Billing (`com.android.vending.BILLING`)
- **Purpose:** Used to process and verify optional one-time Pro upgrade purchases and restore existing purchase entitlements through the Google Play Store. All payment processing is handled directly by Google Play; NekoShelf never receives or stores your payment card, billing address, or Google Play payment details. A purchase price you type in for a volume is stored only on your device as part of your library, as described above.

### Note on Android 17+ "Nearby devices" (`Allowed to keep app working`)
NekoShelf does **not** request Bluetooth, Wi-Fi scanning, local network (`ACCESS_LOCAL_NETWORK`), or any Nearby Devices permissions, and it never scans or communicates with devices on your local network. On **Android 17 and newer**, the Android operating system automatically displays **"Nearby devices — Allowed to keep app working"** in App Info as a system backwards-compatibility setting for apps targeting Android 16 (`targetSdk 36`) that declare `android.permission.INTERNET`. You may safely set **Nearby devices** to **Don't allow** in Android Settings without affecting any NekoShelf functionality.

---

## 3. Third-Party Services & Public Data Sources

When your device is online and you search for series, scan an ISBN barcode, open series details, refresh metadata, or run periodic/manual release schedule checks, the app makes direct HTTPS requests from your device to the following public APIs:

1. **MangaBaka API (`https://api.mangabaka.org` / `https://cdn.mangabaka.dev`)** — Used as the primary catalog to search manga, light novel, manhwa, and manhua series metadata, descriptions, creator credits, publishers, tags and content ratings, community ratings, edition/ISBN records, recommendations, and cover art. Publisher autocomplete uses `https://api.mangabaka.org/v1/publishers/search`, and a chosen publisher can filter catalog search by publisher id.
2. **MangaDex API (`https://api.mangadex.org` / `https://uploads.mangadex.org`)** — Used as a fallback and for legacy entries to fetch series metadata, descriptions, tags and content ratings, community ratings, volume numbers, and cover art.
3. **Penguin Random House (`https://api.penguinrandomhouse.com` / `https://images.randomhouse.com`)** — Used as a primary source of truth for Coming Soon and published English release dates (`onsale`), ISBN cross-referencing for upcoming volumes, and English edition cover art for PRH-distributed publishers (including Viz Media, Seven Seas Entertainment, Kodansha, and Square Enix).
4. **Apple Books / iTunes Search and Lookup APIs (`https://itunes.apple.com/search` / `https://itunes.apple.com/lookup`)** — Used as a primary source of truth for US English pre-order and published edition release dates and English volume cover art. The lookup endpoint is used to resolve a stored print ISBN to English volume cover art, including when a haul card, Release Calendar, Upcoming Releases widget, or release notification needs a cover that is not already on the device.
5. **Yatta-Tachi (`https://yattatachi.com/wp-json/wp/v2/posts`) & BookWalker Global (`https://global.bookwalker.jp`)** — Used as supplemental sources for monthly English manga, light novel, manhwa, and digital-first volume release schedules.
6. **Anime News Network Encyclopedia API (`https://cdn.animenewsnetwork.com/encyclopedia/api.xml`)** — Used to look up authoritative tankoubon volume counts, North American English release dates, ISBNs, and supplementary series summaries and cover art.
7. **English Wikipedia MediaWiki API (`https://en.wikipedia.org/w/api.php`)** — Used to look up English print volume release dates and ISBN records (content licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)).
8. **OpenLibrary Books API (`https://openlibrary.org/api/books`) and Open Library Covers (`https://covers.openlibrary.org`)** — Used to resolve scanned book ISBN barcodes to series titles and volume numbers, to fill missing catalog ISBNs during Check Now and Refresh Metadata, and as a fallback ISBN cover image when a haul card, Release Calendar, Upcoming Releases widget, or release notification needs volume art that Apple Books and Penguin Random House did not provide (CC0 bibliographic data).
9. **Google Books API (`https://www.googleapis.com/books/v1/volumes`)** — Used to resolve scanned book ISBN barcodes, look up supplemental English volume publication dates, fill missing catalog ISBNs during Check Now and Refresh Metadata, look up retail list prices for print ISBNs, and read the publisher name already returned with those ISBN records so a blank edition publisher can be filled. When a Google Books API key is configured in the app build, that key is sent only on Google Books requests, together with the app package name and the signing certificate fingerprint, so Google can identify the Android app making the request.
10. **Google ML Kit On-Device Translation** — When you select a non-bundled app language or use on-device translation for long-tail tags or series synopses, Google ML Kit downloads the required offline language model to your device from Google's model hosting servers. All text translation is performed **entirely on your device** and cached locally; your personal library data and custom descriptions are never transmitted to any remote translation service.

Standard network request metadata (such as your IP address and the search query or ISBN being looked up) is received by those third-party services in order to fulfill the request, subject to their respective privacy policies.

---

## 4. Children's Privacy

NekoShelf does not knowingly collect any personal information from children under the age of 13 (or the applicable age in your jurisdiction).

---

## 5. Data Retention & Deletion

Because all library data is stored locally on your device, you have full control over it at all times:
- You can delete individual series, categories, or libraries, mark a lent volume returned, turn off automatic backups, or clear the cover image cache directly within the app.
- Clearing the app's storage in Android Settings or uninstalling NekoShelf permanently deletes all locally stored data from your device (any Android Auto Backup data in your Google account can be managed or deleted in your device's Google Backup settings). ZIP files written to a folder you picked for export or automatic backups stay in that folder until you delete them.

---

## 6. Changes to This Privacy Policy

If we update this Privacy Policy, we will post the revised version on this page and update the **Effective Date** above.

---

## 7. Contact

If you have any questions about this Privacy Policy or NekoShelf, please open an issue on this repository or contact the developer at **kashi754@gmail.com**.
