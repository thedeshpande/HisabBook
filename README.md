# HisabBook — Offline Personal Ledger & Splitwise-Style Expense Splitter

**HisabBook** is a **100% offline-first, privacy-focused Progressive Web App (PWA)** designed for managing personal lending/borrowing (Khatabook-style) and splitting group bills (Splitwise-style). It runs directly in your browser on Android, iOS, Windows, and Mac with **no backend server, no subscription, and no mandatory cloud account**.

All your financial data stays locally on your device (`localStorage`) unless you explicitly export a JSON backup or sync it to your own **Google Drive**.

---

## Table of Contents
1. [Key Features](#1-key-features)
2. [Prerequisites & Files Required](#2-prerequisites--files-required)
3. [Deploy on GitHub Pages](#3-deploy-on-github-pages)
4. [Install as an App (Phone & Laptop)](#4-install-as-an-app-phone--laptop)
5. [How to Use: Ledger Tab](#5-how-to-use-ledger-tab)
6. [How to Use: Split & Groups Tab (Splitwise-Style)](#6-how-to-use-split--groups-tab-splitwise-style)
7. [Security: 4-Digit PIN Lock](#7-security-4-digit-pin-lock)
8. [Backups & Google Drive Sync Setup](#8-backups--google-drive-sync-setup)
9. [Important Things to Remember](#9-important-things-to-remember)
10. [Updating Your App & Troubleshooting](#10-updating-your-app--troubleshooting)

---

## 1. Key Features

### Responsive Design (Phone, Tablet & Laptop)
* **Phone:** Full-width mobile view with bottom navigation (`Ledger`, `Split`, `Settings`) and floating `+ Add Person` button.
* **Tablet:** Automatic 2-column contact and settings grids with side-by-side search and filters.
* **Laptop / Desktop:** Dedicated left sidebar navigation and 3-column card layout.

### Personal Ledger (`Ledger` Tab)
* **Dashboard Totals:** Live **To Receive**, **To Pay**, **Net Balance**, and **Overdue** count.
* **Contact-wise Khatabook View:** Track **You Gave ₹** (lent/receivable) and **You Got ₹** (received/borrowed) per person.
* **Phone Contact Picker:** Tap the trailing contact icon inside the **Phone Number** field (Chrome on Android) to auto-fill a person's name and cleaned phone number directly from your phone contacts.
* **Due Dates & Overdue Alerts:** Automatic overdue badges and sorting (overdue contacts appear at the top).
* **Local Edit History:** Editing a transaction logs a timestamped history note (e.g., amount changed from `₹500` to `₹600`).
* **One-Tap SMS & WhatsApp Reminders:** Launch pre-filled reminders using customizable *Pending*, *Overdue*, and *Settled* message templates.

### Group Expense Splitter (`Split` Tab)
* **Create Groups:** Add trip, flat, or dinner groups with a quick **"+ Pick from Ledger"** shortcut.
* **Equal & Exact Splits:** Split equally (with checkboxes to exclude anyone) or enter **Exact ₹ Amounts** with live sum validation.
* **Simplify Debts (Minimum Transfers):** Automatically calculates the fewest possible UPI transfers to settle the entire group to `₹0`.
* **Settlement Checkboxes:** Strike off individual transfers as they get paid.
* **Chat Copy-Paste & WhatsApp Share:** Generate a clean, formatted summary (short or full itemized list) ready to paste into any chat app.
* **Save / Print PDF:** Built-in clean A4 print layout (`@media print`) with *Who Paid What*, *Final Settlement*, and *Itemized Expenses* — zero external PDF libraries required.
* **One-Tap Sync to Ledger:** Push your personal pending settlements from a finalized group straight into your main **Ledger** tab.

### Security & Backups (`Settings` Tab)
* **4-Digit PIN App Lock:** Local privacy lock with numeric keypad and instant *Lock Now* button.
* **Offline Local Backup:** One-click **Export JSON** and **Import JSON**.
* **Google Drive Backup & Restore:** Saves versioned backups into a dedicated **`HisabBook Backups`** folder with automatic daily versioning (`hisab_YYYY-MM-DD_v1.json`, `v2`, `v3`, etc.). Includes contacts, split groups, and message templates.

---

## 2. Prerequisites & Files Required

### Prerequisites
* A free **GitHub account** (to host via GitHub Pages over HTTPS).
* A modern browser (**Google Chrome** or **Microsoft Edge** recommended).
* *(Optional)* A **Google Cloud Console** project (free) if you want **Google Drive Backup & Restore**.

### Required Files (Keep All in the Root Folder)
Upload these 4 files to the **root** of your `HisabBook` GitHub repository:

| File | Purpose |
| :--- | :--- |
| `index.html` | The complete application (HTML, Tailwind CSS, and JS in one file). |
| `manifest.json` | App name, theme color, and icon configuration for PWA installation. |
| `sw.js` | Service Worker for offline caching and fast loading. |
| `icon.jpg` | Your app icon image. *(Ensure `icon.jpg` / `image/jpeg` matches in `index.html`, `manifest.json`, and `sw.js`.)* |

---

## 3. Deploy on GitHub Pages

1. Create a GitHub repository named **`HisabBook`** (or any name you prefer).
2. Upload `index.html`, `manifest.json`, `sw.js`, and `icon.jpg` to the **root** folder.
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Branch**, select **`main`** and folder **`/ (root)`**.
5. Click **Save** and wait ~1–2 minutes until the deployment turns green.
6. Your live app URL will be:
   ```text
   https://<your-username>.github.io/HisabBook/
   ```

---

## 4. Install as an App (Phone & Laptop)

### Android (Chrome)
1. Open your GitHub Pages URL in **Google Chrome**.
2. Tap the **⋮ (three dots)** menu → **Add to Home screen → Install**.
3. The app opens full-screen from your home screen and works completely offline.

### Windows 11 / Mac (Chrome or Edge)
1. Open your GitHub Pages URL in **Chrome** or **Edge**.
2. Click the **Install icon** on the right side of the address bar (or **⋮ → Save and share → Install**).

---

## 5. How to Use: Ledger Tab

1. **Add a Person:** Tap **`+ Add Person`**, type their name and phone number — or tap the **contact icon** inside the Phone Number box on Android Chrome to pick from your phone contacts.
2. **Add an Entry:** Tap a contact card to open their ledger:
   * **`YOU GAVE ₹`** — Money you lent them (**To Receive**).
   * **`YOU GOT ₹`** — Money they returned or you borrowed (**To Pay**).
3. **Edit / View History:** Tap any transaction row to edit, delete, or check its local edit history.
4. **Send Reminders:** Tap **SMS** or **WhatsApp** to open a pre-filled message with the exact pending balance and due date.
5. **Filter & Search:** Use the search bar and chips (`All`, `To Receive`, `To Pay`, `Overdue`, `Settled`) to find anyone quickly.

---

## 6. How to Use: Split & Groups Tab (Splitwise-Style)

### Step-by-Step Example
1. Go to the **Split** tab → tap **`+ New Group`**.
2. Enter a **Group Name** (e.g., `Coorg Trip`) and **Members** separated by commas:
   ```text
   Prajwal, Rahul, Priya
   ```
   > **Important:** Put **your own name first** in the member list so *Sync to Ledger* knows which share belongs to you.
3. Tap **`+ Add Expense`** and add each bill (choose **Equal Split** or **Exact ₹ Amounts**).
4. Review **Final Settlement (Simplified)** — HisabBook automatically shows the minimum transfers needed. Check off any transfer once paid.
5. Tap **Share / PDF** to:
   * Toggle **Include full itemized expense list** on/off.
   * **Copy for Chat** (formatted for WhatsApp/Telegram/SMS).
   * Send directly via **WhatsApp**.
   * Tap **Save / Print PDF** for a clean A4 summary.
6. *(Optional)* When a group is finalized, tap **Sync to Ledger** **once** to push your personal pending settlements directly into the main **Ledger** tab.

---

## 7. Security: 4-Digit PIN Lock

1. Go to **Settings → App PIN Lock**.
2. Toggle it **ON** and enter a **4-digit PIN**.
3. Tap **Lock Now** (or the lock icon in the header/sidebar) whenever you want to lock the screen.
4. The PIN is stored **locally on your device** — if you clear browser site data, the PIN is reset along with local storage.

---

## 8. Backups & Google Drive Sync Setup

### Option A: Offline Local Backup (No Setup)
* **Export JSON:** Downloads `hisabbook_backup_YYYY-MM-DD.json`.
* **Import JSON:** Restores your contacts from a saved `.json` file.

### Option B: Google Drive Backup (2-Minute Setup)
Backups are stored inside your **`HisabBook Backups`** folder on Google Drive as **`hisab_YYYY-MM-DD_v1.json`**. Backing up multiple times on the same day automatically bumps the version (`v2`, `v3`, etc.).

1. Open [**Google Cloud Console**](https://console.cloud.google.com/) and create a project.
2. Go to **APIs & Services → Library** → search for **Google Drive API** → click **Enable**.
3. Go to **OAuth consent screen** → choose **External** → set status to **Testing** → add your Gmail address under **Test users** → **Save**.
4. Go to **APIs & Services → Credentials → Create Credentials → OAuth client ID → Web application**.
5. Under **Authorized JavaScript origins**, add your base origin **only** (no trailing slash, no repo path):
   ```text
   https://<your-username>.github.io
   ```
6. Under **Authorized redirect URIs**, add your full app URL:
   ```text
   https://<your-username>.github.io/HisabBook/
   ```
7. Copy the generated **Client ID** (`...apps.googleusercontent.com`) and paste it into **Settings → Google Drive Backup** in HisabBook.

> **What is "Your Gmail (for reference)"?**
> It is just an optional note to remind yourself which Google account owns the backup. The actual account used is whichever one you select in the Google sign-in popup.

> **Privacy Scope:** HisabBook uses `https://www.googleapis.com/auth/drive.file`, meaning it can only access the backup folder and files it creates — never the rest of your Google Drive.

---

## 9. Important Things to Remember

* **Device-Local Storage:** Data saved on your phone stays on your phone; data on your laptop stays on your laptop. Use **Google Drive Backup/Restore** or **Export/Import JSON** to move data between devices.
* **Always Put Your Name First in Split Groups:** `Sync to Ledger` checks `members[0]` to identify which transfers involve you.
* **Tap "Sync to Ledger" Only Once:** Tapping it twice for the same group will add duplicate settlement entries into your Ledger.
* **Phone Contact Picker Compatibility:** The inline contact icon inside the Phone Number field uses the browser **Contact Picker API**, which works on **Chrome for Android over HTTPS** (like GitHub Pages). On desktop browsers, type the number manually.
* **Reuse One Client ID Across Apps:** If you also use **MyMoney** on the same GitHub Pages origin, you can paste the **same working Client ID** into both apps — each app saves neatly into its own separate Drive folder.

---

## 10. Updating Your App & Troubleshooting

### Code changes aren't showing up after pushing to GitHub
The Service Worker (`sw.js`) caches your old `index.html` for offline speed:
1. Bump `CACHE_NAME` in **`sw.js`** (e.g., `'hisabbook-v7'` → `'hisabbook-v8'`).
2. Wait ~1 minute for GitHub Pages to finish deploying.
3. **On Laptop (Chrome):** Press **`Ctrl + Shift + R`**. If needed, open **`F12` → Application → Service Workers → Unregister**, then refresh.
4. **On Phone:** Close the app completely from recent apps and reopen it **twice**.

### Google Drive Backup Troubleshooting
* **`Error 403: access_denied`:** Add your Gmail address under **OAuth consent screen → Test users** in Google Cloud Console.
* **`origin_mismatch` / `redirect_uri_mismatch`:** Verify **Authorized JavaScript origins** is `https://<your-username>.github.io` (no trailing slash) and **Authorized redirect URIs** matches the exact case-sensitive URL in your address bar.
* **Popup doesn't appear:** Make sure you have an active internet connection and aren't blocking popups for your GitHub Pages site.

---

**License / Usage:** Free for personal use. Keep your backups safe!
