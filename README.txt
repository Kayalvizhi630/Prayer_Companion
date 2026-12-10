PRAYER COMPANION V1.6 BETA — Midnight & Teal, English only

INSTALLATION
For a quick desktop preview, open index.html in a normal browser. Browser support for file:// storage varies. For reliable origin-based storage, GPS permissions and installation, deploy index.html, manifest.webmanifest, sw.js and both PNG icons together on an HTTPS static web host. Keep the same URL on subsequent updates. In Safari on iPhone, open that URL, choose Share > Add to Home Screen, enable Open as Web App if offered, and tap Add. This package is not a hosted service or native iOS app. Local file previews in chat or Files may not execute scripts.

FEATURES
Today: next prayer countdown, Adhan and estimated Iqamah, status recording, optional prayers and night timings. Calendar: date-specific daily and monthly calculations, date picker. Journal: separate monthly counts, historical edits, additional prayers, personal notes, JSON backup/restore and CSV. Qibla: calculated bearing and optional supported device orientation. Settings: GPS, city/postcode search (coverage varies), manual coordinates/time zone, five calculation methods, standard/Hanafi Asr, high-latitude rule, prayer offsets, Iqamah delays, time format, estimated Hijri display and notification preferences. Fixed Midnight & Teal theme.

STORAGE & PRIVACY
IndexedDB and localStorage are implemented, with automatic saves and a storage warning if neither succeeds. Records are tied to the browser/app origin; clear browsing data, uninstalling, moving host or device, or browser eviction can lose access. Export JSON regularly. Restore replaces current records after confirmation. No demo prayer records are preloaded. No mandatory login or cloud storage. City search sends the query to Open-Meteo; GPS requires permission, and the device time zone is used unless changed manually. No journal records are sent to a server by the app.

TIMING & REMINDERS
The independent approximate solar engine uses USNO equations and published prayer conventions. ISNA (15/15) is default. High-latitude estimates and polar unavailability are flagged. Compare with your mosque, particularly summer twilight, Jumu'ah and Iqamah. The prayer alert loop runs while the app is active; closed-app alarms are not guaranteed. Calendar ICS export is provided as an alternative. The service worker caches app files once successfully installed over HTTPS. Hijri dates are estimates; Duha start is approximate. Qibla orientation may be affected by magnetic north and local interference.

TEST STATUS
Node syntax checks and calculation/logic tests passed for date selection, monthly rows, separate tab output, simulated localStorage reload and notes, Derby Qibla bearing, Hanafi Asr and summer high-latitude rules. Chromium navigation to both localhost and local files was blocked by the environment. Actual IndexedDB persistence, service worker installation, browser interactions, GPS, notifications, backup downloads/restore, and iPhone Safari are not end-to-end verified. No deployment was performed. Do not use as your sole prayer timetable or journal until tested on your device.

REFERENCES
https://aa.usno.navy.mil/faq/sun_approx
https://praytimes.org/docs/manual
https://open-meteo.com/en/docs/geocoding-api
https://support.apple.com/en-gb/guide/iphone/iphea86e5236/ios

V1.6 PATCH
Calendar text and counts use high contrast, larger type, and readable disabled dates. Existing localStorage and IndexedDB identifiers are unchanged. New service worker cache version. Replace index.html and sw.js in the existing repository; do not delete app data. Export backup before updating.
