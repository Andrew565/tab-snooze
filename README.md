# Tab Snoozer

Tab Snoozer is a Chrome extension that helps you manage your browser tabs by allowing you to "snooze" them for a set period. Once snoozed, the tab will close and reopen automatically at the specified time.

## Authors

Originally developed by @rustyzone, further tweaks by @Andrew565.

## Features
- Snooze the current tab for 1 hour, until 1 PM (before noon), until tomorrow at 9 AM, in two days at 9 AM, until Saturday at 9 AM, or until Monday at 9 AM.
- Choose a custom date and time or set a recurring snooze for selected days of the week.
- Automatically reopens snoozed tabs at the selected time.
- Provides a fallback mechanism (heartbeat) to ensure tabs reopen even if alarms fail.
## How It Works
1. Open the extension popup by clicking the extension icon.
2. Select one of the context-aware snooze options, choose a custom date and time, or set a recurring snooze.
3. The current tab's URL is saved to Chrome storage and scheduled for reopening using Chrome alarms.
4. At the scheduled time:
   - The tab is reopened automatically.
   - The URL is removed from Chrome storage to maintain a clean state.
5. A fallback mechanism runs every 5 minutes to check for missed or overdue tabs.

### Smart Timing Options

The extension now offers dynamic, context‑aware snooze choices that adapt to the current time of day and day of the week. Each option includes an emoji for quick visual identification.

- **Quick Option** (always available)
  - 🕐 **1 hour** – a simple, fast‑track snooze.

- **Morning‑aware option** (shown before 12 PM)
  - 🌞 **Until 1 PM** – snoozed until early afternoon.

- **Future‑focused options**
  - 🌅 **Until Tomorrow** – wakes the tab up the next morning (9 AM).
  - 2️⃣ **Two Days** – snoozes until the day after tomorrow (9 AM).

- **Weekend planning**
  - 🏖️ **Until Saturday** – snoozes until Saturday morning (9 AM).
  - 💼 **Until Monday** – snoozes until Monday morning (9 AM).

All options are regenerated each minute so they stay current.

### Custom Date & Time

Click "Pick Date & Time" to choose any specific date and time to snooze your tab until.

### Recurring Snooze

The recurring snooze feature lets you automatically reopen tabs on specific days at a set time.

#### Setting up a Recurring Snooze:
1. Click "Set Recurring Snooze"
2. Choose the time you want the tab to reopen
3. Select which days of the week you want it to recur
4. Click "Set Recurring"

#### Managing Recurring Snoozes:
- Recurring tabs are marked with a 🔄 symbol in the snoozed tabs list
- To stop a recurring snooze:
  1. Find the tab in the snoozed list
  2. Click "Remove"
  3. When prompted, choose "Remove all future occurrences" to stop the recurring schedule
  4. Choose "Cancel" to keep the recurring schedule but remove just this instance

## Tips
- The snooze options update every minute to stay context-aware
- You can see all your snoozed tabs in the list below the snooze options
- Hover over a tab title to see the full URL if it's too long to display
- Times are shown in your local timezone

## Technical Details
- Recurring snoozes are stored separately from regular snoozes to maintain the schedule
- The extension uses Chrome's alarm API to ensure reliable tab reopening
- All snoozed tabs and their schedules persist even if you close Chrome

## Permissions Used
### 1. `activeTab`
- Allows the extension to access the URL of the active tab.
- Ensures that the extension only interacts with the tab you choose to snooze.

### 2. `storage`
- Used to store the snoozed tabs' URLs and their snooze schedules.
- Data is stored locally in the browser and is not shared or synced externally.

### 3. `alarms`
- Used to schedule the reopening of snoozed tabs at the selected time.

## Privacy Policy
Your privacy is our priority. This extension:
- **Does not collect or transmit any data**: All information about snoozed tabs is stored locally in your browser.
- **Does not track your browsing activity**: The `activeTab` permission is only used temporarily when you snooze a tab.
- **Does not use external servers**: All operations are performed locally on your device.

## Installation
1. Download or clone the repository.
2. Open Chrome and go to `chrome://extensions/`.
3. Enable **Developer Mode** (toggle in the top-right corner).
4. Click **Load unpacked** and select the folder containing the extension files.

## Usage
1. Click the Tab Snoozer icon in the Chrome toolbar.
2. Select a smart snooze option, choose a custom date and time, or set a recurring snooze.
3. Let Tab Snoozer handle the rest!
