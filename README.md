# Unit Converter - Professional Browser Extension 🚀

![Active Users](https://img.shields.io/badge/Active_Users-100%2B-brightgreen?style=for-the-badge)
![Rating](https://img.shields.io/badge/Rating-5.0-yellow?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Chrome_Web_Store-blue?style=for-the-badge&logo=googlechrome)

**A lightweight, efficient, and user-friendly browser extension designed to simplify daily unit conversions without interrupting the browsing experience.**

Currently actively used by **100+ users** worldwide on the Chrome Web Store.

🔗 **[Download & Install from Chrome Web Store](https://chromewebstore.google.com/detail/unit-converter/ihdialnlpaccblodhmkpandhglahecai)**

---

## 📸 Screenshots

<p align="center">
  <img src="assets/first-pic.png" alt="Main Interface" width="45%">
  <img src="assets/second-pic.png" alt="Context Menu Usage" width="45%">
</p>

---

## ✨ Key Features

This extension was built to solve the friction of switching tabs for simple calculations.

* **⚡ Smart Context Menu:** Select any number on a webpage, right-click, and convert instantly without opening the popup.
* **🌍 Real-Time Currency:** Integrated with **ExchangeRate-API** to provide up-to-date rates for USD, EUR, GBP, and TRY.
* **📏 Comprehensive Units:** Supports Length (km/mi), Weight (kg/lb), Temperature (°C/°F), Volume (L/gal), and Area.
* **🎨 Adaptive Theme:** Features a polished UI with automatic Dark/Light mode persistence.
* **💾 Local History:** Saves the last 5 conversions locally for quick reference.
* **Height Converter:** Special logic to handle "Feet & Inches" input formats seamlessly.

---

## 🛠 Technical Highlights

Developed using **Vanilla JavaScript** (ES6+) to ensure maximum performance and minimal memory footprint (<1MB).

* **Architecture:** Built on **Manifest V3** standards.
* **State Management:** Utilizes `chrome.storage.local` API to persist user preferences and history.
* **Asynchronous Operations:** Implements `async/await` patterns for fetching API data and handling service worker events.
* **Regex Pattern Matching:** The background script uses advanced Regex to intelligently detect units (e.g., "5ft 10in", "20kg") from selected text.

---

## 🔒 Project Status

This is a **closed-source** project. The repository serves as a portfolio showcase.
However, I am happy to provide a **code walkthrough** or answer technical questions regarding the architecture during interviews.

**Developer:** omeerturkoglu 
**Contact:** [www.linkedin.com/in/omeerturkoglu]