# WALLETWAY – SMART FINANCE ASSISTANT
## Android Personal Finance Application

---

## 1. Project Overview

WalletWay is an Android personal finance application that helps users track daily expenses, manage monthly budgets, calculate loan EMIs, get simple spending insights and search product prices online.

The application uses **Firebase Authentication** for secure login, supports **biometric (fingerprint) login**, and stores expense and budget data locally using the **Room (SQLite)** database. Sensitive data is protected using AES encryption, SHA-256 hashing and encrypted shared preferences.

The repository contains a single Android Studio project:

1. **SmartFinanceAssistant** – Java-based Android application.

---

## 2. Project Features

### A. Application Features

- User Registration
- User Login (Firebase Authentication)
- Biometric (Fingerprint) Login
- Session Management with Auto Timeout (15 minutes)
- Dashboard with Recent Transactions
- Add Expense with Category
- Budget Manager per Category
- Budget Warnings
- Smart Spending Insights
- Top Spending Category Detection
- Saving Tips
- EMI Calculator (Monthly EMI, Total Interest, Total Amount)
- Online Product Search with Prices and Images

### B. Security Features

- Firebase Authentication
- Biometric Authentication (BIOMETRIC_STRONG)
- AES Encryption
- SHA-256 Hashing
- EncryptedSharedPreferences (AndroidX Security Crypto)
- Session Timeout

---

## 3. Technology Stack

### Frontend

- Java
- XML Layouts
- Material Components
- RecyclerView
- CardView
- ConstraintLayout

### Local Database

- Room (SQLite)
- DAO Pattern
- Repository Pattern
- LiveData

### Authentication and Security

- Firebase Authentication
- AndroidX Biometric
- AndroidX Security Crypto

### Networking

- Retrofit
- OkHttp
- Gson
- RapidAPI (Product Search)

### Image Loading

- Glide

### Development Tools

- Android Studio
- Android SDK (Min SDK 24, Target SDK 35)
- Gradle
- Git
- GitHub

---

## 4. Project Architecture

The application follows a layered architecture with the Repository pattern.

```text
                 WALLETWAY APP
                       |
                       v
          UI Layer (Activities + Adapters)
                       |
      +----------------+----------------+
      |                |                |
      v                v                v
 Login / Register   Dashboard      EMI Calculator
 (Firebase Auth +   Add Expense    Product Search
  Biometric)        Budget              |
      |                |                v
      |                v          Retrofit / OkHttp
      |        ExpenseRepository        |
      |                |                v
      |                v          RapidAPI Product
      |          Room Database      Search API
      |          (Expense, Budget)
      |                |
      v                v
 SessionManager    InsightsEngine
 SecurityManager   (Spending Insights,
 (AES, SHA-256,     Budget Warnings,
  Encrypted Prefs)  Saving Tips)
```

---

## 5. Complete Project Structure

Launcher icons, drawables and values folders are not listed.

```text
SmartFinanceAssistant/
│
├── .gitignore
├── build.gradle
├── gradle.properties
├── gradlew
├── gradlew.bat
├── README.md
├── settings.gradle
├── app/
│   ├── .gitignore
│   ├── build.gradle
│   ├── DatabaseLab9.java
│   ├── google-services.json
│   ├── MainApp.class
│   ├── MainApp.java
│   ├── proguard-rules.pro
│   └── src/
│       ├── androidTest/
│       │   └── java/
│       │       └── com/
│       │           └── example/
│       │               └── smartfinanceassistant/
│       │                   └── ExampleInstrumentedTest.java
│       │
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/
│       │   │   └── com/
│       │   │       └── example/
│       │   │           └── smartfinanceassistant/
│       │   │               ├── MainActivity.java
│       │   │               ├── database/
│       │   │               │   ├── AppDatabase.java
│       │   │               │   ├── BudgetDao.java
│       │   │               │   └── ExpenseDao.java
│       │   │               │
│       │   │               ├── models/
│       │   │               │   ├── Budget.java
│       │   │               │   └── Expense.java
│       │   │               │
│       │   │               ├── repository/
│       │   │               │   └── ExpenseRepository.java
│       │   │               │
│       │   │               ├── ui/
│       │   │               │   ├── AddExpenseActivity.java
│       │   │               │   ├── BudgetActivity.java
│       │   │               │   ├── EMICalculatorActivity.java
│       │   │               │   ├── LoginActivity.java
│       │   │               │   ├── ProductAdapter.java
│       │   │               │   ├── ProductSearchActivity.java
│       │   │               │   ├── RegisterActivity.java
│       │   │               │   └── TransactionAdapter.java
│       │   │               │
│       │   │               └── utils/
│       │   │                   ├── BiometricHelper.java
│       │   │                   ├── InsightsEngine.java
│       │   │                   ├── SecurityManager.java
│       │   │                   └── SessionManager.java
│       │   │
│       │   └── res/
│       │       ├── layout/
│       │       │   ├── activity_add_expense.xml
│       │       │   ├── activity_budget.xml
│       │       │   ├── activity_emicalculator_main.xml
│       │       │   ├── activity_login.xml
│       │       │   ├── activity_main.xml
│       │       │   ├── activity_product_search.xml
│       │       │   ├── activity_register.xml
│       │       │   ├── item_product.xml
│       │       │   └── item_transaction.xml
│       │       │
│       │       └── xml/
│       │           ├── backup_rules.xml
│       │           └── data_extraction_rules.xml
│       │
│       └── test/
│           └── java/
│               └── com/
│                   └── example/
│                       └── smartfinanceassistant/
│                           └── ExampleUnitTest.java
│
└── gradle/
    ├── gradle-daemon-jvm.properties
    ├── libs.versions.toml
    └── wrapper/
        └── gradle-wrapper.properties
```

---

## 6. Prerequisites

### Required Software

- Android Studio
- Android SDK (API 24 or higher)
- Java JDK 17
- Git

### Required API Credentials

- Firebase project (`google-services.json`)
- RapidAPI key for the product search API

---

## 7. Setup and Run

### Step 1: Clone the Repository

```bash
git clone https://github.com/twaske2-dotcom/SmartFinanceAssistant.git
```

### Step 2: Open in Android Studio

Open the `SmartFinanceAssistant` folder in Android Studio and let Gradle sync.

### Step 3: Configure Firebase

1. Create a Firebase project.
2. Enable **Email/Password** sign-in in Firebase Authentication.
3. Download `google-services.json` and place it in the `app/` folder.

### Step 4: Configure RapidAPI

Add your RapidAPI key in:

```text
app/src/main/java/com/example/smartfinanceassistant/ui/ProductSearchActivity.java
```

### Step 5: Run the Application

Run the app on an emulator or Android device (Android 7.0 or higher).

### Step 6: Build APK

**Windows:**

```powershell
.\gradlew.bat assembleDebug
```

**Linux/macOS:**

```bash
./gradlew assembleDebug
```

### APK Output

```text
app/build/outputs/apk/debug/app-debug.apk
```

---

## 8. Database

### Database Technology

- Room (SQLite)

### Entity Classes

- Expense
- Budget

### DAO Classes

- ExpenseDao
- BudgetDao

### Database Class

```text
app/src/main/java/com/example/smartfinanceassistant/database/AppDatabase.java
```

---

## 9. Smart Insights Engine

The `InsightsEngine` class analyses the user's expenses and budgets and generates:

- Top spending category
- Alerts when a category is unusually high
- Budget warnings when spending is close to or over the limit
- Saving tips

---

## 10. Authentication and Security

### Authentication Flow

1. User registers with email and password (Firebase).
2. User logs in with email and password, or with fingerprint.
3. Session is stored securely and expires after 15 minutes of inactivity.

### Security Measures

- Firebase Authentication
- Biometric Authentication
- AES Encryption
- SHA-256 Hashing
- EncryptedSharedPreferences
- Session Timeout

### Important

Do not commit API keys or `google-services.json` with real credentials to a public repository.

---

## 11. Future Enhancements

- Income Tracking
- Monthly Reports and Charts
- Export Expenses to PDF / Excel
- Cloud Sync with Firestore
- Bill and EMI Reminders
- Dark Mode
- Multi-Currency Support

---

## 12. Conclusion

WalletWay is a smart personal finance Android application that brings expense tracking, budgeting, EMI calculation, spending insights and product price search into one app.

The project combines Java, Room, Firebase Authentication, biometric login, Retrofit and strong local security to provide a secure and practical finance assistant.

---

## Author

**Tejas Sunil Waske** – MCA, Jain University, Bangalore

---

**END OF README**
