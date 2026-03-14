# FaithWay - Project Summary

**FaithWay** is a feature-rich, cross-platform Islamic lifestyle application built with Flutter. It aims to provide users with a complete suite of spiritual tools and resources for their daily religious practices.

## 🚀 Core Purpose
The app serves as a digital companion for Muslims, offering accurate prayer timings, easy access to the Quran, spiritual guidance, and utility tools like a Qibla finder and Tasbeeh counter.

## ✨ Key Features

### 🕌 Prayer & Worship
- **Accurate Prayer Timings**: Calculated using the `adhan` package based on the user's geographical location.
- **Qibla Finder**: Real-time Kaaba direction using the device's compass and GPS.
- **Namaz Record**: A personal tracker to log and monitor daily prayer performance.
- **Special Prayers**: Detailed guidance and instructions for specific types of prayers.

### 📖 Quran & Spiritual Content
- **Quran Reader**: Complete Quran access with Surah, Para (Juz), and Page-wise navigation.
- **Translations**: Integrated support for multiple languages including English and Urdu.
- **Hadith & Duas**: A curated collection of Hadiths and daily supplications (Duas).
- **Islamic Names**: Information on the 99 Names of Allah and Muhammad (PBUH).
- **Kalmas & Ayat-ul-Kursi**: Dedicated sections for learning and reciting core Islamic verses.

### 🛠 Utilities & UX
- **Tasbeeh Counter**: A digital counter for dhikr (remembrance of Allah).
- **Smart Notifications**: Reminders for prayer times and other events via OneSignal and local notifications.
- **Profile Management**: Personalized user experience with Firebase-backed accounts.
- **Dynamic Theming**: Support for both Light and Dark modes.

## 🛠 Technology Stack

| Category | Technology Used |
| :--- | :--- |
| **Framework** | **Flutter** (Dart) |
| **Backend** | **Firebase** (Auth, Firestore, Storage) |
| **External API** | **AlQuran Cloud API** (for Quranic data) |
| **Local Storage** | **Hive** (Local NoSQL) & Shared Preferences |
| **Notifications** | **OneSignal** & Flutter Local Notifications |
| **Location/Sensors** | Geolocator & Flutter Compass |
| **Calculations** | Adhan (Prayer Time Library) |

## 📂 Project Structure
- `lib/pages/`: UI screens for all features (Home, Quran, Qibla, etc.).
- `lib/services/`: Core logic for notifications, prayer calculations, and API interactions.
- `lib/models/`: Data structures for Users, Prayers, etc.
- `assets/`: Icons, backgrounds, and notification sounds (`azan.wav`).
