# Radar Meseriași

Local services marketplace for construction and home repair.

Radar Meseriași connects homeowners with nearby craftsmen
(electricians, plumbers, builders, installers) using a location-based system.

## Vision

Make finding reliable craftsmen as easy as detecting objects on a radar.

## Problem

Homeowners struggle to find trusted craftsmen quickly.
Craftsmen lose work because they don't see nearby job opportunities.

Local service discovery is still fragmented:
- recommendations are inconsistent
- response times are slow
- trust is hard to establish
- nearby demand and nearby supply often miss each other

## Solution

Radar Meseriași acts as a local detection system:
homeowners publish jobs, craftsmen nearby can respond instantly.

The platform is designed to reduce friction on both sides:
- homeowners can describe a need fast
- craftsmen can discover relevant local jobs
- both sides can communicate in one place
- trust can be built through identity, history, and reviews

## Core Features

- Local job posting
- Craftsman discovery
- Messaging system
- Reviews and trust system
- SMS verification (Twilio)
- Secure authentication
- Location based matching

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

## Security Principles

- Row Level Security
- Secure API routes
- OTP phone verification
- CSP headers
- Input validation

The platform is being built with security as part of product design, not as an afterthought.

## Architecture Overview

High-level system structure:

```text
Client (Next.js)
        ↓
API Routes
        ↓
Supabase (Postgres + Auth + RLS)
```

At a high level:
- users interact through a web application
- application routes handle business logic and validation
- Supabase manages authentication, persistence, and database access policies

More details are available in [docs/architecture.md](./docs/architecture.md).

## Repository Guide

- [Architecture](./docs/architecture.md)
- [Technology Stack](./docs/stack.md)
- [Security Overview](./docs/security.md)
- [Demo Script](./docs/demo-script.md)
- [Investor FAQ](./docs/faq.md)

## Development Model

AI-assisted engineering workflow:

- Codex (implementation)
- Claude (architecture & review)
- Gemini (adversarial security review)

This workflow is used to improve speed while preserving review discipline and explicit verification.

## Status

MVP in development.

Current focus:
- reliable core marketplace flows
- secure authentication
- messaging and trust primitives
- launch readiness

## Future Roadmap

- beta launch
- local liquidity
- craftsman professional tools
- regional expansion

## Demo Use

This repository can be used as a public showcase for:
- investor conversations
- partner introductions
- technical overview sharing
- architecture walkthroughs without exposing private code

## Repository Scope

This public repository is documentation only.
It does not contain private application source code, credentials, deployment configuration, or internal infrastructure details.
