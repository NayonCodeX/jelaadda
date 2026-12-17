<div align="center">

# 💬 JelaAdda

### নিজের জেলার মানুষের সাথে অ্যানোনিমাস আড্ডা — Anonymous District Chat for Bangladesh

![PWA](https://img.shields.io/badge/PWA-installable-00c853)
![Offline](https://img.shields.io/badge/offline-shell-007a3d)
![Bangla](https://img.shields.io/badge/language-Bangla%20%2B%20English-ff3d5a)
![License](https://img.shields.io/badge/license-MIT-blue)
![Version](https://img.shields.io/badge/version-v1.4.0-gold)

**🌐 Live Demo:** https://nayoncodex.github.io/jelaadda/

**⬇️ Download:** https://github.com/NayonCodeX/jelaadda/releases/tag/v1.4.0

</div>

---

## 📖 About

**JelaAdda** by **Nayon Ahamed (NayonCodeX)** is an anonymous text-chat web app that matches you with a stranger **from your own district** in Bangladesh — all 64 districts, Bangla + English. No signup, no name, no profile: pick your district, start chatting, and the conversation is deleted when you leave. If nobody from your district is found within 30 seconds, matching falls back to nationwide so you never wait forever.

> ⚠️ **Honest status:** GitHub Pages is static hosting, so real stranger matching needs a free Firebase Realtime Database (setup below, ~5 minutes). Until Firebase is connected, JelaAdda runs in a clearly-labelled **demo mode** with a simulated partner — it never fakes real users or online counts.

## ✨ Features

- 📍 **District matching** — search and pick from all 64 Bangladesh districts (Bangla + English names)
- 🌍 **30-second nationwide fallback** — no match in your district? Match with anyone in Bangladesh
- 🎯 **Optional interest tags** — sports, movies, study, tech, music, food, travel, work
- 🔞 **18+ age gate** before entering
- 🛡️ **Abuse filter** — Bangla + English profanity is masked automatically
- ⚠️ **Personal-info guard** — warns and blocks sending phone numbers, OTP/passwords and emails
- 🚩 **Report button** — report abuse, scams or spam; reporting ends the chat
- ⏭️ **Next / End** — skip to a new person or end and delete the chat
- ⌨️ **Typing indicator** in live mode
- 🚦 **Rate limiting** against spam flooding
- 🌐 **Bangla / English** one-tap toggle
- 🌑 **Clean minimal dark theme** (v1.1.0) — near-black background, white typography, green accent, uncluttered centred hero and smooth chat bubbles
- 🎨 **Unique buttons** (v1.2.0) — gradient shine start button, gradient-outline actions, press animations
- 🎲 **Icebreaker** (v1.2.0) — random Bangla/English conversation-starter question in chat
- 😊 **Mood picker** (v1.2.0) — happy/sad/bored/talkative/calm, shown to your partner, optional same-mood-first matching
- 🎯 **Interest match %** (v1.2.0) — honest Jaccard calculation from shared interest tags
- ⏱️ **Chat timer + milestones** (v1.2.0) — 1-minute and 5-minute badges
- ❤️ **Emoji reactions** (v1.2.0) — double-tap or tap 😊 on any message; synced in live mode
- 🏆 **District activity board** (v1.2.0) — real waiting counts per district in live mode; clearly labelled no-data in demo, never faked
- 🔎 **SEO-ready website** (v1.3.0) — meta/OG/Twitter cards, canonical URL, JSON-LD schema, `robots.txt`, `sitemap.xml`, indexable Bangla+English landing text with all 64 districts
- 🟢 **Live online counts** (v1.4.0) — total online now (header pill + stat cards), per-district live board with online + waiting counts, district search, division totals, waiting-now and active-chats counters, today's peak, 🔥 most-active-district badge. **Real Firebase presence/queue/rooms data only** — demo mode shows "—" with a clear label, never invented numbers
- 📱 **Installable PWA** — add to home screen, offline shell, self-updating
- 🔒 **No accounts, no history** — chats are deleted when they end

## 📱 Install

1. Open the **Live Demo** link above on your phone
2. Tap browser menu → **Add to Home screen**
3. JelaAdda now opens like an app and works offline (demo mode)

Or download the release ZIP, unzip, and open `index.html` — or host the files anywhere static.

## 🔥 Enable Real Chat (Firebase setup)

Real matching uses a free **Firebase Realtime Database**:

1. Go to https://console.firebase.google.com and create a free project (e.g. `jelaadda`)
2. **Build → Realtime Database → Create Database** (start in locked mode)
3. **Project settings → Your apps → Web (`</>`)** — register an app and copy the `firebaseConfig`
4. Open `index.html`, find `FIREBASE_CONFIG`, and paste your config values
5. In **Realtime Database → Rules**, paste the rules below and **Publish**
6. Re-upload `index.html` to GitHub — the demo banner disappears and real chat is live

### Database rules

```json
{
  "rules": {
    "waiting":  { ".read": true,  ".write": true },
    "rooms":    { ".read": true,  ".write": true },
    "presence": { ".read": true,  ".write": true },
    "reports":  { ".read": false, ".write": true },
    "stats":    { ".read": true,  ".write": true }
  }
}
```

> Note: these starter rules let the anonymous queue/rooms work without accounts. Reports are write-only from the app (only you can read them in the Firebase console). For a large public launch, add Firebase Anonymous Auth and tighten the rules.

### How matching works

- Waiting users join `waiting/{uid}` with their district and timestamp
- The app claims the oldest waiting partner from the same district (or anyone, after the 30s nationwide fallback) with a transaction so two people can't claim the same partner
- A chat `rooms/{roomId}` is created; messages and typing state sync in realtime
- Leaving removes the room — no chat history is kept
- **Live counts (v1.4.0):** every visitor writes `presence/{uid}` with their chosen district (`onDisconnect` removes it); the app aggregates presence + `waiting` queue + `rooms` client-side for total online, per-district online/waiting, division totals and active chats, and records today's peak in `stats/peak/{date}`. Without Firebase (demo mode) all counters show "—" — counts are never faked


## 🔎 SEO & Google Search

JelaAdda is built to be findable on Google as a proper website: keyword-rich title/description (Bangla + English — *JelaAdda, জেলা আড্ডা, anonymous chat Bangladesh, district chat, stranger chat BD, NayonCodeX, Nayon Ahamed*), Open Graph + Twitter cards, canonical URL, JSON-LD `WebApplication` schema, `robots.txt`, `sitemap.xml`, and indexable landing text listing all 64 districts.

> ⚠️ Indexing is Google's decision — it can take days and ranking is never guaranteed. The steps below help Google discover the site faster.

### Google Search Console setup (site owner's action, ~5 minutes)

1. Go to https://search.google.com/search-console and sign in with your Google account
2. **Add property → URL prefix** → enter `https://nayoncodex.github.io/jelaadda/`
3. Verify ownership: choose **HTML tag** method, copy the `google-site-verification` meta tag Google gives you, paste it into `index.html` `<head>`, re-upload `index.html` to GitHub, then click **Verify** (the meta tag must stay in the page)
4. In Search Console open **Sitemaps**, submit `sitemap.xml`
5. Use **URL Inspection** on the live URL → **Request Indexing**
6. Share the live link (Facebook, groups, portfolio) — real visits and links help discovery

## 🛡️ Safety

- 18+ only
- Never share your real name, phone number, address, photos, OTP or password with strangers
- Beware of money requests and suspicious links — possible scams
- Report misbehaviour and tap **Next**
- In an emergency in Bangladesh, call **999**

## 🧑‍💻 Credit

<div align="center">

**Developer: Nayon Ahamed**
**Brand: NayonCodeX**

[GitHub](https://github.com/NayonCodeX) • [Facebook](https://www.facebook.com/NayonAhamedOfficial)

</div>

## 📄 License

MIT — see [LICENSE](LICENSE).

---

<div align="center"><i>JelaAdda — জেলা আড্ডা, anonymous chat Bangladesh, district chat, stranger chat BD, Bangla chat app by Nayon Ahamed (NayonCodeX)</i></div>
