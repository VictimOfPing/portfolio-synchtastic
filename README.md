# Synchtastic

![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=0B1220)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?style=for-the-badge&logo=supabase&logoColor=0B1220)
![Vercel](https://img.shields.io/badge/Vercel-Serverless-000000?style=for-the-badge&logo=vercel&logoColor=white)

Synchtastic is a production website and admin platform for a music synchronization and licensing agency serving film, TV, advertising, gaming, and brand clients.  
The project replaced a static online presence with a content-managed React application, license intake workflow, curated label/artist discovery, and a protected back office for operational follow-up.

**Live:** https://synchtastic.com  
**Sector:** Music licensing, synchronization, and entertainment services

## Project Preview

No production screenshots are committed in this repository, so the README uses the shipped brand asset as the visual preview.

<p align="center">
  <img src="public/logo.svg" alt="Synchtastic brand mark" width="360" />
</p>

## Tech Stack

| Layer | Tools |
| --- | --- |
| Frontend | ![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=0B1220) ![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white) |
| UI and motion | ![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3-06B6D4?logo=tailwindcss&logoColor=white) ![Framer Motion](https://img.shields.io/badge/Framer_Motion-11-0055FF?logo=framer&logoColor=white) ![GSAP](https://img.shields.io/badge/GSAP-3-88CE02?logo=greensock&logoColor=0B1220) ![Lucide](https://img.shields.io/badge/Lucide_React-icons-F56565) |
| Backend and data | ![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?logo=supabase&logoColor=0B1220) ![Supabase Auth](https://img.shields.io/badge/Supabase-Auth-3FCF8E?logo=supabase&logoColor=0B1220) ![Storage](https://img.shields.io/badge/Supabase-Storage-3FCF8E?logo=supabase&logoColor=0B1220) |
| API and delivery | ![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white) ![Resend](https://img.shields.io/badge/Resend-email-000000?logo=resend&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-Serverless-000000?logo=vercel&logoColor=white) |

## Key Features

- Public marketing site with dedicated routes for services, clients, record labels, contact, legal pages, and master license applications.
- Supabase-powered content management for editable hero, service, artist, client, footer, and page copy without redeploying the frontend.
- Master license application workflow that stores structured production details and sends operational email notifications.
- Protected admin area for contacts, license requests, content updates, client brands, record labels, and music genre data.
- Performance-oriented UI with lazy-loaded admin routes, client-side caching for admin data, animated page transitions, SEO metadata, sitemap, robots file, and a service worker.

## Architecture

The application is organized as a Vite React SPA with route-level pages in `src/pages`, reusable interface sections in `src/components`, data access modules in `src/lib`, shared hooks in `src/hooks`, and Supabase-facing types in `src/types`.

Supabase acts as the primary backend for authentication, PostgreSQL data, and content/media storage. Public forms write to Supabase tables, while Vercel serverless API routes in `api/` handle email delivery through Resend. The admin area is guarded by `AuthContext` and reuses cached data-access helpers to keep dashboard interactions responsive.

```text
src/
  components/       Reusable public and admin UI
  pages/            Public routes, legal pages, and admin screens
  contexts/         Supabase auth provider
  hooks/            Content loading and scroll behavior
  lib/              Supabase client, API helpers, caching, admin CRUD
  types/            Database-facing TypeScript interfaces
api/                Vercel serverless email endpoints
public/             Logos, fonts, audio previews, and static assets
```

## Results and Impact

- Delivered a live, mobile-responsive platform for Synchtastic's music licensing services at `synchtastic.com`.
- Turned license requests from unstructured inbound messages into a dedicated form and reviewable database records.
- Gave the internal team a private CMS-style admin flow for updating content, clients, labels, and catalog-facing data.
- Built the foundation for SEO-indexed service pages and discoverable label/artist content across the public site.

## Running Locally

```bash
npm install
npm run dev
```

Required environment variables:

```bash
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
RESEND_API_KEY=
VITE_RESEND_DOMAIN=
```

Production build:

```bash
npm run build
```

## Contact

- Live project: https://synchtastic.com
- Portfolio / agency: https://think-louder.com
- Project contact: connect@think-louder.com
- Licensing sender domain: licensing.synchtastic.com
