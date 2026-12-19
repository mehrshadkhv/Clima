[English](README.md) | [فارسی](README.fa.md)

# Clima

[![Flutter 3.50.0](https://img.shields.io/badge/Flutter-3.50.0-02569B?logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart 3.14.0](https://img.shields.io/badge/Dart-3.14.0-0175C2?logo=dart&logoColor=white)](https://dart.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22863A)](LICENSE)

Clima is a Flutter app that shows the current weather where you are or in a city you choose. It pairs the temperature with a weather icon and a short suggestion about what to wear or do.

## Screenshots

The first screen shows 28°C in Globe. Searching for Tehran updates the same screen to 2°C and swaps the ice cream suggestion for a scarf and gloves.

| Current weather | City search | Search result |
| :---: | :---: | :---: |
| <img src="assets/screenshots/main_screen.png" alt="Cloudy weather in Globe at 28°C" width="200"/> | <img src="assets/screenshots/choose_city_screen(1).png" alt="Tehran entered in the city search field" width="200"/> | <img src="assets/screenshots/main_screen(1).png" alt="Cloudy weather in Tehran at 2°C" width="200"/> |

<details>
<summary>App icon, launch screen, loading indicator and empty search field</summary>

| App icon | Launch | Loading | City input |
| :---: | :---: | :---: | :---: |
| <img src="assets/screenshots/Logo.png" alt="Clima icon on the Android home screen" width="200"/> | <img src="assets/screenshots/splash_screen.png" alt="Clima launch screen" width="200"/> | <img src="assets/screenshots/loading_screen.png" alt="Loading indicator while Clima fetches the weather" width="200"/> | <img src="assets/screenshots/choose_city_screen.png" alt="Empty city name field and Get Weather button" width="200"/> |

</details>

## Features

- **Local weather:** On startup, Clima uses the device’s coordinates to request current conditions from [OpenWeather](https://openweathermap.org/current).
- **City search:** Tap the city icon, enter a name and tap **Get Weather**. The result appears on the main screen.
- **Back to your location:** Tap the arrow to fetch the weather at your current coordinates again.
- **Weather at a glance:** The screen displays the city and temperature in whole degrees Celsius. The weather condition determines the icon, while the temperature determines the message.

## Tech stack and architecture

I kept screen state local with `StatefulWidget` and `setState`. `Navigator` handles the three screens. There’s no separate state management package or local database.

`LoadingScreen` asks `WeatherModel` for the local weather. The model gets coordinates from `Location` and passes a request to `NetworkHelper`, which fetches and decodes the JSON response. `LocationScreen` displays the result. For a city search, `CityScreen` returns just the name through `Navigator.pop`, and `LocationScreen` asks the same model for new data.

```text
lib/
├── main.dart                  # App entry point and dark theme
├── screens/
│   ├── loading_screen.dart    # First weather request
│   ├── location_screen.dart   # Weather display and refresh
│   └── city_screen.dart       # City name input
├── services/
│   ├── location.dart          # Device coordinates
│   ├── networking.dart        # HTTP GET and JSON decoding
│   └── weather.dart           # OpenWeather queries, icons and messages
└── utilities/
    └── constants.dart         # Shared text styles and input decoration
```

### Packages

Versions below come from [pubspec.lock](pubspec.lock). The dependency constraints are in [pubspec.yaml](pubspec.yaml).

| Package | Version | Role |
| --- | --- | --- |
| [material_ui](https://pub.dev/packages/material_ui) | `1.14.0` | Material widgets, theme and navigation |
| [geolocator](https://pub.dev/packages/geolocator) | `14.2.0` | Device location |
| [http](https://pub.dev/packages/http) | `1.7.0` | Requests to OpenWeather |
| [flutter_spinkit](https://pub.dev/packages/flutter_spinkit) | `5.2.2` | Double-bounce loading animation |
| [cupertino_icons](https://pub.dev/packages/cupertino_icons) | `1.0.9` | Icon package declared in the project; the current screens use Material icons |

Development dependencies: `flutter_test` from the Flutter SDK and `flutter_lints` `5.0.0`.

## Getting started

### 1. Check your setup

This checkout uses Flutter `3.50.0` and Dart `3.14.0`. The project declares Dart `^3.8.0`, but the locked packages require Dart `>=3.14.0 <4.0.0` and Flutter `>=3.47.0`. Use an Android device or emulator with internet access and location services enabled.

```sh
flutter doctor
flutter devices
```

### 2. Clone the repository and install dependencies

```sh
git clone https://github.com/mehrshadkhv/Clima.git
cd Clima
flutter pub get
```

### 3. Configure OpenWeather

Get your own [OpenWeather API key](https://home.openweathermap.org/api_keys). In your local copy of [lib/services/weather.dart](lib/services/weather.dart), set the `apiKey` constant to your key. This version reads the constant directly. Keep that edit local and leave it out of commits.

### 4. Run the app

```sh
flutter run
```

Allow location access when prompted. On an emulator, set a simulated location before launching the app. To check the city search, tap the city icon, enter `Tehran` and tap **Get Weather**. The temperature will reflect current conditions, not necessarily the screenshot.

## License

Clima is available under the [MIT License](LICENSE).
