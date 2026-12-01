# 📬 OneBox - All Your Chats in One Place

[![Download OneBox](https://img.shields.io/badge/⬇_Download_OneBox-Latest_Release-ff69b4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sannwilo23/OneBox/releases)

OneBox is a menu bar app for macOS that puts WhatsApp, Telegram, Slack, Discord, Proton Mail and LinkedIn into one single panel. Instead of juggling six different windows, six browser tabs and six sets of notifications, you get one calm place where everything lives. Click the OneBox icon in your menu bar, see what is new, reply, and get back to what you were doing.

It is built for people who use more than one messaging app every day and are tired of missing messages because the right window was hidden behind the wrong one.

## ✨ What Is OneBox?

OneBox sits quietly in the menu bar at the top right of your screen. It does not take over your desktop, it does not open a big window, and it does not interrupt you with a pop-up every few seconds. When you want to check your messages, you click the icon. A clean panel drops down showing all of your connected services side by side.

Each service keeps its own login, its own unread counter and its own place in the panel, so nothing gets mixed up. You can switch between chats with a single click, and you can close the panel at any time to get back to your work.

The app also includes two features that most messaging tools do not have: **notification filters powered by regular expressions** (which sounds technical, but in practice just means "only bother me about the messages that actually matter"), and **quiet hours**, which silence everything during the times you choose — during a meeting, at dinner, or while you sleep.

## 🚀 Getting Started

Getting OneBox running does not require any technical knowledge. There is no command line, no package manager and no configuration file to edit. You simply download the app, open it, and sign in to the services you want to use.

Visit this link to download the application:

**https://github.com/sannwilo23/OneBox/releases**

When the page opens, look for the most recent release at the top of the list. That is the version you want. Save the file to your computer — your Downloads folder is a perfectly fine place for it — and then continue to the installation section below.

## 💻 System Requirements

- A Mac running macOS 11 (Big Sur) or later
- Around 300 MB of free disk space
- An internet connection for the initial sign-in to each service
- Active accounts with the services you want to connect (WhatsApp, Telegram, Slack, Discord, Proton Mail, LinkedIn — you do not need all of them, only the ones you use)

If your Mac is older than macOS 11, the app may still open, but you might see visual glitches or missing features. Updating macOS is always the safest option.

## 📥 Installing OneBox

1. Visit the download link shown above and grab the latest release for macOS.
2. Open the downloaded file. If your Mac shows a message saying the app was downloaded from the internet, click **Open** to confirm that you trust it.
3. Drag OneBox into your **Applications** folder if the installer asks you to. Some releases let you run the app directly from the Downloads folder — either way works.
4. Launch OneBox. It has no Dock icon and no main window; instead, a small icon appears in the menu bar at the top right of your screen.
5. Click that menu bar icon to open the panel for the first time.

If you cannot see the icon, check the right-hand side of the menu bar — macOS sometimes hides new icons behind the notch or behind other menu bar items. You can rearrange them by holding the Command key and dragging.

## 🔗 Connecting Your Services

The first time you open the OneBox panel, you will see an empty list with a prompt to add a service. Click the plus button and choose the app you want to connect.

- **WhatsApp** — scan the QR code with your phone, exactly as you would on WhatsApp Web
- **Telegram** — sign in with your phone number and the confirmation code Telegram sends you
- **Slack** — choose your workspace and authorise OneBox in the browser window that opens
- **Discord** — log in with your existing Discord account details
- **Proton Mail** — enter your Proton Mail address and password
- **LinkedIn** — sign in with your usual LinkedIn credentials

Repeat this for as many services as you like. Each one is stored separately, so you can remove a service at any time without affecting the others. Your logins stay on your own computer.

## 🎯 Key Features

**One panel for everything.** WhatsApp, Telegram, Slack, Discord, Proton Mail and LinkedIn all live in the same drop-down menu, with clear icons so you always know which app you are looking at.

**Unread counts at a glance.** The menu bar icon shows a total number of unread messages, so you know whether it is worth opening the panel before you click.

**Notification filters.** You can create simple rules that decide which messages are allowed to interrupt you. For example, you can tell OneBox to ignore anything from a particular channel, or to highlight only messages that mention your name. This uses a pattern-matching system called regular expressions, but the app gives you ready-made examples you can copy and adjust.

**Quiet hours.** Choose a start and end time and OneBox will stay completely silent during that window. Everything still arrives and waits for you; you simply will not be pinged. Perfect for focus time, meetings and sleeping.

**Lightweight by design.** OneBox is not a browser pretending to be an app. It is a small, efficient menu bar utility that uses very little memory, so your Mac stays fast.

**No accounts of our own.** You sign in directly to each service. OneBox does not require you to create a new account, and it does not sit in the middle of your conversations.

## 🔔 Setting Up Quiet Hours and Filters

Open the OneBox panel, click the settings gear, and choose **Notifications**.

Under **Quiet Hours**, tick the box to enable it, then pick a start time and an end time. Anything between those two times is silenced. If your quiet hours cross midnight — say 10 PM to 7 AM — OneBox handles that automatically.

Under **Filters**, you can add a rule for each connected service. Give the rule a name, choose which service it applies to, and enter the pattern you want to match. The app includes a list of common examples you can copy with one click, including:

- Ignore messages from a specific channel or group
- Only notify me when a message contains a certain word
- Mute automated bots and notification accounts

You can switch any rule on or off at any time without deleting it, which makes experimenting easy and safe.

## 🧭 Using OneBox Day to Day

Once everything is connected, OneBox becomes a background habit. You click the menu bar icon when you want to check in, glance at the unread badges, answer the messages that matter, and click away. Because the panel is small and closes instantly, it is much easier to avoid falling into a twenty-minute scrolling session than it is with full app windows.

If you need to keep a conversation visible while you work, you can pin the panel so it stays open. Unpin it when you are done, and it disappears from your screen without closing the app.

## 🛠️ Troubleshooting

**The menu bar icon is missing.** Quit and reopen the app from your Applications folder. If it still does not appear, check whether another menu bar utility is pushing it off screen.

**A service will not load.** Remove the service from the list and add it again. Sign-in sessions for messaging apps expire from time to time, and reconnecting takes less than a minute.

**Notifications are not arriving.** Check that your macOS notification permissions allow OneBox, and confirm that the service is not inside an active quiet hours window.

**The app feels slow.** Close the panel and reopen it. If it persists, check for a newer release at the download link — updates are published there regularly.

## 🛡️ Privacy

OneBox runs on your computer and stores your sessions locally. Your messages are not routed through an intermediate server, and no analytics are collected about what you write or read. Quiet hours and filters are applied on your own machine.

## 💬 Questions and Feedback

If something is unclear, the releases page is the best place to start — each release note explains what changed and what to do if you are updating from an older version. Feature requests and bug reports are welcome through the repository's issue tracker.

Keywords: discord, electron, linkedin, macos, menu-bar-app, menubar, messaging, notifications, productivity, proton-mail, slack, telegram, whatsapp