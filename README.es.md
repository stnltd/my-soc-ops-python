<!-- l10n-sync: source-file="README.md" -->
<div align="center">

🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# 🎱 Soc Ops

### Bingo Social para Encuentros Presenciales

*Rompe el hielo. Encuentra tu gente. ¡Consigue cinco en fila!*

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![HTMX](https://img.shields.io/badge/HTMX-powered-36C?logo=htmx&logoColor=white)](https://htmx.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![DevContainer](https://img.shields.io/badge/Dev%20Container-ready-blue?logo=docker&logoColor=white)](https://containers.dev)

</div>

---

## ✨ ¿Qué es Soc Ops?

**Soc Ops** es una aplicación web de Bingo Social en tiempo real diseñada para conferencias, eventos de equipo y encuentros presenciales. Los jugadores llenan una tarjeta de bingo 5×5 con frases como *"Ha vivido en 3+ países"* o *"Sabe hacer malabares"* — luego socializan para encontrar personas reales que coincidan. ¡El primero en completar cinco en fila gana!

Pero hay más: **Soc Ops también es un taller práctico de GitHub Copilot.** Lo usarás como base para aprender a crear software con el Modo Agente de VS Code — desde ingeniería de contexto hasta flujos de trabajo TDD multi-agente.

---

## 🎮 Cómo Jugar

1. **Inicia un juego** — se genera un tablero de bingo 5×5 único para ti
2. **Socializa** — camina y pregunta a las personas las preguntas de tu tablero
3. **Marca casillas** — toca una casilla cuando encuentres a alguien que coincida
4. **¡Grita BINGO!** — sé el primero en completar una fila, columna o diagonal

El espacio libre en el centro ya está marcado. ¡Buena suerte! 🍀

---

## 🛠️ Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| **Backend** | Python 3.13 · FastAPI · Pydantic |
| **Frontend** | Plantillas Jinja2 · HTMX · CSS |
| **Servidor** | Uvicorn (ASGI) |
| **Entorno de Dev** | DevContainer · uv |

> 🐳 Se incluye un DevContainer para una configuración local sin fricciones — solo ábrelo en VS Code y listo.

---

## 📚 Guía del Laboratorio

Este repositorio es el punto de partida para un taller de **Modo Agente de GitHub Copilot**. Sigue las partes a continuación para mejorar tus habilidades de desarrollo asistido por IA:

| Parte | Título | Duración | Qué Harás |
|-------|--------|----------|-----------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Visión General y Lista de Verificación | — | Revisar requisitos previos y objetivos |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Configuración y Context Engineering | 15 min | Clonar, configurar y enseñar a la IA sobre tu proyecto |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Desarrollo Frontend Orientado al Diseño | 15 min | Rediseñar la UI con temas creativos usando Copilot |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Quiz Master Personalizado | 10 min | Crear un agente personalizado para generar frases de bingo |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Desarrollo Multi-Agente | 20 min | Implementar nuevas funcionalidades con agentes TDD y de diseño |

> 📝 Las guías del laboratorio también están disponibles en la carpeta [`workshop/`](workshop/) para lectura sin conexión.

### 🎯 Lo que Aprenderás

- **Ingeniería de Contexto** — enseña a la IA sobre tu código con instrucciones personalizadas
- **Primitivos Agénticos** — usa sesiones CLI de Copilot, agentes en la nube y flujos de trabajo personalizados
- **Desarrollo Design-First** — deja que la IA itere sobre la UI mientras tú guías la visión
- **Desarrollo Dirigido por Pruebas** — usa agentes TDD para entregas confiables y probadas

---

## 🚀 Primeros Pasos

**¿Nuevo en el taller?** Dirígete a **[Parte 00: Visión General](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview)** para los requisitos previos e instrucciones de configuración.

**¿Solo quieres ejecutar la app localmente?**

```bash
# Instalar dependencias
uv sync

# Iniciar el servidor de desarrollo
uv run soc-ops
```

Luego abre [http://localhost:8000](http://localhost:8000) en tu navegador.

---

## 🤝 Contribuciones

¡Las contribuciones son bienvenidas! Lee nuestra [Guía de Contribución](CONTRIBUTING.md) y el [Código de Conducta](CODE_OF_CONDUCT.md) antes de comenzar.

---

<div align="center">

Hecho con ❤️ para comunidades de desarrolladores · [Licencia MIT](LICENSE)

</div>
