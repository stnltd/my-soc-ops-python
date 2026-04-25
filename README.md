<div align="center">

🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# 🎱 Soc Ops

### Social Bingo for In-Person Mixers

*Break the ice. Find your people. Get five in a row.*

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![HTMX](https://img.shields.io/badge/HTMX-powered-36C?logo=htmx&logoColor=white)](https://htmx.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![DevContainer](https://img.shields.io/badge/Dev%20Container-ready-blue?logo=docker&logoColor=white)](https://containers.dev)

</div>

---

## ✨ What Is Soc Ops?

**Soc Ops** is a real-time Social Bingo web app designed for conferences, team events, and in-person mixers. Players fill a 5×5 bingo card with prompts like *"Has lived in 3+ countries"* or *"Knows how to juggle"* — then mingle to find real people who match. First to five in a row wins!

But there's more: **Soc Ops is also a hands-on GitHub Copilot workshop.** You'll use it as the foundation to learn how to build software with VS Code's Agent Mode — from context engineering to multi-agent TDD workflows.

---

## 🎮 How to Play

1. **Start a game** — a unique 5×5 bingo board is generated just for you
2. **Mingle** — walk around and ask people the questions on your board
3. **Mark squares** — tap a square when you find someone who matches
4. **Shout BINGO!** — be the first to complete a row, column, or diagonal

The free space in the center is already marked. Good luck! 🍀

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Python 3.13 · FastAPI · Pydantic |
| **Frontend** | Jinja2 Templates · HTMX · CSS |
| **Server** | Uvicorn (ASGI) |
| **Dev Environment** | DevContainer · uv |

> 🐳 A DevContainer is included for a zero-config local setup — just open in VS Code and go.

---

## 📚 Workshop Lab Guide

This repo is the starting point for a **GitHub Copilot Agent Mode** workshop. Follow the parts below to level up your AI-assisted development skills:

| Part | Title | Duration | What You'll Do |
|------|-------|----------|----------------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Overview & Checklist | — | Review prerequisites and goals |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Setup & Context Engineering | 15 min | Clone, configure, and teach the AI about your project |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Design-First Frontend | 15 min | Redesign the UI with creative themes using Copilot |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Custom Quiz Master | 10 min | Build a custom agent to generate bingo prompts |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Multi-Agent Development | 20 min | Ship new features with TDD and design agents |

> 📝 Lab guides are also available in the [`workshop/`](workshop/) folder for offline reading.

### 🎯 What You'll Learn

- **Context Engineering** — teach AI about your codebase with custom instructions
- **Agentic Primitives** — use Copilot CLI sessions, cloud agents, and custom workflows
- **Design-First Development** — let AI iterate on UI while you guide the vision
- **Test-Driven Development** — use TDD agents for reliable, tested feature delivery

---

## 🚀 Getting Started

**New to the workshop?** Head to **[Part 00: Overview](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview)** for prerequisites and setup instructions.

**Just want to run the app locally?**

```bash
# Install dependencies
uv sync

# Start the development server
uv run soc-ops
```

Then open [http://localhost:8000](http://localhost:8000) in your browser.

---

## 🤝 Contributing

Contributions are welcome! Please read our [Contributing Guide](CONTRIBUTING.md) and [Code of Conduct](CODE_OF_CONDUCT.md) before getting started.

---

<div align="center">

Built with ❤️ for developer communities · [MIT License](LICENSE)

</div>
