# MARS Portal (`mars-portal-ui`)

A modular, high-performance merchant analytics and reporting portal built with **React (SPA)** and a **Node.js / Express Backend-for-Frontend (BFF)** inside an **Nx monorepo** using **Feature-Sliced Design (FSD)** and **Server-Sent Events (SSE)** for real-time reporting updates.

---

## Architecture Overview

- **Nx Monorepo + Feature-Sliced Design (FSD):** Cleanly separates domain features, shared UI components, and data/BFF layers to prevent circular dependencies.
- **React SPA:** Modular, responsive single-page application with clean state management and fast client-side rendering for high-frequency analytics dashboards.
- **Node.js / Express BFF & Server-Sent Events (SSE):** Aggregates backend services in a dedicated Express BFF layer and streams live reporting updates over SSE with clean reconnection and teardown on route/view unmount.
- **Serving & CI/CD:** Built for static SPA serving behind **Nginx** reverse proxy and automated CI/CD pipelines.

---

## Tech Stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS / SCSS
- **Backend (BFF):** Node.js, Express.js, REST APIs
- **Architecture:** Nx Monorepo, Feature-Sliced Design (FSD)
- **Real-Time:** Server-Sent Events (SSE)
- **DevOps:** Nginx, CI/CD, Git
