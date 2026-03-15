# Radar Meseriași

Digital infrastructure for local construction work.

[![Status](https://img.shields.io/badge/status-MVP%20testing-blue)](./docs/investor-one-pager.md)
[![Stack](https://img.shields.io/badge/stack-Next.js%20%7C%20Supabase%20%7C%20Postgres-black)](./docs/stack.md)
[![Security](https://img.shields.io/badge/security-RLS%20%7C%20OTP%20%7C%20Secure%20Routes-green)](./docs/security.md)

Radar Meseriași is built around a simple observation from the real construction market:
people are always looking for a reliable electrician, plumber, installer, or builder, but the process is still handled through phone calls, forwarded contacts, and inconsistent recommendations.

## The Problem

Finding reliable craftsmen for renovation or construction work is difficult.

The main issues are:
- trust
- reputation
- response time
- a fragmented local market

Property owners often do not know who is available nearby.
Craftsmen lose jobs because they hear about them too late or not at all.

## The Solution

Radar Meseriași connects property owners with nearby craftsmen.

The platform is designed around a few core ideas:
- a local job radar
- a reputation layer
- transparent communication
- future escrow and trust mechanisms

This is not about inventing a new behavior.
It is about giving an existing market a proper digital layer.

## How it Works

1. Owner posts a job
2. Local craftsmen see nearby work
3. Craftsmen send bids
4. Platform manages communication and reputation

## Screenshots

![Radar Meseriași homepage](./assets/screenshots/homepage.png)

## Architecture Overview

Radar Meseriași follows a marketplace model:
- owners create local demand by posting jobs
- craftsmen respond based on trade and local relevance
- the platform keeps communication and response history in one place

The trust layer is built through:
- account verification
- phone verification
- structured interactions
- future reviews and reputation signals

Security is treated as a core product requirement:
- Row Level Security at the data layer
- secure API routes
- OTP verification
- input validation
- CSP and defensive browser protections

## Technology Stack

### Frontend
- Next.js (App Router)
- React
- TailwindCSS

### Backend
- Supabase
- PostgreSQL
- Row Level Security (RLS)

### Integrations
- Twilio SMS
- Stripe (planned)
- Vercel deployment

## Why Now

Construction services remain highly fragmented, while user expectations for speed and reliability are much higher than they were a few years ago.

A digital trust layer can change how local service work is discovered, evaluated, and awarded.

## Current Status

- Product in development
- Marketplace architecture designed
- Security-first architecture
- Built with a modern web stack
- MVP in active testing before public launch

## Roadmap

- launch the first public beta
- validate local marketplace liquidity
- add stronger professional tools for craftsmen
- expand region by region after local demand/supply loops are proven

## Development Philosophy

- security before scale
- small, reviewable iterations
- evidence-based engineering
- clear trust boundaries between client, API, and database

## Founder

Aurăș Giulean  
30+ years in the construction and renovation industry.

Radar Meseriași comes from direct exposure to how local work is actually found, negotiated, and delivered in the field.

## Links

- LinkedIn: to be added
- Platform: [app.radarmeseriasi.ro](https://app.radarmeseriasi.ro/)
- Investor one-pager: [docs/investor-one-pager.md](./docs/investor-one-pager.md)
- Architecture: [docs/architecture.md](./docs/architecture.md)
- Stack: [docs/stack.md](./docs/stack.md)
- Security: [docs/security.md](./docs/security.md)

## Repository Scope

This is not the production repository.

This public repository is a project overview only.
It contains documentation, architecture, and product context.
It does not include private source code, secrets, deployment configuration, or internal infrastructure details.
