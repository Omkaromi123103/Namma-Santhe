# Namma-Santhe Ledger 🛒

**Namma-Santhe Ledger** is a modern, offline-first Android application designed to help local market (*Santhe*) vendors and small business owners manage their customer credit and payment records efficiently. Built with the latest Android technologies, it replaces traditional paper-based account books with a secure, digital solution.

---

## 🚀 Features

### 👥 Customer Management
*   **Quick Onboarding:** Easily add customers with their name and phone number.
*   **Search & Filter:** Find customers instantly using the real-time search bar.
*   **Edit Details:** Keep customer information up to date.

### 💰 Digital Ledger (Udari)
*   **Credit/Payment Tracking:** Record "Udari" (Credit) and "Payment" transactions with custom notes.
*   **Real-time Balance:** Automatically calculates the net outstanding balance for every customer.
*   **Detailed History:** View a chronological list of all transactions for specific customers.

### 📊 Business Insights
*   **Home Dashboard:** Get a bird's-eye view of your business with:
    *   **Total Outstanding:** The sum of all dues from all customers.
    *   **Today's Sales:** Track how much business you've done today.
*   **Visual Reports:** Integrated with `MPAndroidChart` for future sales visualization.

### 📢 Smart Reminders
*   **WhatsApp Integration:** Send professional payment reminders directly via WhatsApp.
*   **SMS Reminders:** Quick-launch SMS with pre-filled debt details for customers without internet.

### 🔒 Privacy & Performance
*   **Offline First:** All data is stored locally on your device using Room Database. No internet required for daily operations.
*   **Fast UI:** Built with Jetpack Compose for a smooth and responsive user experience.

---

## 🛠 Tech Stack

*   **Language:** [Kotlin](https://kotlinlang.org/)
*   **UI Framework:** [Jetpack Compose](https://developer.android.com/jetpack/compose) (Material 3)
*   **Database:** [Room Persistence Library](https://developer.android.com/training/data-storage/room)
*   **Architecture:** MVVM (Model-View-ViewModel) with Repository Pattern
*   **Asynchronous Flow:** [Kotlin Coroutines](https://kotlinlang.org/docs/coroutines-overview.html) & [Flow](https://kotlinlang.org/docs/flow.html)
*   **Navigation:** [Compose Navigation](https://developer.android.com/jetpack/compose/navigation)
*   **Graphs:** [MPAndroidChart](https://github.com/PhilJay/MPAndroidChart)

---

## 📁 Project Structure

```text
app/src/main/java/com/example/nammasantheledger/
├── data/              # Room Database, DAOs, and Entities (Customer, Transaction)
├── ui/
│   ├── components/    # Reusable UI widgets (BottomBar, TransactionItems)
│   ├── navigation/    # NavGraph and Screen definitions
│   ├── screens/       # Main UI screens (Home, AddCustomer, CustomerDetail, etc.)
│   └── theme/         # Material 3 Color schemes, Typography, and Themes
└── viewmodel/         # Business logic and UI state management
```

---

## ⚙️ Getting Started

### Prerequisites
*   Android Studio Ladybug (2024.2.1) or newer.
*   Android SDK 35 (Compile SDK).
*   JDK 17 or higher.

### Installation
1.  Clone the repository:
    ```bash
    git clone https://github.com/your-username/Namma-Santhe-Ledger.git
    ```
2.  Open the project in Android Studio.
3.  Wait for Gradle Sync to complete.
4.  Run the app on your physical device or emulator.

---

## 🤝 Contributing
Contributions are welcome! Feel free to open an issue or submit a pull request if you have ideas for new features or bug fixes.

---

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
*Developed with ❤️ for local vendors.*
