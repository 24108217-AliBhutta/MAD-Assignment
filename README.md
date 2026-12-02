# jerryALI — Android Application (Assignment 2 & Assignment 3)

**jerryALI** (`com.example.jerryali`) is a native Android application developed in **Java and XML**. Originally designed in Assignment 2 as a blue-and-white smart workspace prototype with user authentication screens, it has been extended in Assignment 3 with **SQLite local data persistence**, **Custom and Default Adapters**, **Options, Context, and Popup Menus**, **Tab Navigation**, and a **Navigation Drawer**.

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Features Implemented](#features-implemented)
3. [Navigation Flow](#navigation-flow)
4. [Data Source & Database Schema](#data-source--database-schema)
5. [Project Structure](#project-structure)
6. [Setup & Installation](#setup--installation)

---

## Project Overview
* **Course:** Mobile Application Development
* **Platform:** Android (Min SDK 24 / Target SDK 35)
* **Language & UI:** Java and XML (Material Components, CardView, RecyclerView, ListView, ViewPager2, DrawerLayout)
* **Local Data Storage:** SQLite (`jerryali.db`)

---

## Features Implemented

### 1. Preserved Assignment 2 Authentication Modules
All Assignment 2 authentication screens remain fully functional and integrated with SQLite and `SharedPreferences`:
* **Splash Screen (`SplashActivity`):** Branded launch screen with smooth transition to the login screen.
* **User Registration (`RegisterActivity`):** Validates user input and stores new accounts in the SQLite `users` table.
* **User Login (`LoginActivity`):** Authenticates registered SQLite users (with demo sign-in fallback) and persists session details.
* **Password Recovery (`ForgotPasswordActivity`):** Email verification and password reset workflow.

### 2. Adapters & UI Data Display
* **Custom Adapter (`ToolkitAdapter` + `RecyclerView`):**
  * Binds `ToolkitItem` objects retrieved from SQLite to custom Material card layouts (`item_toolkit.xml`).
  * Displays dynamic two-letter badges, favorite star indicators (`★`), titles, descriptions, category tags, and a three-dot action button.
* **Default Adapter (`ArrayAdapter<String>` + `ListView`):**
  * Powers the **Quick Notes** section (`NotesFragment`), displaying persistent user notes stored in SQLite.

### 3. SQLite Data Source Integration (`DatabaseHelper`)
* Uses `SQLiteOpenHelper` to manage `jerryali.db` with full **Create, Read, Update, and Delete (CRUD)** operations.
* Automatically seeds default workspace toolkit items and sample notes on first launch, with an option to reset sample data at any time.

### 4. Menus Implementation
* **Options Menu (`options_menu.xml`):**
  * Accessible from the top `MaterialToolbar` in `MainActivity`.
  * Actions: *Add Toolkit Item*, *Sort A–Z*, *Reset Sample Data*, *About jerryALI*, and *Sign Out*.
* **Context Menu (`OnCreateContextMenuListener` / `registerForContextMenu`):**
  * Triggered by long-pressing any `RecyclerView` toolkit card (to **Edit** or **Delete** the item) or long-pressing any `ListView` note (to **Delete** the note).
* **Popup Menu (`popup_item_menu.xml`):**
  * Triggered by tapping the three-dot (`⋮`) icon on an individual toolkit card.
  * Actions: *View Details*, *Pin / Unpin Favorite*, *Edit Item*, and *Delete Item*.

### 5. Navigation Components
* **Navigation Drawer (`DrawerLayout` + `NavigationView`):**
  * Slide-out side navigation drawer displaying the active user's name and email in `nav_header.xml`.
  * Provides direct navigation to *Toolkit Dashboard*, *Quick Notes*, *My Profile*, *Add New Toolkit Item*, *About Application*, and *Sign Out*.
* **Tab Navigation (`TabLayout` + `ViewPager2` + `MainPagerAdapter`):**
  * Enables swipeable and tap-based switching between three core tabs:
    1. **Toolkit:** Custom `RecyclerView` dashboard backed by SQLite.
    2. **Quick Notes:** `ListView` with `ArrayAdapter` for rapid note-taking.
    3. **Profile:** Displays active session information, live SQLite record counts, and sign-out controls.

---

## Navigation Flow

```text
SplashActivity
      │
      ▼
LoginActivity ◄───► RegisterActivity
      │       ◄───► ForgotPasswordActivity
      ▼
MainActivity (MaterialToolbar + Options Menu + Navigation Drawer)
      │
      ├──► Tab 1: ToolkitFragment (RecyclerView + Custom ToolkitAdapter + Popup & Context Menus)
      ├──► Tab 2: NotesFragment   (ListView + Default ArrayAdapter + Context Menu)
      └──► Tab 3: ProfileFragment (User Session Info + SQLite Statistics + Sign Out)
```

---

## Data Source & Database Schema

The application connects to a local SQLite database named **`jerryali.db`** containing three tables:

| Table Name | Columns | Purpose |
| :--- | :--- | :--- |
| `users` | `id` (PK), `name`, `email` (UNIQUE), `password` | Stores registered user credentials from Assignment 2 registration. |
| `toolkit_items` | `id` (PK), `title`, `subtitle`, `category`, `favorite` | Stores workspace modules displayed in `ToolkitFragment`. |
| `quick_notes` | `id` (PK), `note_text` | Stores quick notes displayed in `NotesFragment`. |

---

## Project Structure

```text
app/src/main/
├── AndroidManifest.xml
├── java/com/example/jerryali/
│   ├── SplashActivity.java
│   ├── LoginActivity.java
│   ├── RegisterActivity.java
│   ├── ForgotPasswordActivity.java
│   ├── MainActivity.java
│   ├── adapter/
│   │   ├── MainPagerAdapter.java
│   │   └── ToolkitAdapter.java
│   ├── database/
│   │   └── DatabaseHelper.java
│   ├── fragment/
│   │   ├── ToolkitFragment.java
│   │   ├── NotesFragment.java
│   │   └── ProfileFragment.java
│   └── model/
│       └── ToolkitItem.java
└── res/
    ├── drawable/
    │   ├── bg_hero_card.xml
    │   ├── bg_logo_badge.xml
    │   └── bg_splash_gradient.xml
    ├── layout/
    │   ├── activity_splash.xml
    │   ├── activity_login.xml
    │   ├── activity_register.xml
    │   ├── activity_forgot_password.xml
    │   ├── activity_main.xml
    │   ├── nav_header.xml
    │   ├── fragment_toolkit.xml
    │   ├── fragment_notes.xml
    │   ├── fragment_profile.xml
    │   ├── item_toolkit.xml
    │   └── dialog_item_form.xml
    ├── menu/
    │   ├── options_menu.xml
    │   ├── popup_item_menu.xml
    │   └── drawer_menu.xml
    └── values/
        ├── colors.xml
        └── themes.xml
```

---

## Setup & Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/jerryALI-Android.git
   ```
2. Open the project folder in **Android Studio**.
3. Allow Gradle to sync all dependencies (`appcompat`, `material`, `recyclerview`, `viewpager2`, `drawerlayout`, `cardview`).
4. Run the application on an Android Emulator or physical Android device (API 24 or higher).