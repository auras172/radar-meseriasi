# Architecture

## Overview

Radar Meseriași is a local marketplace platform that connects homeowners with nearby craftsmen for construction and home repair jobs.

The architecture is designed around a simple model:
- the client presents a fast and accessible user experience
- server-side routes enforce validation and access control
- the database enforces ownership and visibility through Row Level Security

## Marketplace Model

The platform has two primary actor types:
- homeowner
- craftsman

A homeowner creates a job request.
A craftsman discovers relevant nearby work and responds.
The platform then supports communication and trust-building between both sides.

Core marketplace entities:
- users
- profiles
- jobs
- quotes or offers
- messages
- reviews

## High-Level Architecture

```text
Browser / Client
        ↓
Next.js Application
        ↓
Application Routes / Server Logic
        ↓
Supabase Auth + PostgreSQL + RLS
```

Supporting services:
- Twilio for SMS verification
- Vercel for deployment and hosting
- Stripe planned for future payment flows

## Event Flows

### 1. Job Posting Flow

1. A homeowner signs in or verifies identity.
2. The homeowner creates a new job with description and location context.
3. The request is validated by the application layer.
4. The job is stored in PostgreSQL.
5. Visibility rules determine which craftsmen can discover the job.

Purpose:
- create structured local demand
- make jobs discoverable by the right professionals

### 2. Craftsman Discovery Flow

1. A craftsman signs in and completes a profile.
2. The platform shows available jobs based on local relevance.
3. The craftsman reviews job details.
4. The craftsman can respond with interest, a message, or a quote depending on product flow.

Purpose:
- reduce lost opportunities
- improve matching speed between supply and demand

### 3. Messaging Flow

1. A homeowner and craftsman enter a conversation after a relevant interaction.
2. Messages are written through the application layer.
3. Access is controlled so only allowed participants can read or write in that conversation.
4. Message history remains tied to the relevant job or relationship context.

Purpose:
- keep negotiation and coordination inside the platform
- reduce leakage into fragmented off-platform communication

### 4. Authentication Flow

1. A user begins registration or sign-in.
2. Identity is verified through secure authentication primitives.
3. SMS verification can be used to confirm phone ownership.
4. A session is established for the authenticated user.
5. API routes and database policies enforce access based on that session.

Purpose:
- establish trust
- reduce spam and fake identities
- support marketplace accountability

## Data Responsibility Split

### Client
Responsible for:
- rendering the interface
- collecting user input
- presenting state and feedback

### Application Layer
Responsible for:
- validation
- authorization checks
- shaping safe responses
- orchestrating external integrations

### Database Layer
Responsible for:
- persistence
- ownership enforcement
- row visibility
- data integrity through policies and constraints

## Design Goals

The architecture is optimized for:
- local service discovery
- strong trust boundaries
- scalable marketplace operations
- clear separation between UI, application logic, and data access
