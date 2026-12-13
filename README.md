🌍 Languages: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Remote macOS

### Remote support from your Mac.

*See and control Windows PCs, Macs, Android phones and Android TV devices, end-to-end encrypted.* ⚡

![Platform](https://img.shields.io/badge/Platform-Mac-0078D6) ![License](https://img.shields.io/badge/License-Trial_14_days-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Latest version: [Releases](../../releases/latest)  
👉 Shop and licences: [glx-tools.de](https://glx-tools.de/product/glx-remote-macos-hauptprogramm/)

---

## 📸 Screenshots

<p align="center">
<a href="screenshots/01.png"><img src="screenshots/01.png" width="49%" alt="Share this Mac or control another device with GLX-ID and password" title="Share this Mac or control another device with GLX-ID and password"></a>
</p>

## 📖 About GLX Remote macOS

### Help for your Mac, made easy

GLX Remote for macOS is the Mac side of GLX Remote. Your helper sits at a Windows PC with GLX Remote and can connect to your iMac or MacBook as if sitting right in front of it. You only give them your GLX ID and password, both shown large in the window.

### You decide

Every connection has to be allowed on the Mac first. When someone asks, their name appears with "Allow" and "Deny"; without an answer the request is denied automatically after 60 seconds. You can disconnect at any time, create a new password with one click or switch connections off completely. After several wrong passwords GLX Remote blocks further attempts for a few minutes.

### See and control

The helper sees your screen live and uses mouse and keyboard. With several screens they can switch between them. The keyboard is set up for German keyboards on both sides: Ctrl on the PC becomes Command on the Mac, so copy and paste work as usual.

### Chat, clipboard and sound

In the built-in chat you write to each other during the session. Copied text can travel between PC and Mac via the clipboard. When the helper speaks, you hear them on your Mac, and you switch your microphone on only at the press of a button.

### Files in both directions

The helper can send you files and fetch files from your Mac. They see Desktop, Documents, Downloads, Pictures and connected drives; hidden files stay hidden. Incoming files land in the Downloads folder under "GLX Remote".

### Home network and internet

On the same network PC and Mac connect directly; on the road the connection runs via the GLX server. In both cases everything is end-to-end encrypted. A display shows the helper how fast the connection currently is.

### Always reachable

If you close the window, GLX Remote stays in the menu bar and remains reachable for your helper. Your GLX ID on the Mac always stays the same.

### First start on the Mac

GLX Remote comes directly from GLX Tools and not from the App Store, so macOS shows a warning the first time you open it. Right-click GLX Remote once and choose "Open", or allow the app in System Settings under "Privacy & Security" with "Open Anyway". After that GLX Remote starts normally.

### Two permissions, only once

macOS protects the screen and input especially well, so GLX Remote needs two permissions once. The "Grant" button in the program takes you straight to the right place in System Settings under "Privacy & Security".

Screen Recording: so your helper can see your screen. Switch GLX Remote on here. Without this permission the Mac accepts no connection.

Accessibility: so your helper can use mouse and keyboard. Switch GLX Remote on here too.

If macOS asks whether to restart GLX Remote, choose "Quit & Reopen". Both permissions survive updates, so you only grant them once.

### Beautiful and simple

12 designs, German and English, tooltips on every button. A session log helps with questions.

---

## ✨ Features

- 🚀 **One app for all devices:** Control Windows PCs, Macs, Android phones and tablets and Android TV from your Mac.
- 🧩 **Matching view per device:** GLX Remote detects the device type and opens the right view, with an on-screen remote for TVs.
- ⚙️ **Favourites with own names:** Every device has a fixed GLX ID; save it as "Mum's laptop" and connect with one click.
- 🔒 **Local and internet:** Devices in your network are found automatically; elsewhere the GLX relay server connects you.
- 📂 **Three quality levels:** Choose the image quality that fits the internet connection.
- ⚡ **Mac keys for Windows:** Mouse and keyboard with translation of Mac keys for Windows PCs.
- 🎨 **Chat, sound and microphone:** Talk and write with the other side during the session.
- 🌍 **Files and clipboard:** Transfer files in both directions with a file explorer and share the clipboard.
- 🛠️ **End-to-end encrypted:** ECDH and AES-256; the relay only forwards data and cannot read it. The other side decides whether to accept.
- 📊 **Real Mac style:** Native app for Intel and Apple silicon, window buttons top left, 12 designs, German and English, built-in help.

---

<!-- glx-inhalt:start -->
## 🔍 What's inside

GLX Remote macOS (in the shop: **GLX macOS Remote Basis**) is both in one app: you control other devices from your Mac, and you can get help on the same Mac yourself.

### 🖥️ Devices you can control

| Device | What it needs |
|---|---|
| Windows PC | GLX Remote Windows, GLX Remote Client or GLX Remote Quick on the PC |
| Mac | GLX Remote macOS or the free GLX Remote macOS Client |
| Android phone and tablet | GLX Remote Android app with the accessibility service "GLX Remote Steuerung" turned on |
| Android TV / Google TV | GLX Remote TV app, with an on-screen remote (shaped for Homatics, Philips and generic Android TV) |

### 🔌 Connection

- Enter the **GLX ID** (9 digits) or an **IP address**, then the password of the other side
- **Home network:** direct connection over TCP 47810, devices are found over UDP 47811
- **Internet:** through the GLX server with TLS
- **Always end-to-end encrypted:** ECDH and AES-256-GCM, the password is bound to the key exchange
- Without a fixed password the other side has to allow the request first (up to 60 seconds)

### ⭐ My devices

- Every device you were connected to appears as a card: your own name, device type, preview picture, green dot when online
- Password optionally stored in the Mac **keychain**, then a double-click is enough
- Rename, change password, remove device

### 🪟 The session window

| Button | What it does |
|---|---|
| Display | Picture quality **Fast, Medium, High**, 5 to 30 frames per second, choose monitor, picture size |
| Keys | Key combinations macOS would otherwise catch itself (list below) |
| Files | Browse folders on the other side, download and upload |
| Snip | Mark an area, add arrows, boxes and text, save or send it |
| Talk / Sound | Microphone on and off, volume of the other side |
| Chat | Side panel with messages |
| Options | Control on/off, shared clipboard, info window on the other side |
| Reload (F5), Full screen (F11), Disconnect | Fresh picture and all keys released, full screen, end the session |

The picture arrives as a smooth **video stream (H.264)**. A display shows the current connection speed.

<details>
<summary><b>Show all key combinations in the Keys menu</b></summary>

**For Windows PCs (14):** Windows key (Start menu), Alt+Tab, Ctrl+Shift+Esc (Task Manager), Win+D (desktop), Win+E (Explorer), Win+R (Run), Win+I (Settings), Win+X (quick menu), Win+Shift+S (snip), Print (screenshot), Win+V (clipboard history), Win+. (emojis), Alt+F4 (close window), Win+L (lock PC)

**For Macs (14):** ⌘-Tab, ⌘-Space (Spotlight), control-↑ (Mission Control), control-↓ (app windows), ⌘-F3 (desktop), ⌘-⌥-Space (Finder search), ⌘-W, ⌘-H, ⌘-Q, ⌘-⌥-Esc (force quit), ⌘-⇧-3 and ⌘-⇧-4 (screenshot), ⌘-, (app settings), control-⌘-Q (lock Mac)

**For Android (14):** notifications, quick settings, power menu, screenshot, volume up, volume down, mute, play/pause, next track, previous track, stop, recent apps, back, home

</details>

### ⌨️ Mac keyboard on Windows

- ⌘ acts either like **Ctrl** (⌘C, ⌘V, ⌘Z like Ctrl+C, Ctrl+V, Ctrl+Z) or as the Windows key
- ⌥ becomes Alt, control stays Ctrl
- With a Mac on the other side all keys stay as they are

### 🤝 Getting help yourself

- Your own GLX ID and password in the window, new password with one click
- Requests with **Allow / Decline**, info window with chat and disconnect button during the session
- **Unattended access:** fixed password (at least 8 characters, in the keychain), start at login, the Mac stays awake
- Two macOS permissions, once: **Screen Recording** and **Accessibility**, the "Grant" button opens exactly the right page
- Black screen detection: if the first pictures are black, the helper gets a message and the Mac offers "Restart"
- Received files go to Downloads/GLX Remote

### ☁️ GLX Cloud (new in 0.2.6)

- In the settings enter the address of your own GLX Cloud and a pairing code, then "Link"
- The Mac then appears in the Cloud menu. Administrators control it right in the browser, for example in GLX Browser, without GLX ID and password
- Every request from the Cloud carries a pass that the Mac checks: administrators only, this Mac only, single use and short-lived
- "Disconnect" removes the link at any time

### ⚙️ Settings

- **12 designs:** GLX Neon, Dark, Light, Black, Ocean, Forest, Sunset, Ruby, Sand, Lavender, Silver shell, High contrast
- **Languages:** German and English
- Defaults for new sessions: picture quality, frames per second, full screen, chat side panel open
- Display name, folders for received files and screenshots, microphone and speakers
- **Back up and restore** all settings, devices and previews as a ZIP (passwords stay in the keychain)
- Updates from glx-tools.de, checked by signature and checksum
- Help page in the app, tooltips on every button, menu bar icon, session log

### 🔗 Works together with

- **GLX Remote Windows**: same interface and same connection technology, Windows PCs and Macs control each other
- **GLX Remote macOS Client**: free receiver for Macs that only need to get help
- **GLX Remote Android** and **GLX Remote Android TV**: control phones, tablets and TVs from your Mac
- **GLX Cloud**: control the Mac from your own cloud in the browser
<!-- glx-inhalt:end -->

---

## 🧩 Requirements

- macOS 13 Ventura or newer
- Intel Mac or Apple silicon (M1 and newer)
- Internet connection

---

## 🧪 Trial & License

Free and unrestricted for 14 days, then unlocked permanently with a licence key from [glx-tools.de](https://glx-tools.de). Receiving help stays free with GLX Remote macOS Client.

---

## 🔐 Privacy

Every connection is end-to-end encrypted (ECDH and AES-256). The relay server only forwards data and cannot read it.

---

## 🔗 More about this product

👉 [glx-tools.de](https://glx-tools.de/product/glx-remote-macos-hauptprogramm/)  
For support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 The GLX program family

GLX macOS Remote Basis belongs to these GLX program groups:

**GLX Remote** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-remote&type=repositories)
- [GLX Remote Windows](https://github.com/Dreamdancer100/GLX-Remote-Windows) – remote support for Windows PCs, Android phones and Android TV
- [GLX Remote Client](https://github.com/Dreamdancer100/GLX-Remote-Client) – free receiver for remote help on Windows
- [GLX Remote Quick](https://github.com/Dreamdancer100/GLX-Remote-Quick) – portable remote help for Windows, no installation
- [GLX Remote macOS Client](https://github.com/Dreamdancer100/GLX-Remote-macOS-Client) – free Mac app to receive remote help
- [GLX Remote Android](https://github.com/Dreamdancer100/GLX-Remote-Android) – free remote help for Android phones and tablets
- [GLX Remote Android TV](https://github.com/Dreamdancer100/GLX-Remote-Android-TV) – free remote help for Android TV and Google TV

**macOS** · [show group](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-macos&type=repositories)
- [GLX Remote macOS Client](https://github.com/Dreamdancer100/GLX-Remote-macOS-Client) – free Mac app to receive remote help
- [GLX Note macOS](https://github.com/Dreamdancer100/GLX-Note-macOS) – fast text editor for macOS with syntax highlighting
- [GLX SFTP macOS](https://github.com/Dreamdancer100/GLX-SFTP-macOS) – SFTP, SSH, FTP and FTPS client for macOS
- [GLX Radio macOS](https://github.com/Dreamdancer100/GLX-Radio-macOS) – internet radio player for macOS

🔎 [All GLX programs on GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 License

Copyright © 2026 GLX Tools – Gordon Lehmann. All rights reserved.  
This is proprietary commercial software. No open-source license is granted. This repository contains release downloads and documentation only; the source code is not published.

---

<div align="center">Made with ❤️ by **Dreamdancer100**</div>
