# Hi, I'm Mohamed

**Founder and software engineer at [NebulaSynth LTD](https://nebulasynth.com)**, Mombasa, Kenya.

I design, build and run production software for businesses: web platforms, payments, billing, and the automation
around them. Most of my work since 2025 lives in the private repositories of the
[NebulaSynth](https://github.com/NebulaSynth) organization, so the contribution graph here only shows part of it.

## What I've built

**Multi-gateway payments engine.** One payment layer for M-Pesa (STK push, QR, C2B), Airtel Money, Flutterwave and
Stripe. Gateway adapters behind a common interface, verified public callbacks, idempotent settlement, automatic
matching of manual Pay Bill payments to invoices, and M-Pesa B2C payouts to clients we collect for.

**Social media publishing system.** Compose once, publish to Facebook, Instagram, Threads, LinkedIn, YouTube and
TikTok through each platform's API. Server-side OAuth with encrypted tokens, a lease-based worker with per-destination
status and safe retries, comment and metrics sync, and a no-login portal where clients approve their own posts.

**AI video pipeline.** Explainer and short-form videos generated from a brief, rendered on serverless GPU workers
(RunPod) with a local fallback, multilingual captions and voice-overs, and a queue that survives worker restarts.

**[Moto Log](https://bike.nebulasynth.com).** An installable, offline-first logbook for motorbikes: fuel, services,
repairs and expenses with GPS-tagged stations and mechanic shops, fuel efficiency (km/L) and spend charts, CSV and
Excel import, a catalogue of bikes common in Kenya, next-service suggestions with Discord reminders, and route
planning with fuel cost estimates that still opens offline.

Plus the parts that hold a business together: multi-tenant client accounts with tested data isolation, billing on
InvoiceNinja (quotes, invoices, recurring billing, PDF documents with traceable downloads), and the CI that keeps it
all honest.

## Independent projects (CS50 Web Programming, Harvard)

Built solo, each one specified, designed and finished by me.

- **[Library Management System](https://github.com/eduper1/LMS_python_React)** (capstone). Full-stack LMS with a Django
  REST Framework backend and a React + TypeScript frontend: cataloging, borrowing and returns, overdue fines paid by
  M-Pesa STK push, email verification, role-based access, and real-time chat and notifications over WebSockets.
  Built for PostgreSQL, Redis and Cloudflare R2 media storage, with Docker Compose for local runs.
- **[Network](https://github.com/eduper1/network)**. A Twitter-like social network in Django and JavaScript: posts,
  follows, likes, in-place editing and pagination, with model tests run by GitHub Actions.
- **[Mail](https://github.com/eduper1/MAIL)**. A single-page email client in JavaScript that sends, receives,
  archives and replies to mail through a Django JSON API.
- **[Commerce](https://github.com/eduper1/E-commerce-Django)**. An eBay-style auction site in Django: listings,
  bidding, comments, watchlists and categories.

## Stack

`Python` · `Django REST Framework` · `TypeScript` · `Next.js` · `React` · `Tailwind CSS` · `PostgreSQL` · `Redis`
· `Docker` · `GitHub Actions` · `Linux`

Also: `Java`, `JavaScript`, `SQL`, `HTML/CSS`.

## Languages

English, Swahili, Somali and Arabic.

## Contact

- Work: [nebulasynth.com](https://nebulasynth.com) · [sales@nebulasynth.com](mailto:sales@nebulasynth.com)
- X: [@sirus_click](https://x.com/sirus_click)

The other public repositories below are earlier learning and practice projects (Python, Django, Java, JavaScript).
