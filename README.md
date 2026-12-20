# HabitLog

**HabitLog** is an all-in-one, cloud-synced productivity app designed to help you build lasting routines, manage daily tasks, and capture quick notes—all inside a single, clean interface.

🔗 **Live App:** [pranavreddyr888.github.io/HabitLog](https://pranavreddyr888.github.io/HabitLog/)

---

## ✨ Features

* **Mandatory Authentication:** Secure Sign In and Create Account flow supporting both **Email/Password** and **Google Sign-In**. The dashboard stays locked until authenticated.
* **Daily Habit Tracker:** Add, edit, color-code, and check off habits for any date, with custom categories and optional emojis.
* **Day Rating & Reflection:** Rate your overall day on a 1–10 scale and jot down a quick daily reflection note.
* **Daily To-Do List:** Plan ahead and check off date-specific tasks separate from your recurring habits.
* **Keep-Style Notes:** Capture thoughts, ideas, and reminders with color-coded cards, pinning, and instant search.
* **Visual Analytics:** Track consistency with **Weekly** and **Monthly** Chart.js graphs for both overall day ratings and individual habits.
* **Scorecard & Streaks:** Monitor your total completions, 30-day completion rate, average day rating, current streaks, and best streaks.
* **Dark & Light Mode:** Toggle between themes anytime, with automatic persistence.

---

## ⚙️ How It Works

HabitLog is built as a lightweight, single-page web application (`index.html`) powered by **Firebase**:

1. **Auth Gate:** On load, Firebase Authentication checks the user's session. Unauthenticated users see only the Sign In / Create Account screen.
2. **Real-Time Cloud Sync:** Once signed in, the app opens a live Firestore listener (`onSnapshot`) tied to the user's unique account path:
   ```text
   users/{userId}/habitlog/state
