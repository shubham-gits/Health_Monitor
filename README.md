# 🏥 Health Monitor

A responsive React web app to log daily health metrics, set personal goals and track progress. It runs entirely in the browser: no account or server is needed, and data is saved in Local Storage.

> **Disclaimer:** This app is for personal tracking and learning purposes. It is not a replacement for professional medical advice.

## 📌 Overview

Small daily habits such as walking, sleeping well and drinking enough water are easy to lose track of. Health Monitor brings them into one dashboard where you can enter today's values, compare them with your goals and see a summary of your recent entries.

## ✨ Features

### Dashboard
- Cards for steps, calories, sleep, water and body weight, each with its goal
- Progress bars with percentage for steps, calories, sleep and water
- Achievement badges for the day
- Summary of the last 7 logged days: average steps, average sleep and days tracked

### Update Metrics
- Manual entry for all five metrics
- Quick-action buttons for common values of steps, calories, sleep and water

### Set Goals
- Custom goal for every metric
- Recommended presets for steps, calories, sleep and water
- Current goals summary
- Reset all data, with a confirmation step

### General
- Light and dark theme
- Data, goals and theme persist across browser sessions
- Responsive layout for desktop and mobile screens

## 📊 Metrics and Default Goals

| Metric   | Unit    | Default goal | Badge condition                |
| -------- | ------- | ------------ | ------------------------------ |
| Steps    | steps   | 10,000       | Goal reached                   |
| Calories | cal     | 2,000        | Within 80% to 120% of the goal |
| Sleep    | hours   | 8            | Goal reached                   |
| Water    | glasses | 8            | Goal reached                   |
| Weight   | kg      | 70           | No badge                       |

## 🛠️ Tech Stack

| Area             | Technology                          |
| ---------------- | ----------------------------------- |
| Library          | React.js                            |
| Language         | JavaScript (ES6+)                   |
| State management | React Hooks (`useState`, `useEffect`) |
| Theming          | Context API                         |
| Styling          | CSS3 (Flexbox, Grid, media queries) |
| Storage          | Browser Local Storage               |
| Tooling          | Create React App, Git, GitHub       |

## ⚙️ How It Works

1. `App.js` holds the health data and goals in React state.
2. State is passed to the Dashboard, Update Metrics and Set Goals screens through props.
3. Every change is saved to Local Storage with `useEffect` and `JSON.stringify`.
4. On reload, saved values are read back while the state is initialised.
5. The theme is shared across components with the Context API.

| Local Storage key | Stores                        |
| ----------------- | ----------------------------- |
| `healthData`      | Current values and history    |
| `healthGoals`     | Personal goals                |
| `healthAppTheme`  | Light or dark mode preference |

## 🚀 Getting Started

### Prerequisites
- Node.js and npm
- Git

### Installation

```bash
git clone https://github.com/shubham-gits/Health_Monitor.git
cd Health_Monitor
npm install
npm start
```

The app opens at `http://localhost:3000`.

To create a production build:

```bash
npm run build
```

## 📁 Project Structure

```
Health_Monitor/
├── public/
└── src/
    ├── components/
    │   ├── Dashboard.js       # Cards, progress, badges, summary
    │   ├── MetricInput.js     # Daily value entry
    │   ├── GoalSetting.js     # Goals and data reset
    │   └── ThemeToggle.js     # Light/dark switch
    ├── contexts/
    │   └── ThemeContext.js    # Theme state
    ├── App.js                 # App state, tabs, Local Storage
    ├── App.css
    ├── index.js
    └── index.css
```

## 🔮 Future Improvements

- Reset daily values automatically when a new day starts
- Charts for weekly and monthly trends
- Reminders for water, exercise and sleep
- Backend and user login to sync data across devices

## 👤 Author

**Shubham Yadav**
[GitHub](https://github.com/shubham-gits) · [LinkedIn](https://www.linkedin.com/in/shubhydv/)
