<div align="center">

<img src="LandingPage/favicon.svg" alt="BooyahHub Logo" width="80" height="80" />

# BooyahHub

**Enterprise Mobile Scrim Scheduling, Tournament Management & Automated Prize Distribution Platform**

[![Live Showcase](https://img.shields.io/badge/Web_Showcase-Live_on_Cloudflare-F38020?style=flat-square&logo=cloudflarepages&logoColor=white)](https://booyahhub.pages.dev)
[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=flat-square&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.11+-0175C2?style=flat-square&logo=dart&logoColor=white)](https://dart.dev)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_%26_Realtime-3ECF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com)
[![Firebase](https://img.shields.io/badge/Firebase-Cloud_Messaging-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com)
[![Platform](https://img.shields.io/badge/Platform-Android-34A853?style=flat-square&logo=android&logoColor=white)](https://www.android.com/)

[**Live Web Showcase**](https://booyahhub.pages.dev) &bull; [**System Architecture**](#-system-architecture) &bull; [**RBAC Matrix**](#-role-based-access-control-rbac) &bull; [**Getting Started**](#-getting-started) &bull; [**Engineering Team**](#-engineering-team)

</div>

---

## 📌 Executive Summary

**BooyahHub** is a production-grade, multi-tenant mobile platform built with **Flutter** and **Supabase** that centralizes the competitive mobile esports ecosystem. It automates tournament workflows by connecting competitive players, tournament organizers (scrim hosts), and platform administrators into a unified, real-time reactive infrastructure.

The platform eliminates manual operations across slot booking, payment slip verification, real-time match room pass distribution, and tournament prize claims.

---

## 🏗️ System Architecture

BooyahHub adopts a clean layered client architecture combined with a serverless reactive backend:

```mermaid
flowchart TD
    subgraph Client["Mobile Client Layer (Flutter / Dart)"]
        UI["Presentation Tier\n(User / Admin / Owner Views)"]
        Router["GoRouter (RBAC Navigation)"]
        Services["Domain Service Layer\n(Auth, Scrim, Payment, Notif)"]
        State["Reactive State & Cache (AppSession, AppRefresh)"]
        UI --> Router --> Services --> State
    end

    subgraph Gateway["Backend & Network Layer"]
        SDK["Supabase Dart SDK\n(PostgREST + Realtime WS)"]
        Edge["Supabase Edge Functions\n(Deno / TypeScript)"]
        FCM["Firebase Cloud Messaging (FCM)"]
    end

    subgraph Persistence["Storage & Database Layer"]
        PG[("PostgreSQL\n(RLS, Triggers, Views)")]
        Storage[("Supabase Object Storage\n(Payment Proofs, Avatars, Posters)")]
    end

    Services -->|REST / WebSocket| SDK
    SDK -->|CRUD & Subscriptions| PG
    SDK -->|Multipart Upload| Storage
    PG -->|Database Trigger Webhook| Edge
    Edge -->|Push Notification Protocol| FCM
    FCM -.->|Push Delivery| Client
```

---

## 🛡️ Role-Based Access Control (RBAC)

The application enforces granular authorization partitioned across three discrete organizational tiers:

| Domain Feature | User (Player / Team) | Admin (Host / Organizer) | Owner (Super Admin) |
| :--- | :---: | :---: | :---: |
| **Browse & Filter Scrim Tournaments** | Full Access | Full Access | Full Access |
| **Slot Booking & Proof Submission** | Write | — | — |
| **Access Verification QR Room Pass** | Verified Only | — | — |
| **Tournament Event Management** | — | Full (CRUD) | Auditing |
| **Payment Slip Validation & Approval** | — | Actionable | Auditing |
| **Match Scoring & Leaderboard Updates** | Read Only | Write | Auditing |
| **Prize Claim Processing & Transfer Proof** | Claim Request | Execution | Auditing |
| **Platform Financials & Revenue Metrics** | — | Subscription | Full Management |
| **Organizer Account & KYC Verification** | — | Self Request | Approval & Review |
| **Promotional Banner Management** | — | — | Full (CRUD) |

---

## ⚙️ Core Technical Highlights

- **Declarative Navigation:** Enforces route guard authentication and role verification through `go_router`.
- **Database Row-Level Security (RLS):** Secures all transactional records at the PostgreSQL engine level to prevent unauthorized cross-tenant read/write operations.
- **Serverless Event-Driven Push Pipeline:** Decouples notification dispatch via Supabase Database Webhooks invoking Deno Edge Functions and dispatching downstream payload via Firebase Cloud Messaging.
- **Optimistic UI & Cache Revalidation:** Integrates structured event buses (`AppRefresh`) to synchronize local cache states upon background network completion.
- **Storage Partitioning:** Isolated cloud buckets for user avatars, high-resolution tournament banners, and sensitive payment receipts with short-lived signed URLs.

---

## 📂 Repository Structure

```text
BooyahHub/
├── booyahhub/                        # Core Flutter Mobile Application
│   ├── lib/
│   │   ├── config/                   # Design system tokens, color palettes, and session manager
│   │   ├── data/models/services/     # Service implementations (Auth, Scrim, Payment, Notif, etc.)
│   │   ├── presentation/             # UI views partitioned strictly by user role
│   │   │   ├── auth/                 # Multi-role authentication & onboarding
│   │   │   ├── user/                 # Player portal (scrim feed, leaderboard, prize claim)
│   │   │   ├── admin/                # Organizer operations (events, verification, billing)
│   │   │   └── owner/                # Super admin dashboard (financials & organizer approvals)
│   │   ├── router/                   # Centralized routing and navigation guards
│   │   └── main.dart                 # Application entrypoint
│   └── pubspec.yaml                  # Project dependencies & asset declarations
├── LandingPage/                      # Static Promotional Landing Page (Cloudflare Pages)
│   ├── index.html                    # Responsive landing page with interactive app mockup
│   ├── style.css                     # Dark-gold esports design system
│   ├── animations.js                 # Micro-interactions, tilt physics, and build status modal
│   └── favicon.svg                   # Brand vector icon
├── supabase/
│   └── functions/                    # Serverless Edge Functions
│       └── send-push-notification/   # Automated notification delivery handler
├── supabase_functions.sql            # Stored procedures, triggers, and functions
└── supabase_realtime_publication.sql # Realtime replication publication configurations
```

---

## 🚀 Getting Started

### Prerequisites

- **Flutter SDK:** Version `3.11.0` or higher
- **Android SDK:** API Level 33+ (Android 13+)
- **PostgreSQL / Supabase:** Self-hosted instance or Supabase Cloud project

### Environment Configuration

1. Clone this repository:
   ```bash
   git clone https://github.com/tersiqo/BooyahHub.git
   cd BooyahHub
   ```

2. Initialize database schema:
   Execute [`supabase_functions.sql`](supabase_functions.sql) and [`supabase_realtime_publication.sql`](supabase_realtime_publication.sql) within your PostgreSQL console or Supabase SQL editor.

3. Update client credentials in [`booyahhub/lib/main.dart`](booyahhub/lib/main.dart):
   ```dart
   await Supabase.initialize(
     url: 'YOUR_SUPABASE_PROJECT_URL',
     anonKey: 'YOUR_SUPABASE_ANON_KEY',
   );
   ```

4. *(Optional — Push Notifications)* Place your `google-services.json` inside `booyahhub/android/app/`.

### Run Development Build

```bash
cd booyahhub
flutter pub get
flutter run
```

### Production Release Build

```bash
flutter build apk --release
```

---

## 👥 Engineering Team

| Profile | Member | Role | Core Responsibility |
| :---: | :--- | :--- | :--- |
| <img src="https://github.com/tersiqo.png" width="44" style="border-radius:50%" /> | **Tersiqo Alfarezel** | Full-Stack Mobile Engineer | Core architecture, multi-role auth, transactional booking, and prize distribution workflows |
| <img src="https://github.com/azariaamanda.png" width="44" style="border-radius:50%" /> | **Azaria Amanda** | Project Lead & Mobile Engineer | Project lifecycle management, tournament scheduling, and realtime leaderboard modules |
| <img src="https://github.com/clovr1.png" width="44" style="border-radius:50%" /> | **Keenan Aryasatya** | UI/UX & Frontend Specialist | Brand identity, showcase landing page, and responsive interfaces |
| <img src="https://github.com/RafifFarrelsyahFawwazka.png" width="44" style="border-radius:50%" /> | **Rafif Farrelsyah** | Backend & Mobile Engineer | User profile subsystem, data persistence, and database integrations |

---

<div align="center">
  <sub>Developed with standard software engineering practices for competitive esports &bull; <strong>BooyahHub</strong></sub>
</div>