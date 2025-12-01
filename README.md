# BeFit — Telegram MiniApp

A Telegram MiniApp for workouts: a Telegram bot combined with a full-featured multi-page frontend. The bot handles training flows, subscriptions, and payments via [YooKassa SDK for Python](https://git.yoomoney.ru/projects/SDK/repos/yookassa-sdk-python/browse/README.md). The frontend contains many pages and static assets (exercises, GIFs, images) rather than a single-page brochure.

## Overview

BeFit is built as a Telegram-centric MiniApp and consists of two main parts:

- Backend (Python, [FastAPI](https://fastapi.tiangolo.com/)) which exposes a REST API, serves the frontend static build, and hosts the Telegram bot logic (aiogram);
- Frontend ([Vue 3](https://vuejs.org/) + [Vite](https://vitejs.dev/) + [Tailwind CSS](https://tailwindcss.com/)) — a multi-page application with many views for exercises, user flows, and informational content; the built static output is placed under `frontend/dist` and served by the backend in production.

Also note the following components:

- Database schema migrations are managed with Alembic (SQLAlchemy models).
- Payments are processed via YooKassa (see link above) with background polling and purchase cleanup tasks.

The FastAPI app both serves static frontend files and accepts Telegram webhook requests for bot updates.

## Features

- Telegram bot with guided workout flows and subscription management;
- YooKassa payments with background polling to reconcile payments (YooKassa Python SDK linked above);
- REST API for frontend and webhook handling;
- Alembic migrations for safe schema evolution;
- Rich frontend with many pages and static GIF/image assets for exercises.

## How to try

Head over to https://t.me/BeFitSportBot to start using the bot and explore the MiniApp features.

---

*The source code is closed. This README serves as an overview of the architecture and features of the BeFit Telegram MiniApp.*
