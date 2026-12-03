# 💰 WalletWay – Smart Finance Assistant

An Android personal finance app that helps users track expenses, manage budgets, calculate EMIs and get simple spending insights, with secure login and encrypted local storage.

Built in **Java** with **Android Studio**.

---

## ✨ Features

- **Secure login** – Register and log in with Firebase Authentication, plus optional biometric (fingerprint) login
- **Expense tracking** – Add expenses with category and amount, stored locally with Room (SQLite)
- **Budget manager** – Set budgets per category and get warnings when spending gets close to the limit
- **Smart insights** – Shows the top spending category, unusual spending and saving tips based on your data
- **EMI calculator** – Calculate monthly EMI, total interest and total amount for a loan
- **Product search** – Search products and prices online through a RapidAPI product search API
- **Data security** – AES encryption, SHA-256 hashing and EncryptedSharedPreferences for sensitive data

---

## 🛠️ Tech Stack

| Area | Technology |
|---|---|
| Language | Java |
| UI | XML layouts, Material Components, RecyclerView, CardView |
| Local database | Room (SQLite) with DAO + Repository + LiveData |
| Authentication | Firebase Authentication, AndroidX Biometric |
| Networking | Retrofit, OkHttp, Gson |
| Images | Glide |
| Security | AES, SHA-256, AndroidX Security Crypto |

Min SDK 24 · Target SDK 35

---

## 📂 Project Structure

```
app/src/main/java/com/example/smartfinanceassistant/
├── database/     # Room database and DAOs (Expense, Budget)
├── models/       # Expense and Budget entities
├── repository/   # ExpenseRepository
├── ui/           # Login, Register, Add Expense, Budget, EMI Calculator, Product Search
└── utils/        # InsightsEngine, SecurityManager, BiometricHelper, SessionManager
```

---

## ▶️ How to Run

1. Clone this repository and open it in **Android Studio**.
2. Add your own `google-services.json` from the Firebase console into the `app/` folder.
3. Add your RapidAPI key in `ProductSearchActivity.java`.
4. Sync Gradle and run the app on an emulator or Android device (Android 7.0+).

---

## 👨‍💻 Author

**Tejas Sunil Waske** – MCA, Jain University, Bangalore
