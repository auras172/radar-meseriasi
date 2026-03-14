# Security

## Security Approach

Radar Meseriași is a trust-sensitive marketplace.
Security is treated as a product requirement because the platform handles:
- identity
- conversations
- job requests
- reputation signals
- future transactional workflows

The goal is to build trust boundaries early, not after scale problems appear.

## Row Level Security (RLS)

Row Level Security is a core principle of the platform architecture.

Why it matters:
- different users should not see each other’s private marketplace data
- access control should exist at the database layer, not only in application code

RLS helps enforce:
- homeowners only see what belongs to them
- craftsmen only access the records they are allowed to access
- conversations remain visible only to valid participants
- private marketplace records are protected by policy

## API Security

The application layer is responsible for secure request handling.

Key principles:
- validate all inputs
- avoid trusting user-supplied actor identifiers
- derive user identity from the active session
- return safe error responses
- avoid exposing internal system details

API route design focuses on:
- authenticated access where required
- explicit authorization
- safe server-side business logic
- minimal data exposure in responses

## SMS Verification

Phone verification supports marketplace trust.

Why it matters:
- reduces low-quality signups
- increases confidence that a real reachable user is behind an account
- improves accountability for marketplace behavior

SMS verification supports:
- OTP-based verification
- identity confidence
- anti-abuse measures in early-stage marketplace operations

Twilio is used as the SMS delivery provider.

## Marketplace Trust Model

Trust in Radar Meseriași is not only a UI concern.
It is built from multiple layers:

### Identity Layer
- authenticated accounts
- verified phone numbers
- profile ownership boundaries

### Interaction Layer
- structured job posting
- controlled messaging
- explicit user-to-user context

### Reputation Layer
- reviews
- historical interactions
- profile quality and completeness

### Platform Control Layer
- secure routes
- database access policies
- validation and abuse controls

## Security Principles

Core principles:
- least privilege
- defense in depth
- secure-by-default access
- clear separation between public and private data
- explicit trust boundaries

## Public Repository Scope

This public repository contains architecture and documentation only.
It does not include:
- private source code
- secrets
- environment variables
- internal deployment configuration
- sensitive operational details
