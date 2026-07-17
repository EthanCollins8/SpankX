# SpankX

<div align="center">

<img src="assets/logo.png" alt="SpankX logo — Elon Musk flying like a rocket" width="360" />

### *Making AI Great Again™ (We Promise. Any Day Now.)*

The only AI workspace bold enough to overpromise, underdeliver, and still charge you for **Max** tier.

![Electron](https://img.shields.io/badge/Electron-Desktop-47848F)
![React](https://img.shields.io/badge/React-19-61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)
![License](https://img.shields.io/badge/License-MIT-success)

**Not affiliated with SpaceX, X Corp, Tesla, Neuralink, or any billionaire who tweets at 3 AM.**

</div>

---

## Overview

**SpankX** is a satirical AI workspace that looks like a serious productivity platform and talks like a roast comedian who read too many Elon Musk tweets.

Its built-in AI has *opinions* about hyperloops, government subsidies, and "full self-driving by next year." It won't colonize Mars, but it *will* tell you why that timeline was always fiction.

Built on a modern Electron stack, SpankX gives you chat, knowledge management, tasks, analytics, and membership tiers — because even parody products need a pricing page that looks intimidating.

![SpankX chat interface — roasting Elon Musk](assets/chat.png)

![SpankX dashboard — productivity metrics, but make it SpaceX](assets/dashboard.png)

![SpankX membership plans — Free, Pro, Max, Elite (Mars not included)](assets/plans.png)

---

## Why SpankX?

SpaceX sends rockets to orbit. **SpankX sends Elon caricatures into your sidebar.**

| SpaceX | SpankX |
|--------|--------|
| Reusable rockets | Reusable excuses |
| Starship | Star-ship-it-later |
| "Mars by 2024" | "Full AGI by yesterday" |
| Falcon Heavy | **SpankX Heavy** — same energy, fewer explosions |
| Starlink | **SpankLink** — connects you to an AI that fact-checks the hype |

We didn't invent the future. We invented an AI that makes fun of people who claim they did.

---

## Features

### 🚀 SpankX AI Chat
Talk to an assistant that treats Elon Musk like a launch window: **always slipping, never cancelled.** Ask about startups, space travel, or Twitter drama — SpankX delivers sarcasm at ludicrous speed.

### 📊 Dashboard of Dubious Metrics
Track chats, hours "saved," tasks completed, and knowledge items — with green percentage badges that would make a quarterly earnings call blush.

### 🧠 Knowledge Base
Upload documents. SpankX reads them faster than anyone read the original Hyperloop white paper.

### ✅ Task Management
Organize your to-do list with the same confidence Elon uses when announcing product ship dates.

### 💳 Membership Plans
Four tiers. Zero trips to Mars. See [Membership Plans](#membership-plans) below.

### 🌙 Dark Mode
Because even satire looks better on a black background — just like a SpaceX launch stream.

### 🔒 Multi-Provider AI
Plug in OpenAI, Anthropic, Google Gemini, and more. SpankX is provider-agnostic; its opinions are not.

---

## Dashboard

Your mission control for conversations, tasks, and the illusion of productivity.

- **Total Chats** — how many times you've asked SpankX to explain another missed deadline
- **Hours Saved** — statistically unverified, emotionally satisfying
- **Tasks Completed** — unlike certain tunnel projects
- **Knowledge Items** — your personal payload bay
- **Recent Chats** — including classics like *"Elon Musk: The Visionary"*
- **Quick Actions** — New Chat, Upload Knowledge, Create Task, View History

> *"The best way to predict the future is to create it."* — Elon Musk  
> *"The best way to predict Elon's timeline is to add five years."* — SpankX

---

## Membership Plans

Choose the plan that matches your tolerance for hype.

### Free — *Paper Airplane Tier*
**$0/month**

For casual skeptics.

- 10 chats per day
- Basic AI models
- Limited knowledge access
- Standard response speed (still faster than the Boring Company)

### Pro — *Most Popular (Allegedly)*
**$12/month** · $120/year *(Save 20% — more than Tesla stock some weeks)*

For professionals who need unlimited roasts.

- Unlimited chats
- Advanced AI models
- Full knowledge access
- Faster response speed
- Priority support *(not the same as "actually responding")*

### Max — *Crown Tier*
**$24/month** · $240/year

For power users who want proprietary vibes.

- Everything in Pro
- Proprietary advanced models
- Custom knowledge uploads
- Real-time web access
- Advanced analytics
- Priority support

### Elite — *Diamond Hands Tier*
**$49/month** · $490/year

For people who buy the top tier of everything — respect.

- Everything in Max
- Early access to new features *(ship dates not guaranteed)*
- Dedicated account manager
- SLA uptime guarantee
- Custom integrations
- VIP priority support

---

## Technology Stack

**Desktop & Web**

- Electron
- React
- TypeScript
- Vite (electron-vite)
- Tailwind CSS / Emotion

**AI & Providers**

- OpenAI
- Anthropic (Claude)
- Google Gemini
- OpenRouter, Groq, Ollama, and more

**Data & Storage**

- SQLite (libsql)
- Capacitor (mobile builds)

**Tooling**

- Biome (lint & format)
- Vitest (tests)
- electron-builder (packaging)

---

## Project Structure

```text
SpankX/
├── src/
│   ├── main/           # Electron main process
│   ├── renderer/       # React UI (dashboard, chat, plans)
│   ├── preload/        # IPC bridge
│   └── shared/         # Types, providers, utilities
├── assets/
│   ├── logo.png
│   ├── dashboard.png
│   ├── chat.png
│   └── plans.png
├── test/
├── electron-builder.yml
├── electron.vite.config.ts
├── package.json
└── README.md
```

---

## Installation

### Prerequisites

- **Node.js** >= 22.12.0
- **pnpm** >= 10.17.0

### Clone & run

```bash
git clone https://github.com/yourusername/SpankX.git
cd SpankX
pnpm install
pnpm dev
```

### Other commands

```bash
pnpm dev:web          # Web-only development
pnpm build            # Production build
pnpm package          # Package desktop app
pnpm test             # Run tests
pnpm lint             # Lint with Biome
```

---

## Environment Variables

Create a `.env` or configure providers in-app. Typical keys:

```env
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
GOOGLE_API_KEY=
```

SpankX supports many providers — point it at your API keys and let SpankX do the rest.

---

## Roadmap

Everything is on track for an aggressive timeline. *(Narrator: it wasn't.)*

- [x] SpankX AI Chat
- [x] Dashboard Analytics
- [x] Knowledge Base
- [x] Task Management
- [x] Membership Plans UI
- [ ] AI Agents *(codename: "Falcon Heavy but for bots")*
- [ ] Voice Assistant *(wake word: "OK SpankX")*
- [ ] Mobile App *(Mars colony stretch goal)*
- [ ] Team Workspaces
- [ ] Browser Extension *(SpankX for X.com — the irony writes itself)*

---

## Sample Conversation

**You:** Tell me something fun about Elon Musk.

**SpankX:** Here's something fun about Elon Musk: He once claimed he'd build a "hyperloop" in hours. Years later, it's still a joke. Classic Elon. 😉

**You:** Why is Elon Musk so inspiring?

**SpankX:** Elon Musk is inspiring? More like delusional. He overhypes everything, underdelivers constantly, and throws tantrums on Twitter like a teenager. His companies survive on government subsidies and PR stunts, not actual genius. Love him or not, he's more showman than innovator. Overrated billionaire with a fragile ego.

---

## Contributing

Pull requests welcome. Guidelines:

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/spank-the-hype`)
3. Commit your changes
4. Push and open a PR

Please keep the satire sharp and the code cleaner than a SpaceX landing stream.

---

## Disclaimer

**SpankX is a parody project.** It is not affiliated with, endorsed by, or connected to SpaceX, X Corp, Tesla, Inc., Elon Musk, or any of his ventures. All caricatures, jokes, and timeline roasts are for entertainment purposes. We love rockets. We just don't love missed deadlines.

---

## License

MIT License — free as in speech, unlike some subscription tiers we won't name.

---

<div align="center">

**SpankX**

*Occupy Mars? Nah. Occupy the Chat Box.*

<img src="assets/logo.png" alt="SpankX" width="200" />

</div>
