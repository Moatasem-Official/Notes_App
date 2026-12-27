<div align="center">
  <img src="./assets/repo-banner.svg" alt="Nota — Notes App Banner" width="100%" />
  <br /><br />
  <img src="./assets/readme-logo.png" width="92" alt="Nota App Logo" />
  <br /><br />
  <img src="https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-%5E3.8.1-0175C2?logo=dart&logoColor=white" alt="Dart SDK" />
  <img src="https://img.shields.io/badge/State-BLoC%20%2F%20Cubit-38BDF8" alt="BLoC / Cubit" />
  <img src="https://img.shields.io/badge/Storage-Hive%20Local%20DB-A855F7" alt="Hive Local DB" />
</div>

# Nota — Notes App

**Nota** is an offline-first, dark-themed Flutter notes application powered by **Hive** local persistence and **BLoC / Cubit** state management, featuring color-coded note cards, instant keyword search, delete safeguards, and staggered list animations.

---

## Architecture Overview

```mermaid
flowchart LR
    UI["Presentation (4 Screens)<br/>SplashScreen · HomeScreen · EditNoteScreen · SearchScreen"] --> Cubit["NotesCubit & NotesCubitState<br/>BlocObserverClass"]
    Cubit --> Hive[("Hive Local Box ('notes_box')<br/>NoteModel · NoteModelAdapter")]
```

---

## Implemented Features

- **Offline CRUD (`NotesCubit` & `Hive`):** Create, read, update, and delete `NoteModel` records persisted locally in `notes_box` (`@HiveType(typeId: 0)`) with reactive snackbar confirmations (`Get.showSnackbar`).
- **Color-Coded Organization:** Assign custom palette colors during note creation (`CustomBottomSheetContent`) and reassign colors in `EditNoteScreen`.
- **Instant Keyword Search (`SearchScreen`):** Filter notes dynamically in real time across titles and content with an illustrated empty-results fallback (`CustomNoResultsView`).
- **Delete Safeguard:** Confirmation dialog before deleting records from `Hive` (`notesBox.delete(note.key)`).
- **Dark UI & Animations:** Animated `SplashScreen` (`AnimatedParticles`, elastic scale & fade transitions, `Poppins` typography) and `flutter_staggered_animations` note feed.

---

## Tech Stack

| Category | Packages |
| --- | --- |
| **Framework & SDK** | `flutter`, Dart `^3.8.1`, `cupertino_icons` |
| **State Management** | `flutter_bloc ^9.1.1`, `bloc ^9.0.0`, `equatable ^2.0.7` |
| **Local Persistence** | `hive ^2.2.3`, `hive_flutter ^1.1.0`, `hive_generator ^2.0.1`, `build_runner ^2.5.4` |
| **UI & Utilities** | `flutter_staggered_animations ^1.1.1`, `flutter_svg ^2.2.0`, `get ^4.7.2`, `modal_progress_hud_nsn ^0.5.1`, `device_preview ^1.3.1` |

---

## Project Structure

```text
lib/
├── app_router.dart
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

## Screenshots

<details>
<summary>View Nota App Screenshots (8 Screens)</summary>

<div align="center">
  <table>
    <tr>
      <td align="center"><img src="screenshots/01-splash-screen.jpg" width="180" alt="Splash Screen" /><br /><sub><b>Splash Screen</b></sub></td>
      <td align="center"><img src="screenshots/02-empty-home.jpg" width="180" alt="Empty Home State" /><br /><sub><b>Empty Home State</b></sub></td>
      <td align="center"><img src="screenshots/03-add-note-bottom-sheet.jpg" width="180" alt="Add Note Bottom Sheet" /><br /><sub><b>Add Note &amp; Color Picker</b></sub></td>
      <td align="center"><img src="screenshots/04-notes-feed-added.jpg" width="180" alt="Notes Feed &amp; Snackbar" /><br /><sub><b>Notes Feed &amp; Snackbar</b></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="screenshots/05-edit-note-color-picker.jpg" width="180" alt="Edit Note Screen" /><br /><sub><b>Edit Note &amp; Palette</b></sub></td>
      <td align="center"><img src="screenshots/06-search-results.jpg" width="180" alt="Instant Search Results" /><br /><sub><b>Keyword Search Results</b></sub></td>
      <td align="center"><img src="screenshots/07-search-no-results.jpg" width="180" alt="Search Empty Results" /><br /><sub><b>Search No-Results State</b></sub></td>
      <td align="center"><img src="screenshots/08-delete-confirmation-dialog.jpg" width="180" alt="Delete Confirmation Dialog" /><br /><sub><b>Delete Confirmation</b></sub></td>
    </tr>
  </table>
</div>

</details>

---

## Getting Started

1. **Install dependencies**
   ```bash
   flutter pub get
   ```
2. **Generate Hive TypeAdapters (if modifying `NoteModel`)**
   ```bash
   dart run build_runner build --delete-conflicting-outputs
   ```
3. **Run the app**
   ```bash
   flutter run
   ```

---

## Author

**Moatasem Nagy** — Mobile Software Engineer (Flutter · Dart · iOS & Android)  
[GitHub](https://github.com/Moatasem-Official) · [LinkedIn](https://www.linkedin.com/in/eng-moatasem-nagy/) · [moatasemnagy3@gmail.com](mailto:moatasemnagy3@gmail.com)
