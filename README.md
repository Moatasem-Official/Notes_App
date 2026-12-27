<div align="center">
  <img src="./assets/repo-banner.svg" alt="Nota Notes App Banner" width="100%" />
  <br /><br />
  <img src="assets/images/Nota%20App%20Logo%20-%20Sleek%20and%20Minimalist.png" width="140" alt="Nota App Logo" />
</div>

# Nota — Notes App

**Nota** is an offline-first, dark-themed Flutter notes application powered by **Hive** local persistence and **BLoC / Cubit** state management, featuring color-coded notes, instant keyword search, and staggered list animations.

---

## Implemented Features

- **Offline CRUD (`NotesCubit` & `Hive`):** Create, read, update, and delete `NoteModel` records stored locally in `notes_box` (`@HiveType(typeId: 0)`).
- **Color-Coded Organization:** Assign custom palette colors during note creation (`BottomSheet`) and editing (`EditNoteScreen`).
- **Instant Search (`SearchScreen`):** Filter notes dynamically by matching keywords across titles and content.
- **Dark UI & Animations:** Animated `SplashScreen` (fade, scale, background color transitions) and `flutter_staggered_animations` note feed.

---

## Tech Stack

| Category | Packages |
| --- | --- |
| **Framework & SDK** | Flutter, Dart `^3.8.1` |
| **State Management** | `flutter_bloc`, `bloc`, `equatable` |
| **Local Persistence** | `hive`, `hive_flutter`, `hive_generator`, `build_runner` |
| **UI & Utilities** | `flutter_staggered_animations`, `flutter_svg`, `get`, `modal_progress_hud_nsn`, `device_preview` |

---

## Project Structure

```text
lib/
├── bloc_observer.dart
├── main.dart                           # Hive init, NoteModelAdapter registration, dark theme
├── bussines_logic/cubits/cubit/        # NotesCubit & NotesCubitState
├── constants/app_constants.dart
├── data/
│   ├── helpers/helper_functions.dart
│   └── models/note_model.dart          # HiveObject model + note_model.g.dart
└── presentation/
    ├── screens/                        # SplashScreen, HomeScreen, EditNoteScreen, SearchScreen
    └── widgets/                        # Home, Edit, Search, and Splash modular widgets
```

---

## Getting Started

```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter run
```

---

## Author

**Moatasem Nagy** — Mobile Software Engineer (Flutter · Dart · iOS & Android)  
[GitHub](https://github.com/Moatasem-Official) · [LinkedIn](https://www.linkedin.com/in/eng-moatasem-nagy/) · [moatasemnagy3@gmail.com](mailto:moatasemnagy3@gmail.com)
