## 📱 Applications

### IntelliCase Pro

* Full-stack case management system for investigative workflows
* Web app: ASP.NET Core 8 MVC, EF Core, SQLite, Docker
* Android app: Kotlin, Jetpack Compose, Material 3
* Features authentication, case tracking, evidence management, billing, calendar, and reporting
* One-click Windows download with seeded demo data; also Dockerized for deployment

**Tech:** ASP.NET Core 8 MVC, Razor Views, EF Core, SQLite, Docker, Kotlin, Jetpack Compose, Material 3, Android Studio, Gradle  
**Platforms:** Web, Android

🔗 Download for Windows (no install, demo login in START-HERE.txt): https://github.com/Kyla-Zeit/intellicase-pro/releases/latest
🔗 Repo: https://github.com/Kyla-Zeit/intellicase-pro

---

### FairScreen

* Local-first interview practice application with deterministic, transcript-based coaching designed to improve the substance of candidates’ answers
* Generates role-aware questions from job and résumé context and supports text-only, microphone, camera, and combined recording modes
* Provides transcript review, tailored coaching, stronger-answer suggestions, saved sessions, reports, and privacy-focused browser storage
* Uses on-device MediaPipe video-condition analysis, browser speech recognition, deterministic transcript analysis, and graceful fallbacks when optional dependencies fail
* Deployed through GitHub Pages with automated CI, unit and integration testing, security scans, and Playwright browser coverage

**Tech:** React, TypeScript, Vite, IndexedDB, MediaPipe, MediaRecorder, Web Speech API, PDF.js, Mammoth, Vitest, Playwright, GitHub Actions

🔗 Live: https://kyla-zeit.github.io/fairscreen/
🔗 Download for Windows (offline): https://github.com/Kyla-Zeit/fairscreen/releases/latest
🔗 Repo: https://github.com/Kyla-Zeit/fairscreen

---

### PocketTicker

* Mobile financial & cryptocurrency market tracking application featuring interactive sparklines, multi-timeframe price charts, and global asset search; live CoinGecko data when configured, and credential-free simulated data in the published demo APK
* Local-first architecture with persistent storage for custom watchlists, simulated portfolio holdings with real-time P&L tracking, and user-defined threshold price alerts
* Hardware-backed biometric authentication (Face ID, fingerprint, and device passcode) backed by Android Keystore with a cold-start privacy gate
* Background price alert monitoring engine powered by Android JobScheduler (`react-native-background-fetch`) and native local notifications (`@notifee/react-native`)
* Decoupled provider architecture with runtime Zod schema validation, supporting credential-free offline mock data (the published demo default) and live CoinGecko market data feeds when built with that provider configured
* Tested with comprehensive automated test suites covering API clients, storage repositories, background evaluation tasks, and biometric gateways

**Tech:** React Native, TypeScript, React Navigation, TanStack Query, Zod, AsyncStorage, Notifee, react-native-keychain, react-native-background-fetch, Jest, GitHub Actions  
**Platforms:** Android (an iOS project scaffold is in the repo but is not built or tested)

🔗 Download Android demo APK: https://github.com/Kyla-Zeit/PocketTicker/releases/latest
🔗 Repo: https://github.com/Kyla-Zeit/PocketTicker

---

### SignalRoute

* Local-first go-to-market workflow prototype: simulated lead enrichment, explainable qualification and scoring, template outreach drafts, and mock CRM sync, with human review before anything is recorded
* Deliberately honest demo scope — nothing is emailed or sent anywhere; optional HubSpot and OpenAI adapters exist only in the separate API build and need your own credentials
* Includes audit history, GTM metrics, and qualification evals, with automated build, unit-test, and standalone demo verification through GitHub Actions

**Tech:** React, TypeScript, Vite, Node.js, Express, SQLite, Vitest, Docker, GitHub Actions

🔗 Download for Windows (no account, API key, or install): https://github.com/Kyla-Zeit/signalroute/releases/latest
🔗 Repo: https://github.com/Kyla-Zeit/signalroute

---

### EvidenceGraph

* Digital evidence and investigative intelligence platform with a dual-store design: PostgreSQL as the authoritative system of record, Neo4j as a derived graph projection, and MinIO write-once object storage
* Seeded synthetic case (Operation Northstar: 50 evidence items, 15 entities, and 7 relationships) with deterministic entity extraction, human-in-the-loop confirmation, Cytoscape link analysis, timeline contradiction flags, and a tamper-evident SHA-256 audit chain
* Citation-grounded answer workspace powered by a deterministic mock provider — no live LLM is called in the shipped build, and the README says so plainly
* Runs locally as six Docker services; there is no hosted live demo

**Tech:** ASP.NET Core 8, EF Core, PostgreSQL, Python, FastAPI, Neo4j, MinIO, React, TypeScript, Cytoscape.js, Docker

🔗 Download Docker demo zip (needs Docker Desktop, demo login in START-HERE.txt): https://github.com/Kyla-Zeit/EvidenceGraph/releases/latest
🔗 Repo: https://github.com/Kyla-Zeit/EvidenceGraph

---

### Storm Chaser App

* Mobile-first weather and storm field-documentation application with live Open-Meteo conditions and forecasts
* Supports photo capture, GPS and weather metadata logging, local-first report storage, a storm log, and map review
* Designed for both desktop and mobile usage, with a Capacitor Android project in the repo

**Tech:** React, TypeScript, Vite, Capacitor, Leaflet, IndexedDB, Open-Meteo API

🔗 Live: https://kyla-zeit.github.io/storm-chaser-app/
🔗 Repo: https://github.com/Kyla-Zeit/storm-chaser-app

---

### BespokeOps Android

* Working Android prototype for an internal real estate operations platform
* Includes agent request intake, listing launch workflows, AI draft review, offer summaries, marketing queue coordination, and compliance reminders
* Demonstrates CRM, Gmail, Sheets, Canva, and automation handoff concepts with fictional demo records

**Tech:** Android, Android Studio, APK Demo

🔗 Download Android demo APK: https://github.com/Kyla-Zeit/BespokeOpsAndroid/releases/latest
🔗 Repo: https://github.com/Kyla-Zeit/BespokeOpsAndroid

---

### Niagara Event Finder

* Full-stack event discovery platform for the Niagara region, with search, category filters, event details, accounts, and persistent favorites
* Backend API with Spring Boot, Spring Security, and a file-based H2 database; the live demo is the frontend only, so accounts need the backend running locally
* Frontend built with React and TypeScript, with guest-to-account favorite migration

**Tech:** React, TypeScript, Vite, Spring Boot, Java, H2

🔗 Live (frontend demo): https://kyla-zeit.github.io/niagara-event-finder/
🔗 Repo: https://github.com/Kyla-Zeit/niagara-event-finder

---

## 🌐 Websites

### Samaritan’s Purse Redesign

* Angular-based redesign of an existing nonprofit website
* Focus on improved UI/UX, responsiveness, and accessibility
* Deployed via GitHub Pages

🔗 Live: https://kyla-zeit.github.io/samaritans-purse
🔗 Repo: https://github.com/Kyla-Zeit/samaritans-purse

---

### THRIVE Website Redesign

* React and TypeScript concept redesign for THRIVE Social Services Society
* Focus on improved information architecture, dual client/donor pathways, accessibility, and responsive UX
* Built with modular components, modern styling, scroll-reveal interactions, and GitHub Pages deployment

🔗 Live: https://kyla-zeit.github.io/thrive/
🔗 Repo: https://github.com/Kyla-Zeit/thrive

---

### Ontario College of Family Physicians

* React and TypeScript website redesign concept for the Ontario College of Family Physicians
* Focus on member resources, practice supports, advocacy, events, leadership, accessibility, and responsive UX
* Built with reusable components, route-based pages, modern healthcare association styling, and GitHub Pages deployment

🔗 Live: https://kyla-zeit.github.io/ontario-college-of-family-physicians/
🔗 Repo: https://github.com/Kyla-Zeit/ontario-college-of-family-physicians

---

### The Mitch & Joe Show

* Fully responsive Angular website with dark UI
* Includes booking-focused contact form and smooth navigation
* Mobile-first design considerations

🔗 Live: https://kyla-zeit.github.io/the-mitch-and-joe-show
🔗 Repo: https://github.com/Kyla-Zeit/the-mitch-and-joe-show

---

### Samawada

* Modern nonprofit website concept focused on expanding access to clean water in East Africa
* Designed for clarity, performance, and easy content updates
* Deployed via GitHub Pages

🔗 Live: https://kyla-zeit.github.io/samawada/
🔗 Repo: https://github.com/Kyla-Zeit/samawada

---

## 🎮 Games

### Neon Siege

* C# Windows Forms arcade shooter
* Includes enemy AI, boss waves, upgrades, and particle effects

**Tech:** C#, WinForms

🔗 Repo: https://github.com/Kyla-Zeit/neon-siege

---

### Angular Neon Dodge

* Browser-based arcade-style dodge game
* Built with Angular and component-based structure

**Tech:** Angular, TypeScript

🔗 Repo: https://github.com/Kyla-Zeit/angular-neon-dodge

---

## 🧪 Additional Projects

* [alam-car-care](https://github.com/Kyla-Zeit/alam-car-care)
* [kilashbeauty](https://github.com/Kyla-Zeit/kilashbeauty)
* [diaspora-film-festival](https://github.com/Kyla-Zeit/diaspora-film-festival)
* [starfall-protocol](https://github.com/Kyla-Zeit/starfall-protocol)

---

## 🛠 Tech Stack

- **Core Tech:** C#, TypeScript/JavaScript, Python, Java, SQL, React, React Native, Node.js, ASP.NET Core, Angular, Spring Boot, EF Core, SQLite, Docker, GitHub Actions, Git, Playwright, Vite
