<!-- l10n-sync: source-file="README.md" -->
<div align="center">

🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# 🎱 Soc Ops

### Bingo Social para Encontros Presenciais

*Quebre o gelo. Encontre sua galera. Consiga cinco em linha!*

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![HTMX](https://img.shields.io/badge/HTMX-powered-36C?logo=htmx&logoColor=white)](https://htmx.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![DevContainer](https://img.shields.io/badge/Dev%20Container-ready-blue?logo=docker&logoColor=white)](https://containers.dev)

</div>

---

## ✨ O Que É o Soc Ops?

**Soc Ops** é um aplicativo web de Bingo Social em tempo real projetado para conferências, eventos de equipe e encontros presenciais. Os jogadores preenchem um cartão de bingo 5×5 com frases como *"Já morou em 3+ países"* ou *"Sabe fazer malabarismo"* — e depois circulam para encontrar pessoas reais que correspondam. Quem completar cinco em linha primeiro vence!

Mas tem mais: **o Soc Ops também é um workshop prático de GitHub Copilot.** Você o usará como base para aprender a criar software com o Modo Agente do VS Code — de engenharia de contexto a fluxos de trabalho TDD multi-agente.

---

## 🎮 Como Jogar

1. **Inicie um jogo** — um tabuleiro de bingo 5×5 único é gerado só para você
2. **Circule** — ande pelo local e pergunte às pessoas as questões do seu tabuleiro
3. **Marque caselas** — toque numa casela quando encontrar alguém que corresponda
4. **Grite BINGO!** — seja o primeiro a completar uma linha, coluna ou diagonal

O espaço livre no centro já está marcado. Boa sorte! 🍀

---

## 🛠️ Stack Tecnológico

| Camada | Tecnologia |
|--------|-----------|
| **Backend** | Python 3.13 · FastAPI · Pydantic |
| **Frontend** | Templates Jinja2 · HTMX · CSS |
| **Servidor** | Uvicorn (ASGI) |
| **Ambiente Dev** | DevContainer · uv |

> 🐳 Um DevContainer está incluído para uma configuração local sem atrito — basta abrir no VS Code e pronto.

---

## 📚 Guia do Lab

Este repositório é o ponto de partida para um workshop de **Modo Agente do GitHub Copilot**. Siga as partes abaixo para aprimorar suas habilidades de desenvolvimento assistido por IA:

| Parte | Título | Duração | O Que Você Vai Fazer |
|-------|--------|---------|----------------------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Visão Geral & Lista de Verificação | — | Revisar pré-requisitos e objetivos |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Configuração & Engenharia de Contexto | 15 min | Clonar, configurar e ensinar a IA sobre seu projeto |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Frontend Design-First | 15 min | Redesenhar a UI com temas criativos usando o Copilot |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Quiz Master Personalizado | 10 min | Criar um agente personalizado para gerar frases de bingo |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Desenvolvimento Multi-Agente | 20 min | Criar novas funcionalidades com agentes TDD e de design |

> 📝 Os guias do lab também estão disponíveis na pasta [`workshop/`](workshop/) para leitura offline.

### 🎯 O Que Você Vai Aprender

- **Engenharia de Contexto** — ensine a IA sobre seu código com instruções personalizadas
- **Primitivos Agênticos** — use sessões CLI do Copilot, agentes na nuvem e fluxos de trabalho personalizados
- **Desenvolvimento Design-First** — deixe a IA iterar sobre a UI enquanto você guia a visão
- **Desenvolvimento Orientado a Testes** — use agentes TDD para entregas confiáveis e testadas

---

## 🚀 Primeiros Passos

**Novo no workshop?** Acesse **[Parte 00: Visão Geral](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview)** para pré-requisitos e instruções de configuração.

**Quer apenas rodar o app localmente?**

```bash
# Instalar dependências
uv sync

# Iniciar o servidor de desenvolvimento
uv run soc-ops
```

Depois abra [http://localhost:8000](http://localhost:8000) no seu navegador.

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Leia nosso [Guia de Contribuição](CONTRIBUTING.md) e o [Código de Conduta](CODE_OF_CONDUCT.md) antes de começar.

---

<div align="center">

Feito com ❤️ para comunidades de desenvolvedores · [Licença MIT](LICENSE)

</div>
