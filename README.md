<h1 align="center">
Next.js 16 Starter with PNPM, Tailwind v4+, and Docker
</h1>
<p align="center">
**Opinionated starter for Next.js 16 with Tailwind CSS and Docker.**
</p>

<img src="public/screenshot.png" alt="Next.js 16 Starter"  style="display: block; margin: 0 auto; border-radius: 10px; max-width: 90%;" />

## 📖 Overview

A minimal, practical starter template combining Next.js 16, Tailwind CSS, and Docker-ready configuration so you can iterate locally and deploy with containers or a serverless platform.


## Table of contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Quick start (local)](#quick-start-local)
- [Environment variables](#environment-variables)
- [Scripts](#scripts)
- [Docker](#docker)
- [Docker Compose (optional)](#docker-compose-optional)
- [Tailwind and CSS](#tailwind-and-css)
- [Production build & deployment](#production-build--deployment)
- [Recommended additions](#recommended-additions)

---

## Features

- Next.js 16 project structure and recommended defaults
- Tailwind CSS set up with PostCSS
- Dockerfile for producing production images
- docker-compose example for local containerized development
- Example .env handling and recommended scripts
- Small, opinionated set of npm scripts to get started quickly

---

## Prerequisites

- Node.js 18+ (LTS)
- npm or yarn
- Docker (for container workflows)
- (Optional) Docker Compose

---

## Quick start (local)

1. Clone the repo
  ```bash
   git clone https://github.com/varendev/nextjs-16-tailwind-dockeer.git
   cd nextjs-16-tailwind-dockeer
  ```
2. Install dependencies
  ```bash
   npm install
   # or
   yarn install
  ```
3. Start the development server
  ```bash
   npm run dev
   # or
   yarn dev
  ```
Open http://localhost:3000

---

## Environment variables

Create a `.env` (or `.env.local`) in the project root for local secrets/configuration. Example `.env.local`:

NEXT_PUBLIC_API_URL=https://api.example.com
NEXT_PUBLIC_ANALYTICS_ID=G-XXXXXXXXXX
PORT=3000

Notes:
- Do not commit `.env*` files containing secrets. Add them to `.gitignore`.
- Variables prefixed with `NEXT_PUBLIC_` are exposed to the browser by Next.js.

---

## Scripts

Common npm scripts you should find / add in package.json:

- npm run dev — Start Next.js in development mode
- npm run build — Build production application
- npm run start — Start the production server (after build)
- npm run lint — Run linters (if configured)
- npm run format — Format code (if Prettier configured)

Adjust package.json as needed for your tooling (TypeScript, ESLint, Prettier).

---

## Docker

A production-ready Dockerfile is included (or expected). Example usage:

Build the image:

docker build -t nextjs-16-tailwind-dockeer .

Run the container (exposes port 3000):

docker run -p 3000:3000 --env-file .env -d nextjs-16-tailwind-dockeer

Notes:
- Use a multi-stage build (install, build, serve static) for smaller images.
- Ensure NODE_ENV=production and proper build step inside the image.

Example minimal Dockerfile pattern:

1) Use node:18-alpine
2) Copy package*.json and install dependencies
3) Copy source, run npm run build
4) Use a small runtime (node:18-alpine) to run npm start or serve the .next output

---

## Docker Compose (optional)

If you use docker-compose, a simple docker-compose.yml can look like:

version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    env_file:
      - .env
    volumes:
      - .:/app
    command: npm run dev

Use volumes for local development to enable hot reload; for production remove the volume and set the start command to `npm start`.

---

## Tailwind and CSS

Tailwind is expected to be configured via `tailwind.config.js` and PostCSS (postcss.config.js). Common steps:

1. Install tailwindcss, postcss, autoprefixer
2. Add Tailwind directives to your global CSS (e.g. globals.css):

@tailwind base;
@tailwind components;
@tailwind utilities;

3. Configure purge/content paths in tailwind.config.js to include app and pages/components directories to remove unused styles in production.

After changing Tailwind config, rebuild the app to reflect changes.

---

## Production build & deployment

- Build locally:

  npm run build
  npm start

- Vercel:
  This repo is compatible with Vercel — connect the repo, set environment variables, and deploy.

- Container registry:
  Build and push your Docker image to your registry, then deploy to your cloud provider (AWS ECS, GCP Cloud Run, DigitalOcean Apps, etc).

- Static export (if your app is compatible):
  npm run build && npm run export (configure next.config.js accordingly)

---

## Recommended additions

- TypeScript (if not already present)
- ESLint + Prettier configuration
- Unit & integration tests (Vitest / Jest + React Testing Library)
- CI workflow (GitHub Actions) for lint/build/test
- Secrets management for CI & production (GitHub Secrets, Vault, etc.)
- Health checks and monitoring for production containers
