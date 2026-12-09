# MARS Portal (`mars-portal-ui`)

A modular, high-performance merchant analytics and reporting portal built with **Angular (Zoneless + Signals)** inside an **Nx monorepo** using **Feature-Sliced Design (FSD)**, **PrimeNG**, **SCSS**, and **Server-Sent Events (SSE)** for real-time reporting updates.

---

## Architecture Overview

- **Nx Monorepo + Feature-Sliced Design (FSD):** Cleanly separates domain features, shared UI components (`PrimeNG` + `SCSS`), and data/BFF layers to prevent circular dependencies.
- **Angular Zoneless + Signals:** Fine-grained reactive state updates without heavy Zone.js polling, keeping high-frequency analytics dashboards fast.
- **BFF Integration & Server-Sent Events (SSE):** Connects to Backend-for-Frontend (BFF) APIs and streams live reporting updates over SSE with clean reconnection and teardown on route/view unmount.
- **Serving & CI/CD:** Built for static SPA serving behind **Nginx** reverse proxy and automated CI/CD pipelines.

---

## Tech Stack

- **Framework:** Angular (Zoneless + Signals), TypeScript
- **Architecture:** Nx Monorepo, Feature-Sliced Design (FSD)
- **UI & Styling:** PrimeNG, SCSS
- **Real-Time & API:** Server-Sent Events (SSE), BFF REST APIs
- **DevOps:** Nginx, CI/CD, Git
