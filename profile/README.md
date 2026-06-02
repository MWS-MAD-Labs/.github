# MAD Labs by Millennia World School

**In-house software development for Millennia World School.**

MAD Labs builds digital systems that support learning, school operations, student wellbeing, performance management, and internal productivity across the MWS ecosystem.

We focus on practical, school-ready software: tools that help students learn, teachers act on better information, leaders make evidence-based decisions, and teams work more efficiently.

---

## What We Build

Our repositories cover core areas of school technology:

| Project                                                                  | Purpose                                                                                                                                                                     | Stack / Notes                                                                        |
| ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| [`reading-buddy`](https://github.com/MWS-MAD-Labs/reading-buddy)         | A modern K-12 e-library platform with reading progress, gamification, AI-powered quizzes, and role-based access for students, teachers, librarians, and administrators.     | Next.js, React, TypeScript, PostgreSQL, MinIO, Docker, Google Gemini / local RAG     |
| [`mws-proofpoint`](https://github.com/MWS-MAD-Labs/mws-proofpoint)       | A performance management dashboard built around evidence-based appraisal, hierarchy-aware workflows, approval chains, and transparent scoring.                              | Next.js, TypeScript, PostgreSQL, Prisma, NextAuth.js, MinIO, Tailwind CSS, shadcn/ui |
| [`mws-mtss-system`](https://github.com/MWS-MAD-Labs/mws-mtss-system)     | A Multi-Tiered System of Support platform for managing student support tiers, strategies, mentor assignments, review requests, dashboards, AI insights, and pilot feedback. | Express, MongoDB, React, Vite, Google OAuth, JWT                                     |
| [`mws-daily-checkin`](https://github.com/MWS-MAD-Labs/mws-daily-checkin) | A daily emotional check-in product for students and staff, including check-in flows, emotional history, patterns, dashboards, and aggregate reporting.                      | Express, MongoDB, React, Vite, Google OAuth, JWT                                     |
| [`.github`](https://github.com/MWS-MAD-Labs/.github)                     | Organization-level GitHub configuration and profile content.                                                                                                                | GitHub organization profile                                                          |

---

## Product Principles

We design software around the needs of a live school environment.

### Evidence over assumption

Systems should help users document, review, and act on reliable evidence rather than rely on vague impressions.

### Learning-first design

Digital tools should support instruction, reading, intervention, reflection, and student growth rather than add unnecessary operational friction.

### Role-aware access

Students, teachers, librarians, administrators, managers, supervisors, and directors need different views, permissions, and workflows.

### Self-hostable where practical

Several systems are designed with Docker-based deployment and school-controlled infrastructure in mind.

### Integrated school workflows

Where products overlap, they should share authentication, user context, and deployment patterns to reduce duplication and maintenance burden.

---

## Technical Focus

MAD Labs primarily works across:

* Full-stack TypeScript and JavaScript applications
* Next.js and React frontends
* Express APIs
* PostgreSQL and MongoDB-backed systems
* Prisma-based data modeling
* Role-based access control
* Google OAuth / JWT authentication flows
* Docker and Docker Compose deployment
* S3-compatible storage through MinIO
* AI-assisted learning and analytics workflows
* GitHub Actions and deployment automation

---

## Current Focus Areas

* Digital reading and library engagement
* Evidence-based staff performance appraisal
* Student support and intervention workflows
* Emotional wellbeing check-ins
* School dashboards and operational visibility
* Internal productivity tools for the MWS community

---

## Organization

MAD Labs is part of **Millennia World School** and develops software for internal school needs, pilot programs, and operational improvement.

* Website: [madlabs.millenniaws.sch.id](https://madlabs.millenniaws.sch.id/)
* GitHub: [github.com/MWS-MAD-Labs](https://github.com/MWS-MAD-Labs)
* Contact: [madlabs@millennia21.id](mailto:madlabs@millennia21.id)

---

## Repository Guidelines

When contributing to MAD Labs repositories:

1. Keep project README files current.
2. Document environment variables through `.env.example`.
3. Avoid committing secrets or production credentials.
4. Prefer reproducible local development through Docker or documented setup steps.
5. Keep school-specific workflows explicit in the documentation.
6. Use clear commit messages and pull request descriptions.
7. Treat student, staff, and school data as sensitive by default.

---

## Built for MWS

MAD Labs exists to turn recurring school needs into maintainable software systems.

We build, test, deploy, and improve tools that help Millennia World School operate with better data, clearer workflows, and stronger learning support.
