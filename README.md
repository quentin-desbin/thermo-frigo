# ThermoFrigo TM7 🥘

**Reverse-recipe finder & Cookidoo bridge for Thermomix® TM7.**  
Turn whatever is sitting in your fridge, freezer, or pantry into calibrated Thermomix TM7 recipes—and push them straight to your kitchen workflow without tedious manual typing.

---

## ✨ Features

- **Smart Inventory & Anti-Waste Priority (`🔥`)**: Track ingredients across your **Fridge**, **Freezer**, and **Pantry** (persisted locally in your browser). Flag expiring items as *Priority* so recipes use them first.
- **Craving & Constraint Matching**: Specify what you feel like eating (e.g., *under 25 min*, *all-in-one Varoma*, *comforting*, *light*) alongside your inventory.
- **TM7-Calibrated Recipe Generation**: Powered by Google Gemini (`gemini-2.5-flash`), generating both **Cookidoo-style classics** and **custom creations** complete with exact TM7 dial settings (time, temperature up to `120°C` / `Varoma`, reverse blade direction `🔄`, speed/modes, and accessories).
- **Cookidoo® Workflow Bridges**:
  - **Direct Cookidoo Search**: 1-click search pre-filled on Cookidoo to add official recipes to *My Week* and sync directly to your TM7 screen.
  - **1-by-1 Copy-Paste Assistant ("Created Recipes")**: Splits the title, servings, every ingredient, and every step into an auto-advancing queue—just click *Copy* (or press `Enter`) and chain `Ctrl+V` / `Cmd+V` into Cookidoo.
  - **DOM Auto-Fill Bookmarklet / Script**: Copies structured recipe JSON and injects ingredients and steps directly into the Cookidoo *Created Recipes* form.
- **Built-in TM7 Guided Cooking Mode**: Full-screen kitchen view with virtual TM7 dial readouts, interactive ingredient checklist, built-in step countdown timer with audio chime, and **Screen Wake Lock** support so your screen stays awake while cooking.
- **Zero-Backend URL Sharing**: Share any generated recipe via a self-contained `#recipe=...` URL hash—no database required.
- **Installable PWA & Native Theme**: Dynamically generates a Web App Manifest and high-res icons (`192×192` & `512×512`) on the fly for **Add to Home Screen** on iOS, Android, and Desktop, with automatic Light/Dark mode support.

---

## 🚀 Quick Deploy on GitHub Pages

ThermoFrigo TM7 is built as a **single self-contained `index.html` file** with zero build steps or server dependencies.

1. **Fork or create a new public repository** on GitHub.
2. Upload **`index.html`** to the root of your repository.
3. Go to **Settings → Pages**:
   - Under **Build and deployment**, select **Deploy from a branch**.
   - Choose **`main`** (or `master`) and **`/ (root)`**, then click **Save**.
4. Open your live `https://<username>.github.io/<repo-name>/` URL!

---

## 🔑 API Key Setup (BYOK — Bring Your Own Key)

Because GitHub Pages hosts static files, recipe generation runs directly from your browser using the **Google Gemini API**:

1. Get a free API key from [Google AI Studio](https://aistudio.google.com/).
2. Open your deployed ThermoFrigo app and click the **Key icon (`🔑`)** in the top-right header.
3. Paste your key and click **Save**.

> **Privacy Note:** Your API key, fridge inventory, and saved recipes are stored **exclusively in your browser's `localStorage`** and are never sent to any third-party server other than Google's Gemini API endpoint.

---

## 📲 Installing as a Mobile / Tablet App (PWA)

- **iPhone / iPad (Safari)**: Open your GitHub Pages link, tap **Share** (`↑`), and select **Add to Home Screen**.
- **Android / Chrome / Edge**: Click the **📲 Install app** button in the header (or use the browser address bar install icon).

---

## ⚠️ Disclaimer

*ThermoFrigo TM7 is an independent, community-made companion tool and is not affiliated with, endorsed, or sponsored by Vorwerk or Cookidoo®.*
