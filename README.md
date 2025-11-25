# Civil‑Suraj Resource Manager – Quick Start Guide

## 📦 What you have
- A zip file `Civil‑Suraj‑App.zip` containing the entire app.
- Inside the zip is the folder `civil-eng-resource-app` with all source files.

## 🛠️ How to get the app running on Windows

### 1️⃣ Extract the zip
1. Open **File Explorer** and navigate to:
   ```
   C:\Users\SURAJ\.gemini\antigravity\scratch\civil-eng-resource-app
   ```
2. Double‑click `Civil‑Suraj‑App.zip`.
3. Click **Extract all…** (top‑right of the window).
4. Choose a destination folder (e.g., `C:\Users\SURAJ\Desktop\Civil‑Suraj‑App`).
5. Click **Extract**.

### 2️⃣ Open the app in a browser
1. Open the folder you just extracted.
2. Locate `index.html`.
3. **Double‑click** it – it will open in your default web browser.
4. You should see the dashboard with the sidebar, Pomodoro timer, Exams view, etc.

### 3️⃣ (Optional) Install as a Progressive Web App (PWA)
- In **Chrome** or **Edge**, look for the **install icon** (a “+” inside a circle) in the address bar.
- Click it → **Install**. The app will launch in its own window and you can pin it to the task‑bar or start menu.

### 4️⃣ (Optional) Run a tiny local server (helps with some browsers that block `file://` requests)
1. Open **Command Prompt** (Windows + R, type `cmd`, press Enter).
2. Navigate to the extracted folder:
   ```
   cd C:\Users\SURAJ\Desktop\Civil‑Suraj‑App
   ```
3. If you have **Python** installed, run:
   ```
   python -m http.server 8000
   ```
4. Open a browser and go to `http://localhost:8000`. The app works exactly the same.

### 5️⃣ (Optional) One‑click launcher
A small batch file `run_app.bat` is included. Double‑click it to automatically open the app in your default browser.

---

## 🙋‍♂️ Need more help?
- **Still stuck?** Let me know which step is confusing and I’ll walk you through it.
- **Want to share the app?** Send the zip file to anyone; they just repeat steps 1‑2.

Enjoy studying with your new Civil‑Suraj Resource Manager! 🎉
