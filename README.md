# Baatchit 💬

A peer-to-peer chat app for Android with chats, groups, voice and video calls, stories, view-once snaps and disappearing messages.

## Get the APK (free, about 5 minutes, works from your phone)
1. Create a free account on https://github.com and make a **new repository** named `Baatchit`.
2. Click **Add file → Upload files**, then upload everything from this zip (keep the folders, including `.github`).
3. Open the **Actions** tab. The "Build Baatchit APK" job starts by itself (or click **Run workflow**).
4. When it shows a green tick (about 4 minutes), open the run and download **Baatchit-APK** under *Artifacts*.
5. Unzip it to get `Baatchit.apk`, then install it (allow "Install unknown apps" when asked).

**With Android Studio instead:** open this folder, wait for it to sync, then choose **Build → Build APK(s)**.

## Features
- 1-to-1 and group chats, with ✓ sent, ✓✓ delivered and blue ✓✓ read ticks
- Typing indicator and online status
- Photos (camera or gallery), voice notes and emojis
- Reply, forward, react, star, edit, delete for me, delete for everyone
- 👁 View-once photos and voice notes (Snapchat style)
- ⏱ Disappearing messages (10s, 1m, 1h or 24h)
- 📸 Stories that vanish after 24 hours
- 📞 Voice and 📹 video calls with mute, camera on/off, switch camera and speaker
- Call history, pinned and muted chats, search, Saved Messages (Telegram style)
- Dark and light themes, chat wallpapers, profile and about
- Notifications and vibration for incoming calls

## How it works
Each user gets a Baatchit ID (like `bc-ab12cd`). To start chatting, share your ID with a friend and add theirs.
Everything goes **directly phone to phone** (WebRTC, encrypted in transit). Chats are saved only on your phone, never on a server.
A free public PeerJS server is used only to help phones find each other.

## Current limits
- Both people need to be online for a message to arrive. Until then it waits with 🕓 and is sent automatically later.
- No notifications while the app is fully closed. That would need your own push server, such as Firebase.
- Group calls are not included yet; calls are 1-to-1.
