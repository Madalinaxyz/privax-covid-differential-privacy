# Privax

**Private voices in a public crisis.**
A platform for anonymous vaccine side-effect reporting, with differential privacy built into every published number.

---

## Overview

Privax lets people report vaccine side effects anonymously, and lets the public see honest aggregate statistics that cannot be traced back to any individual. Privacy is enforced mathematically, through differential privacy, rather than by policy alone. Every number the platform publishes has calibrated noise added on the server before it is shown, so the overall patterns stay useful while no single person can be singled out.

This is a diploma project for the Faculty of Automatic Control and Computers, 2026.

---

## Motivation

Vaccines are one of the great successes of modern medicine, and keeping public trust in them strong depends on listening well to the people who receive them. Most everyday side effects are mild and short lived, but they are still worth recording, because good safety science grows from complete, honest data. Today a lot of that experience has nowhere to go: official registries focus on clinically confirmed cases, so the ordinary reports that would round out the picture are left out.

Privax closes that gap. It gives anyone a simple, anonymous way to contribute what they experienced, and protects every published number with differential privacy, a formal guarantee that an individual report can never be singled out. People can contribute freely, and researchers and the public get a fuller, more trustworthy picture in return.

---

## Key features

- **Anonymous reporting.** A report is never linked to the account that submitted it. Even the database cannot tell who wrote it.
- **Differential privacy on every public statistic.** The Laplace mechanism protects counts; randomized response protects categorical fields such as city and vaccine.
- **A live privacy dial.** An epsilon slider on every chart shows the privacy and accuracy trade-off in real time.
- **Two release channels.** A public channel that freezes each released number to resist averaging and differencing attacks, and a budgeted research channel for approved clinicians.
- **Role-based access.** Three roles (user, clinician, administrator); privileged roles are granted only by an administrator, never chosen at signup.

---

## Tech stack

- **Frontend:** React, Semantic UI, Leaflet
- **Backend:** Spring Boot (Java 21), Spring Security, Spring Data JPA
- **Database:** PostgreSQL 16 (via Docker)
- **Testing:** JUnit 5, Mockito, MockMvc, H2 (in-memory, test profile)

---

## Architecture

Three layers, one trusted boundary:

1. **Frontend (React)** renders the interface and talks only to the backend API.
2. **Backend (Spring Boot)** holds all logic, security, and the privacy mechanisms.
3. **Database (PostgreSQL)** stores the raw reports.

The frontend never touches the database. Every request goes through the API, and every number is made private in the backend service layer before it is returned. All trust lives in that service layer.

---

## Privacy design

- **Central differential privacy.** The server holds the true data and adds noise once, at release time. On a dataset of a few thousand reports this is far more accurate than noising each submission on the client, while the anonymity is kept safe by never linking a report to a person.
- **Two mechanisms.** The Laplace mechanism for numeric counts (noise scaled to the privacy parameter epsilon), and k-ary randomized response for categorical fields, calibrated so the output ratio matches the epsilon guarantee exactly.
- **Memoized public releases.** Each public number is drawn once and frozen, so repeating a query returns the same answer. There is nothing to average away and no second release to difference against.
- **Per-researcher budget.** The research channel returns fresh noise per query but charges a cumulative epsilon budget, and refuses further queries once it is spent.

---

## Getting started

### Prerequisites

- Docker
- Java 21
- Node.js 18+

### 1. Start the database

```bash
docker compose up -d
```

### 2. Start the backend (port 8080)

```bash
cd privax-api
./mvnw spring-boot:run
```

On first start the backend seeds the database with demo accounts, a set of synthetic reports, and blog content.

### 3. Start the frontend (port 3000)

```bash
cd privax-ui
npm install
npm start
```

Then open http://localhost:3000.

### Default credentials

| Username | Password | Role |
|---|---|---|
| `admin`  | `admin`  | ADMIN |
| `user`   | `user`   | USER  |
| `doctor` | `doctor` | USER with a pending clinician request |

Sign in as `admin` and approve the `doctor` account to grant the DOCTOR role, which unlocks the clinician report page and the research console.

---

## API overview

API docs are available at http://localhost:8080/swagger-ui.html when the backend is running.

**Public (no auth)**
- `POST /auth/authenticate`, `POST /auth/signup`
- `GET /api/side-effects/grouped` (counts by city, for the map)
- `GET /api/side-effects/symptom-stats` (DP-noised symptom prevalence)

**Authenticated**
- `POST /api/side-effects` (submit a report)

**Clinician (DOCTOR)**
- `POST /api/side-effects/clinician`
- `GET /api/research/side-effects/count` (budgeted, differentially private count)

**Admin**
- `GET /api/users`, `GET /api/users/pending`, `POST /api/users/{username}/approve|deny`

There is deliberately no endpoint that returns individual reports. Only differentially private aggregates are public.

---

## Testing

```bash
cd privax-api
./mvnw test
```

The suite covers the differential-privacy mechanisms, the per-researcher budget, and role-based access control, using unit and integration tests.

---

## Project structure

```
.
├── docker-compose.yml     # PostgreSQL database
├── privax-api/            # Spring Boot backend (Java 21)
└── privax-ui/             # React frontend
```

---

## Author

Mădălina-Ioana Băjenaru. Diploma project, Faculty of Automatic Control and Computers, 2026.
