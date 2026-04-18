# Project Plan

Expense Tracker: A simple Personal Expense Tracker with a light-green financial motif. Features a "Total Spent" card, a list of recent transactions (Red for Food, Blue for Transport), and a FAB to add expenses via a BottomSheet. Built with Jetpack Compose and Material 3.

## Project Brief

# Project Brief: Expense Tracker Tracker

## Features
- **Financial Summary Dashboard**: A high-impact "Total Spent" card at the top of the screen featuring a light-green financial motif to provide immediate spending insights.
- **Categorized Transaction Feed**: A scrollable list of recent transactions utilizing semantic color coding—**Red for Food** and **Blue for Transport**—for effortless visual parsing.
- **Rapid Expense Entry**: A Floating Action Button (FAB) that triggers a Material 3 BottomSheet, allowing users to quickly log new expenses with minimal friction.
- **Real-time Spending Calculation**: Automatic updates to the total expenditure as new transactions are added, ensuring the dashboard always reflects the current balance.

## High-Level Technical Stack
- **Kotlin**: The core language for modern, type-safe Android development.
- **Jetpack Compose**: For building a reactive, Material 3-compliant UI with a vibrant, energetic aesthetic.
- **Kotlin Coroutines & Flow**: To manage asynchronous operations and ensure a smooth, stutter-free user experience.
- **KSP (Kotlin Symbol Processing)**: For efficient, high-performance code generation during the build process.
- **Jetpack ViewModel**: To maintain UI state across configuration changes and handle business logic.
- **Material 3 (M3)**: Leveraging the latest Material Design components and dynamic color system for a professional financial feel.

## Implementation Steps

### Task_1_Setup_Data_And_Theme: Set up the Room database (Expense entity, DAO, Database) and the Material 3 Theme with a light-green financial motif and edge-to-edge support.
- **Status:** IN_PROGRESS
- **Acceptance Criteria:**
  - Room database and Repository are implemented
  - Material 3 Theme with green color scheme is defined
  - Edge-to-edge display is configured in MainActivity
- **StartTime:** 2026-04-13 22:20:02 PKT

### Task_2_ViewModel_And_UI_Components: Develop the ExpenseViewModel for state management and the core UI components: the 'Total Spent' card and the Transaction list item with color coding (Red/Food, Blue/Transport).
- **Status:** PENDING
- **Acceptance Criteria:**
  - ViewModel provides a Flow of expenses and the total sum
  - Total Spent card UI is implemented
  - Transaction list item uses category-based color coding

### Task_3_Main_Screen_And_Add_Expense: Build the main dashboard with a scrollable list and a FAB. Implement the BottomSheet for rapid expense entry and ensure real-time updates.
- **Status:** PENDING
- **Acceptance Criteria:**
  - Main screen displays the summary card and transaction feed
  - FAB triggers a BottomSheet to add new expenses
  - Dashboard updates immediately when a new expense is added

### Task_4_App_Icon_And_Verification: Generate an adaptive app icon and perform final verification of the app's functionality and UI alignment.
- **Status:** PENDING
- **Acceptance Criteria:**
  - Adaptive app icon is created and applied
  - Project builds successfully
  - App does not crash and meets all functional requirements
  - Critic_agent verifies stability and UI alignment

