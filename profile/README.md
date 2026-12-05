# Kayron Labs

A two-person product studio building software with an AI-native workflow.
Every repository is developed with Claude Code as a core part of the team: written decision
records, project-level `CLAUDE.md` files, custom subagents, skills and guardrail hooks.

## What we are building

### EKS — Eğitim Koordinasyon Sistemi
A school management SaaS for the Turkish K-12 market: attendance, grades, homework, messaging,
calendar, forms and AI-assisted content for administrators, teachers, parents and students.

- **Mobile app:** React Native + Expo (TypeScript, strict)
- **School web panel** and **internal admin console:** React + Vite (TypeScript)
- **Backend:** Go (clean architecture), PostgreSQL with a separate database per school, Redis
- **Status:** in active development; tested internally on our own devices, not yet in production

→ [EKS showcase](https://github.com/kayron-labs/eks-showcase)

### Kayron Automation
An automation platform where workflows are described in plain language and Claude Code designs,
validates and deploys them to n8n — with Git as the single source of truth and guardrail hooks
that keep production safe.

→ [Kayron Automation showcase](https://github.com/kayron-labs/kayron-automation-showcase)

### Rack
One role-based mobile app for personal trainers and their clients: sessions, packages, cash
payments, homework, progress and messaging — with privacy enforced on the server.

- **Mobile app:** Expo SDK 58, React Native (New Architecture), TypeScript (strict)
- **Backend:** Supabase (Postgres + row-level security, Auth, Realtime, Edge Functions)
- **Status:** in early development

→ [Rack showcase](https://github.com/kayron-labs/rack-showcase)

### Kirkit (Kilim Grid)
A block-placement puzzle where you weave a kilim instead of clearing rows, built on our own
reusable mobile game engine (TypeScript, Phaser 4, Capacitor) with generated levels that are
proven solvable before they ship.

→ [Kirkit showcase](https://github.com/kayron-labs/kirkit-showcase)

## How we work

- **Decisions are written down.** Architecture Decision Records (ADRs) bind the code; a change
  that contradicts one needs a new ADR.
- **Claude Code is configured per repository.** Each repo carries its own `CLAUDE.md`, and the
  larger ones add subagents, skills and hooks for their domain.
- **Guardrails over trust.** Hooks block secrets in commits, pushes to `main` and unapproved
  production changes; humans make every merge decision.
- **Privacy by design.** Personal data, especially children's data, is masked before it reaches
  a language model, logs or notifications (KVKK).

Source code is private. The showcase repositories describe the products and how they are built.
