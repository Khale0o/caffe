# Café point of sale

Flutter application for managing customer orders, checkout and reporting in a café. The point-of-sale screen and order workflow share a local SQLite database, so records stay on the device.

## How the app is organized

- [Features](lib/features) groups customer entry, orders, invoices, reporting, administration and backups.
- [Database](lib/core/database) defines the tables, seed data and migrations.
- [Routing](lib/core/router) connects the screens with go_router. Riverpod manages application state.
- PDF and printing packages support invoice output.

## Run locally

Use Flutter with Dart 3.10.4 or a compatible later Dart 3 release. From the project root, run `flutter pub get` and `flutter run` on a supported native device. Use sample transactions when trying the reports and backup workflow.
