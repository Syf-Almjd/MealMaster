# MealMaster

**Early-stage Flutter prototype of a meal-planning app ("Prepare, Cook & Shop") with Firebase authentication, an onboarding flow and an admin orders view.**

[![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com)
[![State](https://img.shields.io/badge/state-BLoC-blueviolet)](https://bloclibrary.dev)
[![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/MealMaster)](https://github.com/Syf-Almjd/MealMaster/commits)

> **Project status: prototype (2023).** Authentication, onboarding and the admin screen are implemented. The customer home screen is a placeholder and the recipe/menu features described in the onboarding slides were not built. Treat this as a learning project, not a finished product.

## What is implemented

- **Onboarding slider** - five animated slides introducing the idea (cook, prepare, share).
- **Sign up / log in** with Firebase Authentication (email + password); sign-up also writes the user's name, gender, phone and email to a Cloud Firestore `users` document.
- **Auth-gated routing** - a `StreamBuilder` on `authStateChanges()` sends signed-out users to the intro flow, signed-in users to the home screen, and a designated admin account to the admin page.
- **Admin page** - live list of documents from the Firestore `orders` collection with delete-by-double-tap.
- **BLoC setup** - `AppComponentCubit`, `NavigationCubit` and a `BlocObserver` for logging.

Not implemented: the customer home screen (placeholder text), recipes, weekly menus and shopping lists.

## Tech stack

| Area | Technology |
|---|---|
| Framework | Flutter (Dart `>=2.18.4 <3.0.0`) |
| State | `bloc`, `flutter_bloc` |
| Backend | Firebase Auth, Cloud Firestore |
| UI | `google_fonts`, `hexcolor`, `awesome_snackbar_content` |
| Storage | `shared_preferences` |

## Architecture

```mermaid
flowchart TD
    M["main.dart<br/>Firebase.initializeApp"] --> G{"authStateChanges()"}
    G -->|"signed out"| I["IntroPages slider"]
    I --> L["Login / SignUp"]
    L -->|"createUser / signIn"| FA[("Firebase Auth")]
    L -->|"profile document"| FS[("Firestore: users")]
    G -->|"signed in"| H["HomePage (placeholder)"]
    G -->|"admin account"| A["AdminPage"]
    A -->|"stream / delete"| O[("Firestore: orders")]
```

## Project structure

```text
MealMaster/
├── lib/
│   ├── main.dart            # Firebase init, auth-gated routing
│   ├── Slider/              # onboarding slides
│   ├── LoginSignup/         # Login.dart, SignUp.dart
│   ├── Controllers/         # sign-up controller
│   ├── Cubits/              # app component + navigation cubits, BlocObserver
│   ├── Admin/               # admin orders screen
│   ├── Home/                # home placeholder
│   └── Components/          # shared text field / button widgets
├── assets/                  # logo and slider GIFs
└── pubspec.yaml
```

## Getting started

**Prerequisites:** Flutter SDK (the project targets the Dart 2.18 era, so a recent SDK may need `flutter pub upgrade` and minor migration) and a Firebase project with Email/Password auth and Firestore enabled.

**Firebase setup (required).** The repository does **not** include Firebase client configuration, and `lib/main.dart` imports `lib/DB_API/firebase_options.dart`, which you must generate yourself:

```bash
dart pub global activate flutterfire_cli
flutterfire configure --out=lib/DB_API/firebase_options.dart
```

Also update the app name passed to `Firebase.initializeApp` in `main.dart` and the admin user ID in the auth check to match your own project.

```bash
git clone https://github.com/Syf-Almjd/MealMaster.git
cd MealMaster
flutter pub get
flutter run
```

I have not built this project against a current Flutter SDK.

## Author

**Saif Almajd** - full-stack / Flutter engineer. GitHub: [@Syf-Almjd](https://github.com/Syf-Almjd)
