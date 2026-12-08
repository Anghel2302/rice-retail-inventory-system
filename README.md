# 🌾 Rice Retail (Bigasan) Sales and Inventory System (Android, offline) — Free Capstone / Thesis Reference

A complete, working **Rice Retail (Bigasan) Sales and Inventory app** for Android: sell by kilo, by peso amount or by sack, automatic change, stock in kilos and sacks, deliveries with cost per sack, spillage and count adjustments, and sales, kilos, profit and loss reports.
Comes with a **Chapter 1–5 documentation template**, ERD, DFD, flowchart, and user manual.
Free to use as a **reference or starting point** for your capstone or thesis project.

<p align="center">
  <img src="docs/demo.gif" alt="Bigasan Rice Retail demo" width="300">
</p>

## ⬇️ Download

- **Install on a phone:** get the latest `BigasanRiceRetail.apk` from [Releases](../../releases/latest) and tap it on an Android phone (Android 5.0+). Allow "Install unknown apps" if asked.
- **Code and documents:** click the green **Code** button → **Download ZIP**, then extract it.

Open the app, tap the ⚙️ gear icon → **Load sample data** to see it with realistic records.

## ✨ Features

| Module | What it does |
|---|---|
| Home Dashboard | The dashboard shows kilos sold, sales and profit today, varieties that are low or out of stock, and the total rice on hand and its value. |
| Sell Screen | Each variety appears as a tile with its price per kilo and the kilos left. |
| Selling by Kilo | The cashier enters kilos or taps a quick amount from ¼ kg to 25 kg; the app shows the price. |
| Selling by Peso Amount | For a customer who asks for "₱100 worth", the app computes the kilos to weigh. |
| Checkout | The cart lists each line in kilos or sacks; the app computes the change from the cash received. |
| Stock | Each variety shows its stock in kilos and in sacks plus loose kilos, with Low stock and Out of stock tags. |
| Variety Details | Each variety shows prices, cost and profit per kilo and per sack, kilos sold in 30 days, and every delivery, sale, loss and count. |
| Reports | Reports show sales, gross profit, kilos sold, transactions, delivery cost and losses for the chosen period, by variety, daily, stock levels, deliveries and losses, with CSV export. |
| ⚙️ Settings | Business name, backup and restore (share to Messenger or Gmail), sample data for your demo |

Works **fully offline**: every record is saved on the phone. No account, no internet, no server to set up for your defense.

## 📱 Screenshots

<p>
  <img src="screenshots/01-home.png" width="180">
  <img src="screenshots/02-sell.png" width="180">
  <img src="screenshots/03-add-by-kilo.png" width="180">
  <img src="screenshots/04-add-by-peso.png" width="180">
  <img src="screenshots/05-checkout.png" width="180">
  <img src="screenshots/06-receipt.png" width="180">
  <img src="screenshots/07-stock.png" width="180">
  <img src="screenshots/08-rice-detail.png" width="180">
</p>

## 🛠️ How it is built

| Part | File |
|---|---|
| The whole app (screens, logic, reports) | `app/src/main/assets/index.html` (HTML, CSS, JavaScript) |
| Android shell (WebView, share, back button) | `app/src/main/java/ph/freethesis/bigasan/MainActivity.java` |
| Automatic APK build | `.github/workflows/build-apk.yml` (GitHub Actions) |
| Automated tests | `tests/test_app.py` and `tests/flows.py` (Playwright) |

**Try it on a computer:** open `app/src/main/assets/index.html` in Chrome, press F12, then turn on the device toolbar to see it as a phone.

**Build the APK yourself:** fork the repo; every push to `main` builds the APK in the **Actions** tab and publishes it under **Releases**. Or open the folder in Android Studio and press Run.

## 📁 What's inside

```
app/                     Android project (the app is app/src/main/assets/index.html)
documentation/
  Chapter-1-to-5-Template.docx / .pdf   Editable thesis template with guide notes
  User-Manual.docx / .pdf               Step-by-step user manual
  diagrams/                             ERD, Context Diagram, DFD Level 1, System Flowchart
screenshots/             Screens of every main part
tests/                   Automated tests
```

## 📝 About the documentation template

The template already contains the system-specific parts (objectives, scope, ERD, DFD, flowchart, data dictionary, tools, test cases). Parts that **must be your own** are marked with yellow **GUIDE** boxes:

- Background of the study → interview **your** target bigasan (rice store)
- Chapter 2 (Related Literature and Studies) → write from **real sources you actually read**
- Evaluation results → use **your own** survey data

## ⚠️ Please use this responsibly

This project is meant to help you **learn and build faster**, not to be submitted as-is. Your panel will ask you to explain the code, so study how it works:

- Understand every module before your defense (start with the `F` form handlers in `index.html`, where every record is checked and saved)
- Customize it for your target bigasan (rice store) and add your own features (price history, supplier management, utang for regular customers, a digital weighing scale…)
- Follow your school's rules on using reference code

## 🧰 Built with

HTML5 · CSS3 · Vanilla JavaScript · Android WebView (Java) · localStorage · GitHub Actions

## 📜 License

MIT, free for personal and educational use. See [LICENSE](LICENSE).

---

⭐ If this helped you, give the repo a star and follow the channel for the next free thesis system!
