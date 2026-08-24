# Supplier Evidence Access Evidence Package Integrity Control Platform

## The Problem

Supplier evidence packages can be altered between preparation and release. Without manifest review, checksum verification, approval, and a release attestation, a recipient cannot prove package integrity.

## The Solution

This service governs package integrity from submission through manifest review, checksum verification, release approval, and attestation. It validates checksum algorithms, assigns distinct roles, and persists the audit lifecycle atomically.

## Live Demo and Tech Stack

Run `http://localhost:65002/health`. The service uses Node.js 22, Express 5, atomic JSON persistence, Vitest, and GitHub Actions.

## Local Setup and Run Instructions

```bash
npm install
npm test
npm start
```

Use `x-actor-id` and `x-actor-role` headers. The server binds to `0.0.0.0` for controlled LAN use.

## System Documentation

### System Architecture Diagram
```mermaid
flowchart LR
  O[Evidence owner] --> A[Express API]
  A --> D[Integrity domain]
  D --> J[Atomic JSON store]
```
### Entity-Relationship Diagram
```mermaid
erDiagram
  INTEGRITY_CASE ||--o{ AUDIT_EVENT : records
  INTEGRITY_CASE { string id string checksumAlgorithm string status }
  AUDIT_EVENT { string type string actorId string occurredAt }
```
### Data Flow Diagram
```mermaid
flowchart LR
  S[Submit] --> M[Manifest review] --> C[Checksum verification] --> A[Approval] --> R[Attestation]
```
### Use Case Diagram
```mermaid
flowchart TB
  O[Owner] --> S[Submit package]
  M[Reviewer] --> R[Review manifest]
  V[Verifier] --> C[Verify checksum]
  A[Authority] --> P[Approve release]
```
### Sequence Diagram
```mermaid
sequenceDiagram
  participant O as Owner
  participant A as API
  participant S as Store
  O->>A: Submit evidence package
  A->>S: Persist case and audit event
  S-->>A: Stored case
  A-->>O: Case identifier
```

## Owner

Created and maintained by Kholipha Ahmmad Al-Amin.

Software Engineer and AI Specialist

Founder and CEO of EquiSaaS BD

Principal Consultant at AR IT Consultancy

Full Stack Developer and SaaS Product Builder

### Official links

Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/

GitHub: https://github.com/kholipha-ahmmad-al-amin

LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin

X: https://x.com/al_amin5519

Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin

Instagram: https://www.instagram.com/kholipha.ahmmad.al.amin

## Ownership

This project was created and is maintained by Kholipha Ahmmad Al-Amin.
