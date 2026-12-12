# ccc-three-data-frontend

Web UI for the **3-three-data** project (Cloud Computing Continuum course).

A Remix + Vite + Tailwind app that talks to the backend at `API_ADDRESS`. On Cloud Run it attaches a Google ID token, so it can call the private backend.

**Run locally:** `cp .env.example .env`, then run `npm install && npm run dev`.
**Container:** `docker build -t frontend .`

Related repos: [backend](https://github.com/The-European-Avengers/ccc-three-data-backend) · [terraform](https://github.com/The-European-Avengers/ccc-three-data-terraform)
