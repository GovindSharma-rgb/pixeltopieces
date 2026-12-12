<div align="center">
  <h1>PixelToPieces</h1>
  <p><em>An open-source web app for customising and ordering printed products, from business cards and letterheads to flyers and envelopes.</em></p>

  [![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg?style=for-the-badge)](CONTRIBUTING.md)
  [![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](docker-compose.yml)
</div>

---

## Tech Stack

- **Frontend (`apps/web`):** React, TypeScript, Vite, React Router, Tailwind CSS, Lucide React
- **Backend (`apps/api`):** Node.js, Express, TypeScript, Prisma, PostgreSQL, Redis, MinIO, MailHog, Sharp, PDFKit, Razorpay, Zod
- **Infrastructure:** Docker & Docker Compose

---

## Quick Start (Docker Compose)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/sabeenaviklar/pixeltopieces.git
   cd pixeltopieces
   ```

2. **Create your environment file:**
   ```bash
   cp .env.example .env
   ```

3. **Start all services:**
   ```bash
   docker compose up -d --build
   ```

4. **Run database migrations and seed the catalog (first run):**
   ```bash
   docker compose exec backend_api npx prisma migrate deploy
   docker compose exec backend_api npx prisma db seed
   ```

5. **Open the app:**
   - **Frontend:** http://localhost:13001
   - **Backend API:** http://localhost:13000
   - **MinIO Console:** http://localhost:19001
   - **MailHog Web UI:** http://localhost:18025

---

## Project Structure

- `apps/web` — React + Vite storefront & product configurator
- `apps/api` — Express API, Prisma schema/migrations/seed, pre-flight & imposition services
- `docker-compose.yml` — Full local stack (Postgres, Redis, MinIO, MailHog, API, Frontend)
- `docs/` — Architecture notes, specs, and development docs

---

## Contributing

Contributions are welcome! Check out [CONTRIBUTING.md](CONTRIBUTING.md) and open issues labeled `good first issue`.
