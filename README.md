# SarvDrishti: Showcase

**A bilingual (English/Hindi) Vedic astrology platform for India, on web, Android and iOS.** Website: [sarvdrishti.com](https://sarvdrishti.com).

> This repository is a **documentation-only showcase**. The production source code is private (company project), so no code, keys or user data are published here.

## What it does

| Area | Details |
|---|---|
| AI astrologer | Answers about a user's birth chart in English or Hindi, streamed to the client |
| Kundli and matchmaking | Birth charts drawn as SVG, family profiles and compatibility scoring |
| Daily content | Rashifal, panchang and Din Chakra (a 24-hour day-quality view) |
| Consultations | Live chat, voice and video calls and bookings with astrologers, with ratings, report and block |
| Puja and jaap | Pandit booking at home or online, and e-Puja |
| Wallet and payments | Razorpay, plus Apple In-App Purchase for AI packs on iPhone |
| Partners | Onboarding, availability and earnings for astrologers and pandits |
| Admin console | Catalogue, pricing, partner review and moderation |

## My role

- **Web app:** built and shipped the earlier Next.js web application. In the current monorepo, work such as the partner dashboard UI, the Remedies page, astrologer report and block, and pinned search and filters (web and mobile).
- **AI backend (first version):** tuned the LLM prompts (response-length budgets and token caps, a Hindi/English register rule, age-aware marriage-prediction logic, horizon caps) and wrote the system architecture and web-integration docs.

The platform is a team effort; the list above is my part of it.

## Architecture

The platform has been rebuilt as a monorepo with its own backend.

```mermaid
flowchart LR
    W[Web - Next.js] --> API
    M[Mobile - Expo] --> API
    AD[Admin - React] --> API
    API[Core API - Bun + Hono] --> DB[(Postgres)]
    API --> RT[Realtime - Socket.IO]
    API --> WK[Background worker]
    API --> AI[AI service - FastAPI]
    AI --> ENG[Astrology engine]
    AI --> LLM[LLM via Amazon Bedrock]
```

This shows the current design. The rebuilt AI service is not serving users yet; the first version still does.

Key design ideas:

1. **Compute first, narrate second.** Planet positions come from a deterministic astrology engine, never from the model.
2. **LLM output is untrusted.** Each sentence is checked against the computed facts, and one that fails is dropped.
3. **Private by design.** In the new AI service, the model never receives a user's name, date of birth or place of birth.
4. **Billing stays in the core API.** The AI service only answers; the backend charges and refunds.
5. **Observable.** Error reporting, dashboards and alerts across the apps and services.

## Tech stack

| Layer | Tools |
|---|---|
| Web and admin | Next.js, React, TypeScript, Tailwind CSS |
| Mobile | React Native (Expo), with self-hosted over-the-air updates |
| Backend | Bun, Hono, Drizzle ORM, Postgres, Socket.IO |
| AI and astrology | Python, FastAPI, Amazon Bedrock |
| Calls and payments | VideoSDK, Razorpay, Apple In-App Purchase |
| Infrastructure | AWS, Terraform, Cloudflare, Docker |
| Tooling | Bun workspaces, Turborepo, Biome, GitHub Actions, Sentry, Grafana |

## Contact

Aditya Sharma: [LinkedIn](https://linkedin.com/in/addityaasharma) · addityaasharma@gmail.com
