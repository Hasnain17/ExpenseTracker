# Expense Tracker - AI-Generated Personal Expense Tracker

> **Disclaimer:** This project was totally generated with **Google Gemini AI agents** to test the accuracy and capabilities of modern AI-driven development. It is intended for testing purposes only to evaluate the current enhancements in the Google Gemini agent ecosystem.

## 🌟 Project Overview

**Expense Tracker** is a simple, intuitive Personal Expense Tracker built with modern Android development practices. The app features a professional "light-green" financial motif and follows Material 3 design principles to provide a clean and calming user experience.

### Key Features
- **Total Spent Dashboard**: A hero card at the top providing an instant summary of your total expenditure.
- **Categorized Transactions**: A scrollable list of recent expenses with semantic color-coding (e.g., Red for Food, Blue for Transport).
- **Quick Entry**: A Floating Action Button (FAB) that opens an elegant Material 3 BottomSheet for rapid expense logging.
- **Real-time Updates**: Automated balance calculations using reactive data streams.

---

## 🏗️ Project Architecture

The app follows the **MVVM (Model-View-ViewModel)** architectural pattern combined with the **Repository Pattern** to ensure a clean separation of concerns, testability, and maintainability.

- **View (UI Layer)**: Built entirely with **Jetpack Compose**. It observes the state from the ViewModel and renders the UI accordingly.
- **ViewModel**: Manages UI state and acts as a bridge between the UI and the Data Layer. It uses Kotlin Flow for reactive updates.
- **Repository**: Serves as the single source of truth for data, abstracting the Room database implementation from the rest of the app.
- **Model (Data Layer)**: Utilizes **Room Database** for local persistence of transactions.

---

## 📁 Project Structure

```text
com.example.expensetracker/
├── data/
│   ├── local/              # Room Database, DAOs, and Entities
│   └── repository/         # Data Repository implementation
├── ui/
│   ├── components/         # Reusable Compose UI elements (Cards, Items)
│   ├── screens/            # Main screen layouts and BottomSheets
│   └── theme/              # Material 3 Theme, Color, and Type definitions
├── viewmodel/              # ViewModels for state management
└── MainActivity.kt         # App entry point and Navigation host
```

---

## 🛠️ Tech Stack

- **Language**: [Kotlin](https://kotlinlang.org/)
- **UI Framework**: [Jetpack Compose](https://developer.android.com/jetpack/compose)
- **Architecture**: MVVM + Repository Pattern
- **Database**: [Room](https://developer.android.com/training/data-storage/room)
- **Dependency Management**: Gradle Version Catalog (libs.versions.toml)
- **Design System**: Material 3 (M3)
- **Asynchrony**: Kotlin Coroutines & Flow

---

## 🚀 How to Run

1. Clone this repository.
2. Open the project in **Android Studio (Ladybug or newer)**.
3. Sync the project with Gradle files.
4. Run the app on an emulator or a physical device.

---

*This project serves as a benchmark for AI-assisted coding and demonstrates the potential of Gemini-powered agents in creating fully functional, architecturally sound Android applications.*
