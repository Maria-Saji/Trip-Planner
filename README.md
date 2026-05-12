# 🏛️ Mysore Trip Planner — Android App

A modern travel companion app for tourists visiting Mysore (City of Palaces), built with **Kotlin + Jetpack Compose** using MVVM architecture.

---

## 📱 Features

| Feature | Description |
|---|---|
| 🗺️ Tourist Places | 9 attractions with images, fees, hours, tips |
| 📅 Trip Planner | Auto-generated 1/2/3-day itineraries |
| 🚕 Transport Guide | 5 transport modes with pros/cons |
| 💰 Budget Estimator | Per-day cost by travel style |
| ❤️ Favorites | Save & manage favourite places (Room DB) |
| 🗺️ Maps | Open any place in Google Maps |

---

## 🏗️ Architecture

```
com.mysoretrip/
├── data/
│   ├── dao/              # Room DAOs
│   ├── database/         # Room DB, Converters, SampleData
│   ├── di/               # Hilt DI module
│   ├── model/            # Entity & data classes
│   └── repository/       # Repository classes
├── navigation/           # NavHost, Screen sealed class, BottomNav items
├── ui/
│   ├── components/       # PlaceCard, InfoChip, SectionHeader
│   ├── screens/
│   │   ├── home/         # HomeScreen
│   │   ├── explore/      # ExploreScreen (search + filter)
│   │   ├── planner/      # PlaceDetailScreen, TripPlannerScreen
│   │   ├── itinerary/    # ItineraryScreen
│   │   ├── favorites/    # FavoritesScreen
│   │   ├── transport/    # TransportScreen
│   │   └── budget/       # BudgetScreen
│   └── theme/            # Theme, Typography (Material 3)
├── viewmodel/            # TouristPlaceViewModel, ItineraryViewModel
├── MainActivity.kt
└── MysoreApplication.kt
```

**Patterns used:**
- MVVM (ViewModel + StateFlow)
- Repository Pattern
- Dependency Injection (Hilt)
- Single Activity with Compose Navigation

---

## ⚙️ Setup Instructions

### Prerequisites
- Android Studio Hedgehog (2023.1.1) or newer
- JDK 11+
- Android SDK 26+
- Google Maps API Key (for map navigation)

### Step 1 — Clone / Create the Project

1. Open **Android Studio**
2. Click **File → New → New Project**
3. Choose **Empty Activity** (Compose)
4. Set:
   - **Name:** `MysoreTrip`
   - **Package:** `com.mysoretrip`
   - **Language:** Kotlin
   - **Min SDK:** API 26 (Android 8)
5. Click **Finish**

### Step 2 — Replace Project Files

Copy all provided source files into their respective paths as shown in the project structure above.

### Step 3 — Add Gson Dependency

In `app/build.gradle.kts`, add inside `dependencies {}`:

```kotlin
implementation("com.google.code.gson:gson:2.10.1")
```

### Step 4 — Add Google Maps API Key

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a project → Enable **Maps SDK for Android**
3. Create an API key
4. In `app/build.gradle.kts`, replace:
   ```kotlin
   manifestPlaceholders["MAPS_API_KEY"] = "YOUR_GOOGLE_MAPS_API_KEY"
   ```
   with your actual key.

> **Note:** Without a real API key, the app still works fully. The "Open in Google Maps" button uses a browser URL and does not require an in-app Maps SDK key.

### Step 5 — Sync & Run

1. Click **File → Sync Project with Gradle Files**
2. Wait for indexing to complete
3. Connect an Android device or start an emulator (API 26+)
4. Click **Run ▶**

---

## 📦 Key Dependencies

```toml
# Jetpack Compose BOM
androidx-compose-bom = "2024.11.00"

# Navigation
androidx-navigation-compose = "2.8.5"

# Room Database
room = "2.6.1"

# Hilt Dependency Injection
hilt = "2.52"

# Coil (Image Loading)
coil = "2.7.0"

# Maps
maps-compose = "4.4.1"

# Gson (for Room type converters)
gson = "2.10.1"
```

---

## 🗄️ Database

The app uses **Room** with two tables:

| Table | Purpose |
|---|---|
| `tourist_places` | 9 Mysore attractions with full details |
| `itineraries` | Pre-seeded 1/2/3-day trip plans |

Data is seeded automatically on first launch via `MysoreDatabase.Callback`.

---

## 🎨 UI Design

- **Material 3** with custom Mysore-inspired colour palette
  - Primary: Royal Purple (`#4A1B7C`)
  - Secondary: Mysore Gold (`#C8960C`)
  - Background: Warm Cream (`#FDF6E3`)
- **Serif typography** for headings (palace heritage feel)
- Card-based layouts with smooth Compose animations
- Bottom navigation: Home · Explore · Itinerary · Favorites

---

## 🔒 Permissions Used

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

---

## 📝 Tourist Places Included

1. 🏛️ **Mysore Palace** — Heritage
2. ⛪ **Chamundi Hills** — Religious
3. 🦁 **Mysore Zoo** — Nature
4. 🌿 **Brindavan Gardens** — Nature
5. ⛪ **St. Philomena's Church** — Religious
6. 🐦 **Karanji Lake** — Nature
7. 🖼️ **Jaganmohan Palace** — Heritage
8. 🚂 **Rail Museum** — Museum
9. 🦜 **Ranganathittu Bird Sanctuary** — Nature

---

## 🚀 Future Enhancements

- [ ] Offline maps caching
- [ ] User reviews and ratings
- [ ] Weather widget
- [ ] Multi-language support (Kannada)
- [ ] Share itinerary as PDF
- [ ] Push notifications for visit reminders

---

*Made with ❤️ for travellers exploring the City of Palaces*
