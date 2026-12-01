# FINIQtech

**AI-powered personal finance management.**

FINIQtech is a personal finance application designed to help users manage, understand, and organize their financial activities through an intuitive interface and AI-powered interactions.

## Overview

FINIQtech combines traditional financial management features with an AI agent capable of interpreting natural-language requests and interacting with application context to assist users with their financial tasks.

The project explores the integration of LLM-based agents into a full-stack application, combining a TypeScript backend with a Python-based AI service.

## Features

- **Financial Management** — Organize and manage financial information.
- **AI-Powered Assistant** — Interact with financial data through natural-language requests.
- **Context-Aware AI** — The AI agent receives relevant application context to interpret requests.
- **Dynamic Prompting** — Prompts are structured and adapted according to the context and task.
- **Backend Integration** — AI capabilities integrated into the application's backend.
- **API-Based Architecture** — Communication between application services through APIs.

## AI Architecture

The AI agent is built with Python and FastAPI and integrated into the main backend developed with Node.js and TypeScript.

The agent uses contextual information and structured prompts to interpret natural-language requests and interact with application capabilities.

The integration was designed to separate AI-related logic from the main application backend, allowing the AI service to operate as an independent component.

## Tech Stack

| Technology | Purpose |
|---|---|
| TypeScript | Main backend development |
| Node.js | Backend runtime |
| Python | AI agent development |
| FastAPI | AI service API |
| Prisma | ORM |
| PostgreSQL | Relational database |
| LLMs | Natural-language processing and agent reasoning |

## Architecture

The application follows a service-oriented approach, separating the main application backend from the AI service.

- **Main Backend:** Handles application logic, API endpoints, and integration with application data.
- **AI Service:** Processes natural-language requests and contextual information.
- **Database:** Stores application data using PostgreSQL.
- **AI Integration:** The main backend communicates with the AI service through API requests.

## Disclaimer

FINIQtech is a software project intended for financial organization and informational purposes. AI-generated responses should not be considered professional financial advice.

---

Developed as a personal software project.
