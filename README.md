# SMART RESTURANT WAITLIST APP  | Enterprise Hospitality Suite 🏨

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Build](https://img.shields.io/badge/build-passing-brightgreen.svg)

**SmartQueue Pro** is a high-fidelity, intelligent table management and queueing system designed for modern hospitality environments. It bridges the gap between guest arrival and floor optimization using a custom "Best-Fit" seating algorithm and real-time turnover analytics.



---

## 🚀 Core Features

### 1. Intelligent Seating Algorithm (Best-Fit)
The system doesn't just seat the next person in line. It scans the queue to find the **largest party that fits** the specific capacity of an available table, maximizing revenue and preventing "seat wastage" (e.g., seating a party of 2 at a 10-person table).

### 2. Live Floor Intelligence
* **Real-Time Progress Bars:** Visual indicators showing how close a party is to finishing their meal based on a 45-minute average cycle.
* **Turnover Analytics:** "Minutes Left" countdowns for every occupied table.
* **Visual Heatmap:** Subtle pulse animations draw attention to vacant tables immediately.

### 3. Unified Entry Portal
A dual-mode interface allows the same terminal to be used for:
* **Guest Check-in:** Self-service name and party size entry.
* **Admin Terminal:** Secure login for floor managers via credential authentication.

### 4. Real-time System Audit Logs
A dedicated monospaced log feed records every guest entry, table status change, and seating assignment with millisecond-precise timestamps for administrative review.

---

## 🛠️ Technical Stack

* **Frontend:** HTML5, JavaScript (ES6+)
* **Styling:** Tailwind CSS (Enterprise-grade Glassmorphism)
* **Icons/Fonts:** Inter & JetBrains Mono
* **Deployment:** Optimized for static hosting (GitHub Pages, Vercel)

---

## 📂 Project Structure

```text
├── index.html          # Main Application (Logic, UI, Styles)
├── assets/             # Branding and icons (Coming in Phase 2)
└── README.md           # Documentation
