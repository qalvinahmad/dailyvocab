<p align="center">
  <img src="assets/icon.png" width="112" alt="DailyVocab app icon" />
</p>

<h1 align="center">DailyVocab</h1>

<p align="center"><b>"Learn fewer words. Remember them longer."</b><br/>
A distraction-free, offline-first multilingual vocabulary trainer with spaced repetition, cloze practice, speed games and an AI topic deck builder.</p>

<p align="center">
  <img alt="Platform: Android | iOS | Web | Desktop" src="https://img.shields.io/badge/platform-Android%20%7C%20iOS%20%7C%20Web%20%7C%20Desktop-E91E63" />
  <img alt="Flutter 3.50" src="https://img.shields.io/badge/Flutter-3.50-02569B?logo=flutter&logoColor=white" />
  <img alt="Dart 3.14" src="https://img.shields.io/badge/Dart-3.14-0175C2?logo=dart&logoColor=white" />
  <img alt="Spaced repetition: SM-2 style" src="https://img.shields.io/badge/Spaced%20Repetition-SM--2%20style-blueviolet" />
  <img alt="Storage: on-device" src="https://img.shields.io/badge/Storage-on--device-success" />
</p>

> 🇮🇩 **Ringkasan:** DailyVocab adalah aplikasi Flutter untuk belajar kosakata multibahasa: Spaced Repetition gaya SM-2, flashcard, latihan cloze dalam kalimat, permainan speed match, kuis cepat, dan AI Topic Deck Builder. Semua dek dan progres tersimpan di perangkat, tanpa akun. Repositori ini adalah *showcase* publik; kode sumber bersifat privat.

<p align="center">
  <img src="assets/promo.gif" width="300" alt="DailyVocab walkthrough: home, SRS review, flashcards, speed quiz and AI Topic Deck Builder" />
</p>

## Preview

| | | |
|:---:|:---:|:---:|
| <img src="assets/preview-1.png" width="220" alt="Home hub" /><br/>Home hub | <img src="assets/preview-2.png" width="220" alt="SRS review" /><br/>SRS review | <img src="assets/preview-3.png" width="220" alt="Flashcards" /><br/>Flashcards |
| <img src="assets/preview-4.png" width="220" alt="Speed quiz" /><br/>Speed quiz | <img src="assets/preview-5.png" width="220" alt="AI Topic Deck Builder" /><br/>AI Topic Deck Builder | <img src="assets/preview-6.png" width="220" alt="Settings" /><br/>Settings |

## About

Most vocabulary apps are either powerful but complex (Anki) or simple but locked behind accounts,
subscriptions and the cloud. DailyVocab sits in between: a clean, minimal interface, a proper
spaced-repetition scheduler, and five ways to practise, with every deck and every review stored only
on the user's device.

It is built with Flutter, so the same app runs on Android, iOS, the web and desktop.

## Features

- **Spaced repetition (SM-2 style)**: rate each card Again / Hard / Good / Easy; every button previews
  the exact next interval, and the deck shows total, due today, learning, mastered and retention rate.
- **Five study modes**:
  - SRS review
  - Classic flashcards with swipe gestures and an optional auto-reveal timer
  - Cloze in context: the word is hidden inside a real sentence, with four answer options and hints
  - Speed match: 12 tiles (6 words, 6 translations) against a stopwatch
  - Speed quiz: a 10-question multiple-choice sprint with a mistake review
- **AI Topic Deck Builder**: instant curated topic packs that work offline (business English, travel,
  idioms) or custom decks generated through OpenRouter with the user's own API key, with clear messages
  when offline, rate-limited or the key is rejected.
- **Home-screen widget (Android and iOS 17+)**: the next due word, due count and streak, with reveal and next buttons right on the home screen.
- **Rich word details**: CEFR level (A1–C2), part of speech, pronunciation guide and an example sentence.
- **Multilingual**: 7 built-in language decks and an interface in 15 languages.
- **Private by design**: no account, no analytics or tracking; progress stays on the device.

## Tech stack

| Area | Technology |
| --- | --- |
| App | Flutter 3.50, Dart 3.14, Material 3 |
| State | Provider |
| Storage | On-device key-value storage (no server) |
| AI (optional) | OpenRouter API with the user's own key |
| UI | Outfit font, Lucide icons |
| Localisation | Flutter gen-l10n, 15 UI languages |
| Hosting (web demo) | Vercel |

## Architecture

```
Flutter app (Android / iOS / Web / Desktop)
 ├─ Study modes: SRS review · flashcards · cloze · speed match · speed quiz
 ├─ SRS engine: SM-2 style scheduling, interval previews, deck statistics
 ├─ Deck manager: built-in language decks, custom words, curated topic packs
 └─ Local storage on the device (decks, intervals, settings)
        │  optional, only with the user's own API key
        ▼
OpenRouter API (AI-generated topic decks)
```

## Screenshots

| | | |
|:---:|:---:|:---:|
| <img src="assets/screenshots/01-home.png" width="200" alt="Home" /><br/>Home | <img src="assets/screenshots/02-srs-review.png" width="200" alt="SRS card front" /><br/>SRS card front | <img src="assets/screenshots/03-srs-answer.png" width="200" alt="SRS answer" /><br/>SRS answer |
| <img src="assets/screenshots/04-flashcards.png" width="200" alt="Flashcards" /><br/>Flashcards | <img src="assets/screenshots/05-cloze.png" width="200" alt="Cloze in context" /><br/>Cloze in context | <img src="assets/screenshots/06-speed-match.png" width="200" alt="Speed match" /><br/>Speed match |
| <img src="assets/screenshots/07-speed-quiz.png" width="200" alt="Speed quiz" /><br/>Speed quiz | <img src="assets/screenshots/08-ai-topic-builder.png" width="200" alt="AI Topic Deck Builder" /><br/>AI Topic Deck Builder | <img src="assets/screenshots/09-add-word.png" width="200" alt="Add word" /><br/>Add word |
| <img src="assets/screenshots/10-settings.png" width="200" alt="Settings" /><br/>Settings | <img src="assets/screenshots/11-settings-srs.png" width="200" alt="Settings: spaced repetition" /><br/>Settings (SRS) | <img src="assets/screenshots/12-japanese-deck.png" width="200" alt="Japanese deck" /><br/>Japanese deck |

Screenshots come from the web build of the app with sample decks. Full-resolution files and the walkthrough
video are also in the
[Google Drive showcase folder](https://drive.google.com/drive/folders/1QBPQpMihD2tvTJx9OytO59ac04GAlyYO).

## Demo

- **Web demo:** [dailyvocab-seven.vercel.app](https://dailyvocab-seven.vercel.app)
- **Walkthrough video (MP4):** [assets/promo.mp4](assets/promo.mp4)
- **Android APK:** not published here yet. When it is, it will appear under this repository's
  [Releases](https://github.com/qalvinahmad/dailyvocab/releases).

## Source code

The source code is kept in a **private repository**. It is available on request for hiring and
technical review; please get in touch through GitHub.

<p align="center">
  <img src="assets/source/private-repo.png" width="800" alt="The private DailyVocab source repository on GitHub" />
</p>

## Contact

GitHub: [@qalvinahmad](https://github.com/qalvinahmad)

## License

The text and images in this showcase repository are © 2026 Alvin Ahmad, shared for portfolio
viewing. The application source code is private and is not licensed through this repository.
