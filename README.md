<div align="center">

# 💬 JelaAdda

### নিজের জেলার মানুষের সাথে অ্যানোনিমাস আড্ডা — Anonymous District Chat for Bangladesh

![PWA](https://img.shields.io/badge/PWA-installable-00c853)
![Offline](https://img.shields.io/badge/offline-shell-007a3d)
![Bangla](https://img.shields.io/badge/language-Bangla%20%2B%20English-ff3d5a)
![License](https://img.shields.io/badge/license-MIT-blue)
![Version](https://img.shields.io/badge/version-v2.3.0-gold)

**🌐 Live Demo:** https://nayoncodex.github.io/jelaadda/

**⬇️ Download:** https://github.com/NayonCodeX/jelaadda/releases/tag/v2.3.0

</div>

---

## 📖 About

**JelaAdda** by **Nayon Ahamed (NayonCodeX)** is an anonymous text-chat web app that matches you with a stranger **from your own district** in Bangladesh — all 64 districts, Bangla + English. No signup, no name, no profile: pick your district, start chatting, and the conversation is deleted when you leave. If nobody from your district is found within 30 seconds, matching falls back to nationwide so you never wait forever.

> ✅ **Status (v2.3.0):** the Firebase project (`jelaadda`, Realtime Database in `asia-southeast1`) is connected in `index.html`, so real matching, live online counts, group adda and reconnect run on real data. The database rules from [`firebase-rules.json`](firebase-rules.json) are published in the Firebase Console, so real chat is live; the remaining owner step is creating the admin Auth user for the `#admin` dashboard. Numbers are never faked.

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
- 🔐 **Hidden admin dashboard** (v1.5.0) — not in any menu; open via `#admin` URL hash or long-press the logo. Live login uses **Firebase Auth** (email/password) and database rules let **only the admin email** read `stats`/`reports`. Shows total visits, online now, waiting, active chats, total messages sent, chats started, reports list, per-district online/visits, division totals, today's peak and a last-7-days visits/messages chart. Counters increment via Firebase transactions (`stats/visits`, `stats/messages`, `stats/chatsStarted`, `stats/daily/{date}`, `stats/districtVisits/{district}`) — **counts only, no chat content is stored** (except reports). Demo mode uses a PIN lock screen (default `1234` — **change it** in `ADMIN_CONFIG.pin`; a client PIN is not real security) and shows "—" instead of fake numbers
- ⚠️ **Harassment warnings + block** (v1.6.0) — expanded Bangla + English profanity / harassment / threat / sexual-harassment detection (including leetspeak and spaced-letter tricks). A detected message is **not sent**; the sender gets a ⚠️ warning alert (**1/3, 2/3, final warning**) and the partner only sees a warning notice, never the abusive text. **3 warnings = chat ended + matching blocked** (first **1 hour**, repeat **24 hours**), with a blocked screen showing remaining time and appeal info. **Reports from 3 different partners** also create a 24-hour block for admin review. Blocks are stored locally and in the Firebase `blocklist` node when live; the admin dashboard shows warnings/blocks counts and the block list with an **Unblock** button
- 👥 **District group adda** (v1.7.0) — join your own district's group room and chat together. Live mode uses Firebase `groupRooms/{district}/messages` (+ real member count from `groupRooms/{district}/members`); demo mode is an honest, clearly-labelled simulated group — never fake real users. Same profanity/harassment warnings, block and report work inside the group
- ⭐ **Favourite person + reconnect code** (v1.7.0) — both sides see the same `JA-XXXXXX` code in the chat header and on the end screen; save the person with a nickname (local list, delete anytime) and later both enter the code to reconnect (Firebase `reconnect/{code}` room when live; demo mode explains honestly)
- 🌗 **Dark / light theme** (v1.7.0) — one-tap toggle, clean light theme, choice remembered on the phone
- 🔔 **Match & message notifications** (v1.7.0) — WebAudio chime + vibration on match and new message, settings toggle remembered, optional browser Notification permission button
- 🏅 **Good-behaviour badges** (v1.7.0) — levels and badges from clean-chat streak, reactions received and icebreakers used; warnings/blocks reduce your level. Honest local counters on your phone (mirrored to Firebase `badgeCounters/{deviceId}` when live)
- 🎨 **New original logo + clean home** (v1.7.0) — Bangladesh-inspired green rounded square, offset red disc, white chat bubble with two dots (original composition); tidy minimal home with hero, big start button, district picker, compact live stats, group/favourites entry cards and collapsible board/SEO sections
- 🚀 **Get Start direct chat + auto district** (v2.0.0) — no entry modal, tap Get Start to match instantly; 🌍 Whole Bangladesh option in the top district selector for nationwide matching; 📍 Find my district uses browser location permission to auto-select the nearest of 64 districts (exact position never sent or stored); rules line under the button, harassment warnings/block/report unchanged
- 🇧🇩 **Bangladesh green-red theme + simple home** (v1.9.0) — top bar with district selector + live district count, minimal hero, one big Start button, group/favourite shortcuts; guide/safety/about moved to tiny footer links, credit at the bottom only
- 🎨 **3 themes + hero online count** (v2.1.0) — pick 🇧🇩 Bangladesh green-red, 💜 Purple Lady (soft purple/pink) or 🌙 Dark Minimal from the home theme picker; choice is remembered and works with dark/light. The home hero shows a big online-now count with waiting/active-chats underneath — **real Firebase numbers only**, demo mode shows "—" with a clear label. Anonymous-and-safe line on home: no name/number needed, chats deleted when they end, harassment warnings/block and report button
- 🎨 **Refreshed home + new icons** (v2.3.0) — compact online-count pill, cleaner hero, fresh Bangladesh chat app icon, and clean SVG icons across the home (district, location, group, favourite, theme, notifications)
- 🔥 **Real Firebase live mode** (v2.2.0) — project `jelaadda` config wired in; queue/rooms/presence/group/reconnect are public with field validation in [`firebase-rules.json`](firebase-rules.json), while `stats`/`reports` are readable **only by the admin email** (Firebase Auth), report records are create-only, blocklist entries are individually checkable but only the admin can list/unblock, and stat counters can only increase. Demo mode now only appears if the config is removed
- 📱 **Installable PWA** — add to home screen, offline shell, self-updating
- 🔒 **No accounts, no history** — chats are deleted when they end

## 📱 Install

1. Open the **Live Demo** link above on your phone
2. Tap browser menu → **Add to Home screen**
3. JelaAdda now opens like an app; the shell works offline and chat is live via Firebase

Or download the release ZIP, unzip, and open `index.html` — or host the files anywhere static.

## 🔥 Firebase Live Mode (connected in v2.2.0)

Real matching runs on the free **Firebase Realtime Database** of project `jelaadda`
(`asia-southeast1`); the web config is already in `index.html` (`FIREBASE_CONFIG`).
The demo banner is gone and the app starts in live mode.

**Owner step still required in the Firebase Console** (the database is locked until then):

1. **Realtime Database → Rules** — paste the full contents of
   [`firebase-rules.json`](firebase-rules.json) and click **Publish**
2. **Authentication → Sign-in method** — enable **Email/Password**, then
   **Users → Add user** with the admin email already set in `ADMIN_CONFIG.email`
   plus a strong password

### Database rules summary

The exact rules live in [`firebase-rules.json`](firebase-rules.json) (the same JSON is
shown in the app's Guide page). In short:

- `waiting`, `rooms`, `presence`, `groupRooms`, `reconnect` — public read/write so
  anonymous matching works, with per-field validation (types/lengths, no extra fields)
- `reports` — anyone can create a report, **only the admin email can read** them;
  reports cannot be edited or deleted by the public
- `stats` — **only the admin email can read** the totals; individual counters
  (`visits`, `messages`, `peak/{date}`, …) are readable/writable so transactions can
  increment them, and validation only allows them to increase
- `blocklist` — a client can check its own entry; listing all blocks and unblocking
  (delete) is admin-only. `reportCounts/{uid}` is public so report transactions work
- `badgeCounters` — write-only for clients, readable only by the admin

> Note: anonymous clients have no accounts, so queue/rooms must stay public for
> matching to work — validation limits abuse to well-formed data, and the harassment
> filter/warnings/block/report flow runs on top. For a large public launch, add
> Firebase Anonymous Auth and tighten the rules further.

### 🔐 Admin dashboard setup (owner only)

1. Firebase Console → **Authentication → Sign-in method** → enable **Email/Password**
2. **Authentication → Users → Add user** — use the admin email already set in `ADMIN_CONFIG.email` in `index.html`, with a strong password
3. **Realtime Database → Rules** — paste [`firebase-rules.json`](firebase-rules.json) and **Publish** (the admin email is already inside the rules)
4. Optional: change the demo PIN `ADMIN_CONFIG.pin` from the default `1234` — it only gates the offline demo lock screen; live admin login is Firebase Auth
5. Open the site with `#admin` at the end of the URL (e.g. `https://nayoncodex.github.io/jelaadda/#admin`) or long-press the logo — there is no admin button in any menu, so public visitors cannot find it
6. Log in with the admin email/password to see visits, online now, waiting, active chats, messages sent, chats started, reports, per-district/division numbers, today's peak and the last-7-days chart

> ⚠️ Honest security note: the demo-mode PIN is only a lock screen, not real protection. Real protection is Firebase Auth + the rules above — without the admin login, `stats` and `reports` cannot be read.

### How matching works

- Waiting users join `waiting/{uid}` with their district and timestamp
- The app claims the oldest waiting partner from the same district (or anyone, after the 30s nationwide fallback) with a transaction so two people can't claim the same partner
- A chat `rooms/{roomId}` is created; messages and typing state sync in realtime
- Leaving removes the room — no chat history is kept
- **Group adda (v1.7.0):** live group messages sync via `groupRooms/{district}/messages` (district name slugified, e.g. `Cox_s_Bazar`); presence in `groupRooms/{district}/members` gives the real member count. Demo group messages are simulated and labelled as such
- **Reconnect (v1.7.0):** the code is derived from the room id, so both partners see the same `JA-XXXXXX`. Entering the code claims/joins `reconnect/{code}`; the second person creates the room and both join it. Codes expire after 10 minutes of waiting and the node is removed when the reconnected chat ends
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

- ⚠️ **Harassment = warning, 3 warnings = block** (v1.6.0): detected abusive/harassing/threatening/sexual messages are blocked before sending, the sender is warned (1/3, 2/3, final), and the partner only sees a notice. At 3 warnings the chat ends and matching is blocked for 1 hour (24 hours if repeated). Reports from 3 different partners also block for admin review; the admin can unblock from the dashboard
- ⚠️ **Honest limits:** a word filter cannot catch everything (new spellings, coded language) — the **report button remains essential**. A local block can be bypassed by clearing browser data; the Firebase `blocklist` + admin review make it stronger, and Firebase Auth would strengthen it further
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
