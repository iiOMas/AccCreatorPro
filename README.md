# ACC Creator Pro ⚡

**ACC Creator Pro** is a powerful automated account generation tool that creates gaming accounts for **Marvel Rivals** and **Overwatch 2** fully automatically — including email verification, Steam/Battle.net signup, and nickname setup — all from a single clean interface.

---

## What Does It Do?

The program automates the entire account creation process from start to finish:

1. **Generates a temporary email** (via Inbox.lv or Yopmail)
2. **Fills out the signup form** on Steam or Battle.net automatically
3. **Handles email verification** by reading the verification link from the inbox
4. **Completes the game account setup** and saves all credentials to a file

All accounts are saved as text files with the full credentials (email, password, username, etc.) ready to use.

---

## Supported Modes

| Mode | Game | Email Service | Description |
|---|---|---|---|
| 🟡 **Marvel Rivals** | Marvel Rivals | Inbox.lv | Full auto — Steam account + Marvel Rivals signup |
| 🟠 **Overwatch 2 (Yopmail)** | Overwatch 2 | Yopmail | Full auto — Battle.net account + OW2 |
| 🔵 **Overwatch 2 (Inbox)** | Overwatch 2 | Inbox.lv | Full auto — Battle.net account + OW2 |
| 🟢 **Inbox Creator** | — | Inbox.lv | Creates Inbox.lv email accounts only |

---

## How to Use

### Step 1 — Launch the App
Double-click **`AccCreatorPro.exe`** to open the program.

> **First Launch Only:** The program will automatically download the browser it needs (Chromium). This happens once and may take a few minutes depending on your internet speed. A progress bar will show the download status.

After the browser is downloaded, you can optionally:
- ✅ Create a **Desktop Shortcut**
- ✅ Create a **Start Menu Shortcut**
- ☐ Run automatically on **Windows Startup**

Click **"Finish & Launch App"** to open the main dashboard.

---

### Step 2 — Select a Game Mode
From the home screen, click on one of the four game cards:

- **MARVEL RIVALS** — creates a full Steam + Marvel Rivals account
- **OVERWATCH 2 (With Yopmail)** — creates a Battle.net + OW2 account using Yopmail
- **OVERWATCH 2 (With Inbox)** — same as above but uses Inbox.lv
- **INBOX CREATOR** — creates Inbox.lv email accounts only

---

### Step 3 — Configure & Run

Once you select a mode, you'll see the control screen:

| Setting | Description |
|---|---|
| **Region** | Choose the country/region for the account (affects Steam pricing region or Battle.net region) |
| **Batch Count** | How many accounts to create in one run (e.g. enter `5` to create 5 accounts automatically) |
| **Run Button** | Starts the automation |
| **Stop Button** | Stops the current run |

The **Live Log** panel shows real-time status — what the bot is doing at every step.

---

### Step 4 — Collect Your Accounts

After each successful account, a file is saved automatically containing all the credentials:

```
Inbox Email    : example@inbox.lv
Inbox Password : xxxxxxxx
Steam Login    : example@inbox.lv
Steam Password : xxxxxxxx
Marvel Rivals Nickname : CoolNickname123
Marvel Rivals Rank     : Bronze
```

You can view and manage all created accounts from the **📋 Accounts** tab in the sidebar.

---

## Accounts Tab

The **Accounts** screen shows all created accounts in a sortable list with:
- Account number
- Email address
- Steam/Battle.net login
- Nickname & rank (Marvel Rivals)
- Quick-copy buttons for credentials

The badge on the sidebar shows the **total number of accounts** created so far.

---

## Settings

The **⚙️ Settings** tab lets you configure:

| Option | Description |
|---|---|
| **Accounts Output Folder** | Where account text files are saved (default: inside the app data folder) |
| **Gemini API Key** | Optional — used for AI-assisted captcha solving |
| **Browser Timeout** | How long to wait for pages to load before retrying |

---

## Tips & Notes

- 🔁 **Batch Mode**: Set the count to any number to run multiple accounts automatically in sequence. The bot handles everything — no need to watch it.
- 🌍 **Region Selection**: For Marvel Rivals, select a region with a favorable Steam pricing (e.g. some regions have lower prices or different availability).
- 📁 **Account Files**: All account files are stored safely and never deleted automatically. You can change the output folder in Settings.
- 🛡️ **Stealth Mode**: The browser runs in stealth mode to avoid detection. Do not interact with the browser window while the bot is running.
- ⚠️ **Captcha**: If a captcha appears that the bot cannot solve automatically, it will pause and wait for you to solve it manually, then continue.

---

## System Requirements

- **OS**: Windows 10 or Windows 11 (64-bit)
- **RAM**: 4 GB minimum (8 GB recommended for batch runs)
- **Internet**: Stable connection required
- **Storage**: ~300 MB free space (for the browser binaries on first run)

---

## Where Are My Files Stored?

| Item | Location |
|---|---|
| App settings & browser | `%LOCALAPPDATA%\AccCreatorPro\` |
| Account output files | `%LOCALAPPDATA%\AccCreatorPro\data\accounts\` (default, changeable in Settings) |
| Logs | `%LOCALAPPDATA%\AccCreatorPro\logs\` |

The folder containing the `.exe` file stays clean — all data goes to AppData.

---

## Frequently Asked Questions

**Q: The browser window opens and then closes — is that normal?**
A: Yes. The automation controls a hidden browser. You may briefly see windows appear and close — this is expected.

**Q: Can I change where accounts are saved?**
A: Yes. Go to **Settings** and update the "Accounts Output Folder" to any folder you want.

**Q: The bot got stuck — what do I do?**
A: Click the **Stop** button, then try again. If the issue persists, check your internet connection.

**Q: Does it work behind a VPN?**
A: Yes, but make sure the VPN country matches the region you selected in the app.

**Q: How many accounts can I create at once?**
A: There's no hard limit. For best results, keep batch runs under 20 at a time and let each run complete before starting another.
