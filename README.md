# Employee Self-Service Application

A Flutter employee self-service client with work-planning, attendance, account verification and notification workflows.

## Features

- Sign-in and verification user interface
- Dashboard and employee service navigation
- Work-location selection, time-in and time-out workflows
- Attendance records and work-plan screens
- Location and notification service integrations

## Technology stack

Flutter · Dart · Dio · Provider · Firebase Cloud Messaging · Geolocator · SharedPreferences · WebView

## Getting started

### Prerequisites

- Flutter SDK and Dart compatible with [the project manifest](pubspec.yaml) (Dart constraint: `>=3.0.0 <4.0.0`).
- A supported device/emulator and the required platform development tools.
- This client depends on an authorized enterprise backend. Use approved environment configuration and accounts; never share production endpoints, employee data or access credentials. See the existing documentation for internal setup.

### Run locally

```bash
git clone https://github.com/ShaheerAli5/Sharqi-App.git
cd Sharqi-App
flutter pub get
flutter run
```

### Development checks

```bash
flutter analyze
flutter test
```

## Code overview

- [`lib/features/`](lib/features/)
- [`lib/core/services/attendance_repository.dart`](lib/core/services/attendance_repository.dart)
- [`lib/core/services/`](lib/core/services/)
- [`lib/data/models/`](lib/data/models/)
- [`APP_DOCUMENTATION.md`](APP_DOCUMENTATION.md)
- [`MIGRATION_REPORT.md`](MIGRATION_REPORT.md)

## Project status

Documentation describes the mobile client only. Live enterprise service access and deployment are not implied.

Setup commands are provided as a development guide; a build or live deployment has not been verified as part of this documentation update.
