# Changelog — أذكاري Adhkari

## بِسْمِ ٱللَّٰهِ ٱلرَّحْمَٰنِ ٱلرَّحِيمِ

---

## v1.3.1 — 2026-02-22

### 🛡️ Block Browser Auto-Translation

- Added `<meta name="google" content="notranslate">` to prevent Chrome auto-translate
- Added `translate="no"` and `class="notranslate"` on `<html>` element
- Added `<meta http-equiv="Content-Language" content="ar, en, fr">`
- Fixes: Chrome was auto-translating Arabic text into French, breaking the entire UI
- Arabic dhikr text now always displays correctly regardless of browser language settings

---

## v1.3.0 — 2026-02-22

### 🔊 Speech Synthesis (Text-to-Speech)

- Added 🔊 speech buttons on every dhikr card (one per language)
- Each button has a CSS flag icon showing which language will be spoken
- Uses Web Speech API — works offline, processed locally by the browser
- Arabic speech slightly slowed for clarity (rate: 0.85)
- Smart voice selection: tries ar-SA, ar-DZ, ar-EG for Arabic; en-GB, en-US for English; fr-FR for French
- Visual feedback: speaking button pulses with animation
- Tap again to stop speech
- Graceful fallback if browser doesn't support speech
- Error handling with toast notifications
- Voices preloaded on page load
- Added FAQ entry about speech feature
- Privacy preserved: no audio sent to any server
- Version bumped to v1.3.0

---

## v1.2.0 — 2026-02-22

### 🏳️ CSS Flags (Cross-platform)

- Replaced emoji flags with pure CSS flags — works on Windows, Mac, Linux, mobile
- Algerian flag 🇩🇿 rendered as CSS (green/white + red crescent)
- UK flag 🇬🇧 rendered as CSS (Union Jack)
- French flag 🇫🇷 rendered as CSS (tricolore)
- Small flag variant for inline dhikr card translations
- Flags have subtle shadow for polished look
- Version bumped to v1.2.0

---

## v1.1.0 — 2026-02-22

### 🏳️ Flag Language Selector

- Language buttons now display country flags (🇩🇿 🇬🇧 🇫🇷)
- Arabic uses Algerian flag 🇩🇿
- Bigger, more visual language selector buttons
- Version bumped to v1.1.0

---

## v1.0.0 — 2026-02-22

### 🎉 Initial Release / الإصدار الأول / Première version

**Features / المميزات / Fonctionnalités:**

- 9 categories of adhkar (morning, evening, sleep, waking, food, mosque, home, travel, misc)
- 20+ authentic adhkar from Quran and Sunnah
- Digital Tasbih counter with 5 presets (SubhanAllah, Alhamdulillah, Allahu Akbar, La ilaha illa Allah, Astaghfirullah)
- Progress bar and target tracking for Tasbih
- Favorites system with localStorage persistence
- Trilingual interface: Arabic, English, French
- RTL/LTR auto-switching
- Andalusian / Alhambra themed design
- Islamic geometric patterns (CSS-only)
- Zellige-inspired decorative borders
- Responsive design (mobile + desktop)
- FAQ / Help section with accordion
- Toast notifications
- Bismillah header
- Privacy-first: zero data collection
- Offline-capable: no internet required
- Print-friendly styles

**Documentation:**
- README.md + README.html
- CHANGES.md + CHANGES.html
