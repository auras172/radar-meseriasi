# Radar Meseriași

Local marketplace for homeowners and trusted craftsmen in construction and home repair.

## Why it exists

Radar Meseriași did not start as a theory.
It comes from years of real work in construction, where the same problem appeared again and again:
people constantly asked for a good electrician, plumber, installer, or builder, and most of those requests were handled through scattered phone calls, forwarded messages, and personal recommendations.

That behavior already exists.
People already search locally and rely on trust.
Radar Meseriași is meant to give that behavior proper infrastructure:
- a place to publish work clearly
- a way for nearby craftsmen to see it quickly
- a structured way to respond, communicate, and build reputation

## What it does

Radar Meseriași connects homeowners with nearby craftsmen for local repair, installation, and construction work.

In simple terms:
- a homeowner publishes a job
- relevant craftsmen discover it
- both sides can communicate in one place
- the platform supports identity, trust, and follow-through

## Core product flows

- Homeowner posts a job with the relevant details.
- Nearby craftsmen discover available work in their area.
- Craftsmen respond to opportunities that match their trade.
- Homeowner and craftsman continue through messaging, trust signals, and response history.

## Technology stack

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

## Security principles

- Row Level Security for data access boundaries
- Secure API routes with server-side validation
- OTP phone verification
- Input validation on user-facing flows
- CSP headers and defensive browser protections

Security is treated as a platform requirement, not as a post-launch add-on.

## Current status

MVP in active testing before public launch.

Current focus:
- stable core marketplace flows
- secure authentication and verification
- messaging and trust basics
- launch readiness

## Future direction

- stronger professional tools for craftsmen
- deeper local liquidity in target markets
- better operational workflows for homeowners
- regional expansion after the local loop is proven

## Repository scope

This public repository contains documentation only.
It does not include private source code, secrets, deployment configuration, or internal infrastructure details.
