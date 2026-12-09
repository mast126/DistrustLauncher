# Shinri Trial Launcher

An unofficial desktop launcher for the **Distrust Online** community server
(GMod, in the spirit of Danganronpa). It is not affiliated with the project’s development team—
it is an independent initiative by the player community.

## What It Is

A convenient and lightweight alternative to the standard GMod server browser.
The launcher combines server monitoring, Steam integration,
player analytics, and automation of routine tasks.

## Key Features

### 🌐 Servers and Connection
- Lobby list (RU and EU) with real-time status: map, number of players, ping.
- One-click server connection via Steam.
- **Smart Queue:** If a server is full or unavailable (restarting), the launcher
  will put you on hold and automatically connect you as soon as a spot opens up.
- “Recent Servers” tab with a history of your visits.

### 👥 Friends and Steam
- Integration with the Steam Web API.
- Shows which of your friends are currently playing GMod and on which specific server.
- System tray notifications when a friend joins one of the project’s lobbies.
- Built-in search for Steam profiles with detailed statistics (VAC bans,
  hours played in GMod, avatars, etc.).

### 📊 Analytics, Player Database, and History
- **Console parsing:** The launcher reads the game’s `console.log` and automatically
  parses the output of the `status` command.
- An easy-to-read list of players on the server, including avatars, ping, and playtime.
- **Personal Encounter Log:** The launcher remembers who you’ve played with and when.
  You can leave personal notes about players (for example, if someone was a pain).
- **Quick Match History:** The launcher automatically identifies “Quick Match” sessions
  and saves the full list of participants.

### 🕵️ Search by UID (ShinriReviews)
- Built-in search for players by UID or nickname in the `shinrireviews.com` review database.
- Displays the player’s avatar, history of past nicknames, and all reviews about the player,
  with the option to sort them.

### 🔔 Notifications and Updates
- Built-in notification center (bell icon in the header).
- Automatic checking for new launcher versions on GitHub.
- When a new release is available, a notification appears with a button to go
  to the download page.

### 🎨 Interface and System
- Dark interface in the project’s style with a custom window title.
- Minimizes to the system tray (so it doesn’t get in the way while gaming).
- All settings and cache are saved locally in `AppData`.

---

## 🛠 How to Set It Up and Use It

To get the launcher working at full capacity, you need to follow a couple of simple steps.

### 1. “Friends” Tab (Steam API)
To see which server your friends are playing on:
1. Go to **Settings** (the gear icon at the top) and click **“Get Key”**.
2. In the Steam window that opens, create a Dev API key (if you don’t already have one).
   In the “Domain” field, enter any word, such as `localhost`.
3. Copy the key you received and paste it into the launcher settings.
4. In the same window, enter a link to your Steam profile (or your SteamID64).

### 2. The “Console” Tab and the `status` Command
To allow the launcher to see who is on the server with you:
1. In Steam, right-click on Garry’s Mod -> **Properties**.
2. In the **“Launch Options”** field, add the command `-condebug`.
3. Launch the launcher, go to the **“Console”** tab, click **“Browse”**, and
   select the `console.log` file (it’s located in the `garrysmod` folder). Now the launcher
   will monitor the game in real time.

**What is `status`?**
It’s literally a command within the game itself (the console opens with the `~` key).
It returns a list of all players on the server and their SteamIDs.
- You can bind it to a convenient button, or you can just type it manually.
- Type `status`—the launcher instantly updates its list of players.
- It’s recommended to type it at least once at the start of a quick match so you can see who you’re playing with.

### 3. The “Players” and “Game History” tabs
- The **“Players”** tab saves everyone you’ve ever
  encountered on the servers (provided you’ve entered `status`).
- If you tap on a player, a card will open where you can **leave a note**.
  Did someone act toxic, or did they play really well? Write it down. The next time
  you run into them, the launcher will highlight them, and you’ll immediately remember who they are.
- The **“Game History”** tab automatically collects all your
  “Quick Games” sessions. Clicking on a game will show the full list of participants.

### 4. Search by UID
Simply enter a UID (for example, `#3865`) or a player’s nickname in the **“Search by UID”** tab.
The launcher will pull information from the review site: avatar, nickname history, and all
reviews written about them.

---

## Technologies

- **Python 3**
- **PyQt6** (graphical user interface)
- **python-a2s** (Source Engine Query protocol for querying servers)
- **requests** (Steam Web API, checking for updates, and parsing reviews)

Translated with DeepL.com (free version)
