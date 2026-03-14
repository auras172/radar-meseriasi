# Stack

## Frontend

### Next.js (App Router)

Why it was selected:
- modern full-stack React framework
- supports server-rendered and client-rendered flows
- good fit for authenticated product experiences
- flexible route-based architecture

What it enables:
- fast navigation
- structured page and route organization
- clear separation of UI and server concerns

### React

Why it was selected:
- component-driven development
- strong ecosystem
- good fit for interactive marketplace workflows

What it enables:
- reusable UI patterns
- form-heavy interactions
- responsive user flows across desktop and mobile

### TailwindCSS

Why it was selected:
- rapid UI iteration
- consistent styling system
- practical for MVP development speed

What it enables:
- fast visual changes
- maintainable design primitives
- compact styling workflow

## Backend

### Supabase

Why it was selected:
- combines authentication, database, and access control
- reduces infrastructure complexity for an MVP
- works well with modern web stacks

What it enables:
- managed auth
- PostgreSQL database access
- policy-based data protection
- fast iteration without building infrastructure from zero

### PostgreSQL

Why it was selected:
- mature relational database
- strong support for structured marketplace data
- good foundation for future analytics and operational reporting

What it enables:
- reliable storage for users, jobs, messages, and reviews
- structured relationships between marketplace entities
- transactional integrity

### Row Level Security (RLS)

Why it was selected:
- security close to the data layer
- strong control over who can read or modify which records
- useful for multi-actor marketplace systems

What it enables:
- homeowner-only and craftsman-only visibility rules
- conversation access boundaries
- defense-in-depth beyond application code

## Integrations

### Twilio SMS

Why it was selected:
- widely used communications platform
- appropriate for OTP and phone verification flows
- supports trust-building in identity-sensitive systems

What it enables:
- phone verification
- stronger anti-abuse controls
- better confidence in account ownership

### Stripe (planned)

Why it was selected:
- trusted payment infrastructure
- strong ecosystem and operational familiarity
- suitable for future monetization and transactional flows

Planned usage:
- platform payments
- future premium tools
- monetized service workflows

### Vercel

Why it was selected:
- deployment experience aligned with Next.js
- easy preview environments
- practical hosting model for rapid product iteration

What it enables:
- fast deployment cycles
- preview workflows
- simple hosting for a web-first product

## Stack Philosophy

The stack was chosen to balance:
- speed of execution
- product flexibility
- security discipline
- operational simplicity for an MVP stage company
