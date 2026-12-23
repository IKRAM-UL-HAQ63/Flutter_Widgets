# Flutter Widgets Practice

A Flutter practice project covering core Flutter widgets and UI concepts through small, focused example screens.

## Overview

This repository contains hands-on practice examples built while learning Flutter UI development. Each file in `lib/widgets/` isolates one widget or layout concept — such as `Container`, `Row`/`Column`, `Stack`, `ListView`, `GridView`, dialogs, drawers, and navigation components — so it can be studied and run on its own.

## Screenshots

| Day19 UI | Form Example | Form Submitted |
| --- | --- | --- |
| ![Day19 UI](screenshots/day19-ui.png) | ![Form Example](screenshots/form-example.png) | ![Form Submitted](screenshots/form-submitted.png) |

## Widgets and Concepts Practiced

**Layout**
- `Container` and its attributes (padding, margin, decoration, alignment)
- `Row`, `Column`, and `Wrap` for arranging widgets and icons
- `Stack` and `Positioned` for overlapping layouts
- `LayoutBuilder` and `MediaQuery` for responsive sizing
- Scrollable widgets

**Lists and Grids**
- `ListView` with `Card` and reusable custom widgets
- `GridView` using count, extent, and builder constructors

**Input and Forms**
- `TextButton` and `ElevatedButton`
- `DropdownButton`
- Forms with text fields and validation

**Feedback and Overlays**
- `AlertDialog`
- `SnackBar`
- `Dismissible` list items with SnackBar feedback
- Modal bottom sheet

**Navigation**
- `Drawer` with `CircleAvatar` header
- `BottomNavigationBar`
- `TabBar`

**UI Design Practice**
- A Day 19 UI design screen (`day19ui.dart`) combining multiple widgets into one interface, using the hotel images and icons in `assets/Images/`

## Tech Stack

- **Framework:** Flutter
- **Language:** Dart
- **UI packages:** `google_fonts`, `font_awesome_flutter`, `flutter_svg`, `badges`, `flutter_rating_bar`, `cached_network_image`, `flutter_slidable`, `country_code_picker`
- **Also declared in `pubspec.yaml`:** `provider`, `get`, `http`, `shared_preferences`, `image_picker`, and Firebase packages (`firebase_core`, `firebase_auth`, `cloud_firestore`, `firebase_storage`, `firebase_messaging`) with Firebase initialized in `main.dart`

## Project Structure

```
lib/
├── main.dart
├── firebase_options.dart
├── firebase_file/
├── ui_helper/
│   ├── uitest.dart
│   └── util.dart
└── widgets/
    ├── alertdialog_btn_drawer_snackbar.dart
    ├── atributes.dart
    ├── bottomnavigationbar.dart
    ├── container.dart
    ├── day19ui.dart
    ├── dismissible_snackbar.dart
    ├── drawer_circleavator.dart
    ├── dropdownbuton.dart
    ├── forms.dart
    ├── gridview_count_extent_builder.dart
    ├── lbuilder_mediaquery.dart
    ├── modelbottomsheet.dart
    ├── rcw_btn_listview_card.dart
    ├── row_Icons.dart
    ├── row_column_wrap.dart
    ├── scrolible_widget.dart
    ├── snackbar.dart
    ├── stack_positioned.dart
    ├── tabbar.dart
    ├── textbtn_elevatedbtn.dart
    └── wraping.dart
```

## Getting Started

```bash
git clone https://github.com/IKRAM-UL-HAQ63/Flutter_Widgets.git
cd Flutter_Widgets
flutter pub get
flutter run
```

Each file in `lib/widgets/` is a standalone practice example. To run a specific example, set its screen as the `home` widget in `main.dart`. Note: `main.dart` currently sets the Day19 widget as the `home` widget.

## Author

**IKRAM UL HAQ**

- GitHub: [IKRAM-UL-HAQ63](https://github.com/IKRAM-UL-HAQ63)
- LinkedIn: [IKRAM UL HAQ](https://www.linkedin.com/in/ikram-ul-haq3/)
