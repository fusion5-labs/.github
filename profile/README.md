<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b0f19,30:171d32,70:27214e,100:0b0f19&height=190&section=header&text=FUSION%205&fontSize=68&fontColor=f1f5f9&fontAlignY=38&desc=Building%20StageLink%20%E2%80%94%20Live%20Entertainment%20Connected&descAlignY=62&descSize=18" width="100%" alt="Fusion 5 — Building StageLink"/>

# ⚡ Team Fusion-5 · StageLink

**Discover talent · Rent production gear · Plan events · Negotiate bookings · Manage payments**

![University](https://img.shields.io/badge/University-University_of_Moratuwa-2563eb?style=for-the-badge)
![Industry partner](https://img.shields.io/badge/Industry_Partner-99x-dc2626?style=for-the-badge)
![Group](https://img.shields.io/badge/Group-6-7c3aed?style=for-the-badge)
![Academic year](https://img.shields.io/badge/Academic_Year-2026-059669?style=for-the-badge)

[![Frontend](https://img.shields.io/badge/Explore-Frontend-818cf8?style=for-the-badge&logo=github)](https://github.com/fusion5-labs/fusion5-frontend-stagelink)
[![Backend](https://img.shields.io/badge/Explore-Backend-0891b2?style=for-the-badge&logo=github)](https://github.com/fusion5-labs/fusion5-backend-stagelink)
[![Demo](https://img.shields.io/badge/Frontend_Demo-Vercel-0f172a?style=for-the-badge&logo=vercel)](https://stagelink-kohl.vercel.app/)

</div>

## 📖 About StageLink

An organizer planning a concert can find a band, rent a sound system and negotiate quotes with both providers in **StageLink**. Artists publish portfolios and gig packages, while equipment providers manage stock and reservations. Administrators review verification requests and help resolve disputes.

## 🌟 Core Pillars

| Pillar | Frontend experience | Backend services |
| --- | --- | --- |
| 🎭 Talent & gear | Artist discovery, portfolios, rental listings and provider dashboards | Catalog search, profiles, listings, inventory and availability |
| 💬 Booking & negotiation | Event planning, booking chat, quotations and counteroffers | Booking state transitions, reservations, versioned quotes and Socket.IO updates |
| 💳 Payments & settlement | Checkout, milestone tracking and payment administration | Payment orders, provider integrations, refunds, payouts and reconciliation |
| 📑 Media & documents | Portfolio uploads, booking documents and support interfaces | Private storage, media processing and authorized document downloads |
| 🤖 AI assistance | Listing suggestions, recommendations and administrative AI tools | Internal FastAPI service, configured model providers, embeddings and usage controls |

## 📦 Engineering Repositories

| Repository | Responsibility | Technology |
| --- | --- | --- |
| [**fusion5-frontend-stagelink**](https://github.com/fusion5-labs/fusion5-frontend-stagelink) | Web application, role dashboards, interactive discovery, booking and checkout interfaces | React 19, Vite 8, TypeScript, Tailwind CSS 4, Framer Motion and Three.js |
| [**fusion5-backend-stagelink**](https://github.com/fusion5-labs/fusion5-backend-stagelink) | REST API, real-time services, background jobs, data persistence and internal AI | Node.js 24, NestJS 12, Prisma 7, PostgreSQL 17, Redis, BullMQ, Socket.IO and Python FastAPI |
| [**.github**](https://github.com/fusion5-labs/.github) | Organization profile and shared project overview | GitHub Markdown |

[Frontend workflows](https://github.com/fusion5-labs/fusion5-frontend-stagelink/actions) · [Backend workflows](https://github.com/fusion5-labs/fusion5-backend-stagelink/actions)

[![Backend CI](https://github.com/fusion5-labs/fusion5-backend-stagelink/actions/workflows/backend.yml/badge.svg?branch=main)](https://github.com/fusion5-labs/fusion5-backend-stagelink/actions/workflows/backend.yml)

## 🎭 Five User Personas

| Persona | Main journey |
| --- | --- |
| **👤 Visitor** | Explore public listings, discover artists and equipment, then register |
| **🎟️ Customer / Organizer** | Plan an event, save listings, request services, negotiate and manage bookings |
| **🎸 Artist** | Manage a profile, portfolio, gig packages, availability and incoming work |
| **🔊 Equipment renter** | Manage storefronts, equipment/venue listings, stock, reservations and inspections |
| **🛡️ Administrator** | Review verification, support, disputes, payments, analytics and AI operations |

## 🏗️ How the Platform Fits Together

```mermaid
flowchart TD
    Users[Visitors, customers, artists, renters and administrators] --> Web[React / Vite frontend]
    Web -->|REST and Socket.IO| API[NestJS backend API]
    Contracts[OpenAPI and TypeScript contracts] -.-> Web
    API -.-> Contracts
    API --> DB[(PostgreSQL / Prisma)]
    API --> Redis[(Redis)]
    API --> Storage[Private S3-compatible storage]
    API --> AI[Internal FastAPI service]
    Worker[BullMQ background worker] --> DB
    Worker --> Redis
    Worker --> Storage
    Worker --> Delivery[Mail and configured SMS providers]
```

The backend generates API contracts for frontend integration. Its worker handles background processing, while the internal AI service connects to explicitly configured model providers. The demo uses simulated payment flows. The backend supports Stripe test mode and the PayHere sandbox.

## 👥 Team Fusion-5 & Module Distribution

| Module | Index number | Member | Primary responsibility |
| --- | --- | --- | --- |
| **1** | **244107G** | **R S D P Kodikara** | Visitor & Customer Management — authentication, discovery, customer journeys, profiles, media, saved items and event briefs |
| **2** | **244148G** | **K J T M Pabara** | Artist & Talent Management — artist onboarding, portfolios, gig listings, packages and availability |
| **3** | **244049E** | **P D P Disanayaka** | Renter & Equipment Marketplace — storefronts, equipment/venue listings, specifications and inventory |
| **4** | **244076H** | **M W N Hesitha** | Booking, Real-Time Chat & Payments — quotations, negotiation, booking lifecycle and payment integrations |
| **5** | **244077L** | **D J S Hettiarachchi** | Administration & Central AI — verification, support, disputes, analytics and AI services |

All five members share architecture decisions, integration and code review.

## 🚀 Start Exploring

- **Frontend:** follow the [web application README](https://github.com/fusion5-labs/fusion5-frontend-stagelink#readme) for installation, UI features and development commands.
- **Backend:** follow the [backend README](https://github.com/fusion5-labs/fusion5-backend-stagelink#readme) for the Docker stack, API documentation, environment setup and validation commands.
- **Detailed backend setup:** see the [service guide](https://github.com/fusion5-labs/fusion5-backend-stagelink/blob/main/docs/backend/README.md).
- **Implementation evidence:** see the [progress history](https://github.com/fusion5-labs/fusion5-backend-stagelink/blob/main/docs/backend/PROGRESS.md) and [completion backlog](https://github.com/fusion5-labs/fusion5-backend-stagelink/blob/main/docs/backend/StageLink-Completion-Backlog.md).

Use each repository's own runtime versions and package manager. The frontend and backend have separate dependency lockfiles and development commands.

## 🧪 Engineering & Collaboration

Work on feature branches and open pull requests against the relevant repository's `main` branch. Run the checks documented by that project before merging.

For backend changes, preserve applied migrations, add new migrations for schema changes, and regenerate API contracts after route or schema updates. StageLink UI changes also require the corresponding Figma screens and interaction flows to be updated.

The backend CI covers TypeScript, Node tests, isolated integration services, migration redeployment, PostgreSQL backup/restore, contract generation, Python tests and Docker builds. Workflow links above show the current results.

## 📚 Academic Context

| Detail | Context |
| --- | --- |
| Institution | Faculty of Information Technology, University of Moratuwa |
| Course | IN2901 — Software Development Project (2026) |
| Degree | BSc (Hons) in Information Technology |
| Team | Fusion-5 · Group 6 |
| Academic supervisor | Mr. P K K N S Jayathilake |
| Industry partner | 99x |

## 📄 Attribution

Designed and developed by **Team Fusion-5** for the University of Moratuwa software development project. Refer to each repository and its dependencies for applicable reuse and license information.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b0f19,30:171d32,70:27214e,100:0b0f19&height=100&section=footer&text=StageLink%20%7C%20Team%20Fusion-5&fontSize=22&fontColor=e2e8f0&fontAlignY=68" width="100%" alt="StageLink — Team Fusion-5"/>

</div>
