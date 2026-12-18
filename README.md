# 💰 Expense & Budget Tracker (Pakistan)

A **React Native (Expo)** mobile app built for real-world expense management in Pakistan. Track daily spending in PKR, set per-category monthly budgets, get overspend alerts, visualize analytics, and reference common Pakistani market prices with one-tap prefill.

> Built with Expo SDK, React Navigation (Drawer + Stack), AsyncStorage, and `react-native-chart-kit`.

---

## 📱 Screenshots

<img width="720" height="1612" alt="1000133094" src="https://github.com/user-attachments/assets/5c582825-f646-428a-85ec-e759cdfb0a4e" />
<img width="720" height="1612" alt="1000133098" src="https://github.com/user-attachments/assets/ba20168a-f451-4208-b9a8-6aa430ae0cf9" />
<img width="720" height="1612" alt="1000133096" src="https://github.com/user-attachments/assets/64da65bd-edb9-4ed6-8fc5-5ee9755a81c8" />
<img width="720" height="1612" alt="1000133095" src="https://github.com/user-attachments/assets/3a534f82-a225-4fec-856e-010f99da6a96" />
<img width="720" height="1612" alt="1000133099" src="https://github.com/user-attachments/assets/28596b0b-fdd8-4bf0-916c-fa692a9117e7" />
<img width="720" height="1612" alt="1000133097" src="https://github.com/user-attachments/assets/2f8ae627-8e1c-45bc-adcb-fa46859a3b90" />


---

## ✨ Features

### 🏠 Dashboard
- **Hero header** with animated circular budget progress ring (green → amber → red)
- **Today's spending**, **Safe-to-spend per day**, and **Days left in month**
- **🔥 Top spend category** banner for the current month
- **Category chips** with emoji + tinted backgrounds showing monthly totals
- **Recent transactions** list with quick navigation

### 📜 History
- Grouped **by date** (Today / Yesterday / date)
- **Search** by category, note, or amount
- **Category filter pills**
- Running **total** for the filtered set

### 💰 Budgets
- Set **monthly limits per category** (Food, Transport, Shopping, Bills, Rent, Other)
- **Color-coded progress bars**: green (<80%), amber (80–100%), red (>100%)
- **Overspend warnings** and approaching-limit alerts
- Budgets persist locally via AsyncStorage

### 📊 Analytics
- **Pie chart** of spending breakdown by category
- **Bar chart** of totals per category
- All values in **PKR (Rs)**

### 🇵🇰 Pakistan Price Reference
- Curated list of common Pakistani goods and services with approximate 2026 market prices
- **Tap any item** to pre-fill the Add Expense form (amount, category, note)
- Categories: Food, Transport, Rent, Bills
- Examples: Milk (1L) Rs 220, Eggs (12) Rs 320, Petrol (1L) Rs 300, 1BR Rent Rs 36,000, Utilities Rs 28,000

### ➕ Add Expense
- Amount (Rs), optional note, category picker
- **Instant budget check**: alerts if the new expense pushes a category over budget or past 80%
- Works with pre-filled values from the Price Reference screen

### 💾 Local Storage
- All data stored on-device via **AsyncStorage**
- No account, no cloud, no internet required
- Expenses and budgets persist across app restarts

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Expo (React Native) |
| Navigation | `@react-navigation/native`, `@react-navigation/drawer`, `@react-navigation/native-stack` |
| Storage | `@react-native-async-storage/async-storage` |
| Charts | `react-native-chart-kit` + `react-native-svg` |
| Gestures / Animations | `react-native-gesture-handler`, `react-native-reanimated` |
| UI | React Native core components + custom styles |

---

## 📂 Project Structure

ExpenseTracker/
├── App.js # Drawer + Stack navigator root
├── index.js # Expo entry point (gesture-handler import)
├── app.json # Expo config
├── babel.config.js # Babel config (reanimated plugin)
├── package.json
│
├── screens/
│ ├── DashboardScreen.js # Hero ring + stats + recent transactions
│ ├── HomeScreen.js # Filter + pie chart + list
│ ├── HistoryScreen.js # Grouped history + search
│ ├── BudgetsScreen.js # Per-category budgets + progress bars
│ ├── AnalyticsScreen.js # Pie + bar charts
│ ├── PriceReferenceScreen.js # Pakistani price database
│ └── AddExpenseScreen.js # Add expense form + budget alert
│
├── components/
│ ├── CategoryIcon.js # Emoji + color metadata per category
│ ├── CategoryFilter.js # Horizontal filter pills
│ ├── ExpenseItem.js # Transaction row (icon, date, amount)
│ ├── ExpensePieChart.js # Pie chart wrapper
│ ├── BudgetProgress.js # Color-coded budget bar
│ └── ProgressRing.js # Animated SVG circular progress
│
├── storage/
│ └── expenseStorage.js # AsyncStorage load/save for expenses + budgets
│
└── utils/
└── categories.js # Categories, colors, Pakistani price data


---

## 🚀 Getting Started

### Prerequisites
- **Node.js** 18+ and npm
- **Expo Go** app on your Android phone (from Google Play Store)
- Your phone and computer on the **same Wi-Fi network**

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/TahaBinKhalid/ExpenseTracker.git
cd ExpenseTracker

# 2. Install dependencies
npm install

# 3. Start the Expo dev server
npx expo start


Run on Your Phone
Open Expo Go on Android

Tap Scan QR code

Scan the QR code from your terminal

The app bundles and loads on your device

If You Can't Connect
If your Wi-Fi network blocks the connection, use tunnel mode:

bash
npx expo start --tunnel
Then scan the new QR code.

📖 How to Use
1. Add Your First Expense
Tap the + Add button on the Dashboard (or the floating + on Home)

Enter an amount in Rs, optional note, and choose a category

Tap Save Expense

2. Set Monthly Budgets
Open the sidebar → Budgets

Enter a monthly limit for each category (e.g., Food: 15000)

Tap Save next to each category

Progress bars appear showing spent vs limit

3. Track Your Spending
Dashboard: see today's spend, monthly spend, safe-to-spend per day, and the animated budget ring

History: search and filter all past expenses grouped by date

Analytics: view pie and bar charts of spending by category

4. Use the Price Reference
Open the sidebar → Price Reference

Tap any item (e.g., "Milk (1L) Rs 220")

You'll be taken to the Add Expense screen with amount, category, and note pre-filled

Adjust if needed and save

5. Get Budget Alerts
When you save an expense that pushes a category over its budget, an alert appears immediately

You'll also get a warning when you reach 80% of a category's budget

🇵🇰 Pakistan Price Reference (2026 Approx.)
Item	Category	Approx. Price (Rs)
Milk (1L)	Food	220
Eggs (12)	Food	320
Flour (20kg)	Food	2,200
Chicken (1kg)	Food	500
Rice (1kg)	Food	220
Sugar (1kg)	Food	170
Bread (500g)	Food	140
Cheap Meal (1 person)	Food	600
Meal for 2 (mid-range)	Food	4,000
Petrol (1L)	Transport	300
Public Transport (1 trip)	Transport	50
Taxi (starting fare)	Transport	250
1BR Rent (city)	Rent	36,000
Utilities (85m²)	Bills	28,000
Prices are approximate and for reference only. Edit utils/categories.js to update them.

🔒 Data & Privacy
All data is stored locally on your device using AsyncStorage

No data is sent to any server

No account or login required

No internet connection required after the initial app load

Uninstalling the app deletes all stored data

🧪 Available Scripts
bash
npx expo start          # Start dev server (LAN mode)
npx expo start --tunnel # Start dev server via tunnel
npx expo start --clear  # Clear cache and start
🐛 Troubleshooting
Drawer doesn't open
Ensure import 'react-native-gesture-handler'; is at the very top of both index.js and App.js.

Reanimated error
Make sure babel.config.js includes the reanimated plugin:

js
module.exports = function (api) {
  api.cache(true);
  return {
    presets: ['babel-preset-expo'],
    plugins: ['react-native-reanimated/plugin'],
  };
};
Then restart with npx expo start --clear.

Charts not showing
Make sure react-native-svg is installed (it comes with react-native-chart-kit):

bash
npx expo install react-native-svg
App can't connect to Expo Go
Ensure phone and computer are on the same Wi-Fi

Try npx expo start --tunnel

Disable VPN on both devices

"LF will be replaced by CRLF" Git warnings
Run once:

bash
git config --global core.autocrlf true
🗺️ Roadmap
□ CSV export / import of expenses
□ Recurring transaction detection (subscriptions, rent)
□ Savings goals with progress tracking
□ Home screen widget for quick add
□ Monthly comparison (this month vs last month)
□ SQLite migration for large datasets
□ Dark mode
□ Income tracking + net balance
🤝 Contributing
Contributions are welcome. To contribute:

Fork the repository

Create a feature branch: git checkout -b feature/your-feature

Commit your changes: git commit -m "Add your feature"

Push to the branch: git push origin feature/your-feature

Open a Pull Request

📄 License
This project is licensed under the MIT License. See the LICENSE file for details.

👤 Author
Taha Bin Khalid

GitHub: @TahaBinKhalid

🙏 Acknowledgements
Expo for the development platform

React Navigation for navigation

react-native-chart-kit for charts

AsyncStorage for local persistence

Built for Pakistan 🇵🇰 — track in PKR, budget smartly, spend wisely.

text

---

### How to add it and push

In your `ExpenseTracker` folder:

```powershell
# Create README.md (paste the content above into it via VS Code)
# Then commit and push:
git add README.md
git commit -m "Add detailed production-ready README"
git push
