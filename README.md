# Nihal Arfain Ahmed

**Aspiring Robotics + AI Engineer**

Building robotics and software for problems I've seen firsthand: a gym renewal that took 15 days, a clinic queue where people couldn't tell whose turn was next, and a rover that taught me what changes when code meets hardware.

Robotics · Artificial Intelligence · Embedded Systems · Intelligent Agents

## About

I'm preparing for undergraduate study in robotics and AI, learning by building systems that have to work beyond a tutorial. My projects connect two interests: human-centered software that helps people act intentionally, and embedded hardware that senses and moves in the physical world.

My long-term direction is intelligent robotic systems—with reliable control, understandable reasoning, and clear boundaries around what automation is allowed to do.

## Start here

| Project | What I built | What you can review |
| --- | --- | --- |
| **APEX** | An ESP32 rover that I assembled, wired and drove manually. | [Engineering demo](https://github.com/Nihal786007/Apex/releases/tag/v5.0.0-rc1) · [Software test report](https://github.com/Nihal786007/Apex/blob/main/docs/BUILD_REPORT.md) |
| **LifeOS** | A personal operating system connecting goals, tasks, habits and focus sessions. | [Interactive sample-data demo](https://lifeos-real-demo.pages.dev/) · [Repository](https://github.com/Nihal786007/LifeOS) |
| **GymOS** | A Windows app for memberships, partial payments, balances and owner-sent reminders. | [Case study](https://github.com/Nihal786007/GymOS-Showcase) · [MIT source](https://github.com/Nihal786007/GymOS-Showcase/tree/main/source) |
| **Tokenify** | A QR-based walk-in queue for clinics that shows patients whose turn is next. | [Case study](https://github.com/Nihal786007/Tokenify-Showcase) · [Testing evidence](https://github.com/Nihal786007/Tokenify-Showcase/blob/main/TEST_REPORT.md) |

## Flagship projects

### [LifeOS](https://github.com/Nihal786007/LifeOS)

*A personal operating system for planning, execution, focus, reflection, and permissioned intelligent actions.*

**Problem:** Plans, daily work, and reflection often live in disconnected tools.

**What I'm building:** A connected workflow from Life Goals → Monthly Outcomes → Weekly Focus → Tasks, supported by a Daily Command Center, Habits, Analytics, Reviews, and timestamp-correct Focus Mode. Reality Mirror compares intended priorities with recorded attention rather than treating completed checkboxes as the whole picture.

**Engineering depth:**

- Canonical domain ownership, trusted execution engines, and account-scoped repositories.
- Supabase Auth/RLS and per-user PowerSync databases, with offline/reconnect and explicit adoption/recovery boundaries.
- Deterministic ATLAS Fact Core and validated citations; Memory remains non-citable context.
- Action + Permission Engine: strict candidate validation → proposal → explicit approval → trusted execution.
- Google Calendar reads and exact-payload-approved event creation, separate from LifeOS Tasks.
- Deterministic regression tests, separate Node/browser typechecking, and Light / Dark / System appearance.

**Status:** The public V2.6 demo is interactive and uses fictional, in-memory data. Try planning, tasks, habits and focus without signing in. It does not demonstrate live account sync, Calendar or hosted AI.

**Tech:** TypeScript · React · Vite · Tailwind CSS · Supabase · PowerSync · OAuth

[Explore the repository](https://github.com/Nihal786007/LifeOS)

<details>
<summary>See LifeOS — Daily Command Center and Reality Mirror</summary>

![LifeOS Daily Command Center](assets/lifeos-dashboard-light.jpg)

![LifeOS Reality Mirror setup](assets/lifeos-reality-mirror-light.jpg)

Real light-mode screenshots of an empty workspace. No personal account details, fabricated activity, or model-generated results are shown.

</details>

### [APEX](https://github.com/Nihal786007/Apex)

*A ground-up robotics platform focused on sensing, movement, embedded control, and future autonomous behavior.*

**Problem:** Understanding robotics requires integrating firmware, electronics, power, and physical behavior—not just running code.

**What I've built:** Assembled a four-wheel ESP32 rover and brought up its motor control, sensors and OLED in stages. After a motor driver overheated, I switched drivers and tested the drivetrain before adding more complexity.

**Evidence:** [0:46–0:56 in the engineering demo](https://github.com/Nihal786007/Apex/releases/tag/v5.0.0-rc1) shows earlier physical manual driving. V5 passed software checks and an ESP32 build. Physical line-following and obstacle avoidance are not yet verified.

**Tech:** ESP32 · C/C++ · Arduino · Motor control · Electronics

### [GymOS](https://github.com/Nihal786007/GymOS-Showcase)

*Offline-first membership and payment tracking for independent gyms.*

**Why I built it:** After my membership came due, the gym owner and I kept missing each other. It took 15 days to connect. I wanted an easier way to see who owed what and follow up.

**What it does:** An owner can record a partial payment, see the remaining balance, and open a prefilled WhatsApp reminder to review and send manually. The app also tracks membership plans and attendance and stores core records locally.

**Evidence:** GymOS 0.1.20 source is downloadable under MIT. The source passed 142 automated tests and a production build. Windows runtime checks used fictional data. The built installer is unsigned; installation on a separate protected Windows PC was not verified, and the EXE is not distributed publicly.

**Tech:** Electron · React · TypeScript · Node.js · SQLite

[Source and build instructions](https://github.com/Nihal786007/GymOS-Showcase/tree/main/source) · [MIT license](https://github.com/Nihal786007/GymOS-Showcase/blob/main/source/LICENSE)

### [Tokenify](https://github.com/Nihal786007/Tokenify-Showcase)

*A smartphone-first clinic queue management system inspired by real waiting-room problems in Mysuru, India.*

**Problem:** Patients in crowded clinics can struggle to know whose turn is next, while paper tokens and manual coordination create extra work.

**What I've built:** QR-based patient registration, session-based token queues, a doctor dashboard, clinic-specific authorization, and patient progress tracking in English, Kannada and Hindi.

**Engineering depth:**

- PostgreSQL transactions, clinic-scoped locking and unique constraints to prevent duplicate token numbers under concurrency.
- Supabase Auth, restricted RPC permissions and Row Level Security for multi-clinic isolation.
- Doctor Realtime event hints with polling fallback, patient visible-tab polling, and offline mutation safeguards.
- Browser-based token recovery, consultation session history, and shared local-to-cloud migration design.
- Local regression evidence: 38/38 functional tests and 100 concurrent registrations without duplicate token numbers.
- Hosted synthetic tests reported by the developer: 85 successful registrations after one retry, zero observed duplicate token numbers, and bidirectional clinic isolation checks. Hosted results were not independently rerun during the portfolio update.

**Status:** CP9 · v0.9.0 Release Candidate · Active development, pre-pilot. Final hosted verification is in progress; a controlled Mysuru clinic pilot is planned, not completed.

**Tech:** React · TypeScript · Vite · Node.js · Express · PostgreSQL · Supabase

[Explore the documentation-only showcase](https://github.com/Nihal786007/Tokenify-Showcase) · [Architecture](https://github.com/Nihal786007/Tokenify-Showcase/blob/main/ARCHITECTURE.md) · [Testing evidence](https://github.com/Nihal786007/Tokenify-Showcase/blob/main/TEST_REPORT.md)

<details>
<summary>See Tokenify — doctor dashboard and multilingual patient portals</summary>

![Tokenify doctor dashboard](https://raw.githubusercontent.com/Nihal786007/Tokenify-Showcase/main/assets/doctor-desktop.png)

| English | Kannada | Hindi |
|:---:|:---:|:---:|
| <img src="https://raw.githubusercontent.com/Nihal786007/Tokenify-Showcase/main/assets/patient-mobile.png" width="220" alt="English patient portal"> | <img src="https://raw.githubusercontent.com/Nihal786007/Tokenify-Showcase/main/assets/patient-kn.png" width="220" alt="Kannada patient portal"> | <img src="https://raw.githubusercontent.com/Nihal786007/Tokenify-Showcase/main/assets/patient-hi.png" width="220" alt="Hindi patient portal"> |

Sanitized local CP9 screenshots using synthetic data, not real clinical records. Tokenify's application source remains proprietary; this repository links only to its public engineering showcase.

</details>

## Current focus

- Developing LifeOS while preserving its data, evidence, and approval boundaries.
- Bringing Tokenify through final cloud verification before a controlled clinic pilot.
- Testing APEX in stages and documenting what the physical rover can do.
- Preparing GymOS for distribution while keeping the unsigned installer separate from the open-source release.
- Strengthening foundations in robotics, AI, embedded programming, and control.
- Preparing for undergraduate study in Robotics / AI.

## Engineering interests

Robotics · Artificial Intelligence · Embedded Systems · Autonomous Systems

Intelligent Agents · Human–Computer Interaction · Computer Vision · Control Systems

These are areas I'm working toward, not claims of mastery.

## Technical toolkit

| Area | Tools and experience |
| --- | --- |
| Application engineering | TypeScript, React, Vite, Tailwind CSS, Node.js, Express |
| Data and integration | PostgreSQL, SQLite, Supabase, PowerSync, REST APIs, OAuth |
| Embedded development | C/C++, ESP32, Arduino IDE, electronics and hardware troubleshooting |
| Development practice | Git/GitHub, deterministic tests, typed boundaries, iterative debugging |

I'm also strengthening Python alongside robotics and AI fundamentals.

## Engineering principles

- Architecture before shortcuts.
- Test before trust.
- Keep automated reasoning explainable and grounded.
- Require explicit approval for consequential actions.
- Build → test → learn → improve.


## Connect

Find my projects and reach out through [GitHub](https://github.com/Nihal786007).
