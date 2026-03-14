# 🕌 FaithWay - Technical Implementation Map

This document explains exactly where each technology is used in your project.

---

## 🔥 **Firebase Integration**
Used for User Accounts, Profiles, and saving Special Prayers.

*   **Authentication (Login/Signup)**
    *   `lib/services/user_service.dart` — Core logic for login, signup, and delete account.
    *   `lib/pages/login_page.dart` — The login screen UI.
    *   `lib/pages/signup_page.dart` — The signup screen UI.
*   **Firestore Database**
    *   `lib/services/user_service.dart` — Manages `users` collection and `special_prayers` tables.
*   **Initialization**
    *   `lib/main.dart` — Starts Firebase when the app opens.
    *   `lib/firebase_options.dart` — Contains your API keys and project IDs.

---

## 🐝 **Hive & Local Storage**
Used for fast, offline access to Quran data.

*   **Quran Data Caching**
    *   `lib/services/quran_api.dart` — Saves downloaded Surahs and translations into Hive boxes.
*   **Setup**
    *   `lib/main.dart` — Initializes Hive and prepares the storage boxes.

---

## 🌐 **External APIs**
Used to fetch accurate religious data from the internet.

*   **AlQuran Cloud API**
    *   `lib/services/quran_api.dart` — Connects to `api.alquran.cloud` for Quranic text and translations (Urdu/English).

---

## 🔔 **Notifications & Alarms**
Reminds the user of prayer times and important events.

*   **OneSignal (Remote Push)**
    *   `lib/services/notification_service.dart` — Handles global announcements.
*   **Local Notifications (On-Device)**
    *   `lib/services/notification_service.dart` — Schedules alerts for Fajr, Dhuhr, Asr, Maghrib, and Isha.
*   **Background Tasks (Alarm Manager)**
    *   `lib/main.dart` — Ensures alarms work even if the app is not running.

---

## 🧭 **Islamic Prayer Logic**
Core calculations for prayer times and direction.

*   **Prayer Times Calculation**
    *   `lib/services/prayer_service.dart` — Uses the `adhan` library for precision timings.
*   **Qibla Compass**
    *   `lib/pages/qibla_page.dart` — Logic for dhoonding the Kaaba direction.

---

## 📦 **Core Dependencies (The Engine)**
These packages make the app work (found in `pubspec.yaml`):

1.  **http**: For internet data fetching.
2.  **firebase_auth & cloud_firestore**: For user data.
3.  **onesignal_flutter**: For push notifications.
4.  **hive_flutter**: For fast offline storage.
5.  **adhan**: For prayer time math.
6.  **geolocator**: For getting user location (GPS).
7.  **flutter_local_notifications**: For mobile alerts.
8.  **android_alarm_manager_plus**: For background alarms.
