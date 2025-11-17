# Nota - Notes App

A beautifully designed and feature-rich notes application built with Flutter. Nota provides a seamless experience for creating, managing, and organizing your thoughts and ideas. With a clean user interface, smooth animations, and local data persistence, it's your perfect digital notebook.

## Features

*   **Create, Read, Update, & Delete (CRUD):** Full functionality to manage your notesEffortlessly.
*   **Color-Coded Notes:** Assign different colors to your notes for better organization and visual appeal using a vibrant color palette.
*   **Powerful Search:** Quickly find any note by searching for keywords in the title or content.
*   **Local Storage:** All your notes are securely stored on your device using **Hive**, ensuring fast access and offline availability.
*   **Elegant UI & Animations:** Experience a modern interface with engaging animations, including a beautiful splash screen and staggered list animations for a fluid user experience.
*   **State Management with BLoC:** Built with the BLoC (Business Logic Component) pattern for predictable and scalable state management.

## Technologies Used

*   **Framework:** Flutter
*   **State Management:** `flutter_bloc`
*   **Local Database:** `hive` & `hive_flutter`
*   **UI & Animations:** `flutter_staggered_animations`, `flutter_svg`
*   **Utilities:** `get` for snackbars and navigation.
*   **Development Tool:** `device_preview` for responsive UI testing.

## Project Structure

The project follows a clean architecture, separating concerns for better maintainability and scalability.

```
lib/
├── bussines_logic/  # BLoC/Cubit for state management (NotesCubit)
├── constants/       # Application-wide constants (e.g., color palettes)
├── data/            # Data models (NoteModel) and Hive database logic
├── presentation/    # UI Layer
│   ├── screens/     # Main screens of the app (HomeScreen, EditNoteScreen, etc.)
│   └── widgets/     # Reusable UI components
├── main.dart        # Main entry point of the application
└── bloc_observer.dart # Observes BLoC state changes for debugging
```

## Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

*   Flutter SDK installed on your machine. You can find installation instructions [here](https://flutter.dev/docs/get-started/install).

### Installation

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/Moatasem-Official/Notes_App.git
    ```

2.  **Navigate to the project directory:**
    ```sh
    cd Notes_App
    ```

3.  **Install dependencies:**
    ```sh
    flutter pub get
    ```

4.  **Run the Hive code generator:**
    ```sh
    flutter packages pub run build_runner build
    ```

5.  **Run the application:**
    ```sh
    flutter run
