# HowToSell Server V2 — Engineering Roadmap (25+ Hours Planned Work)

This document details the planned engineering improvements and feature backlog for `Howtosell_server_V2`.

## 1. Automated Lead Scoring & Pipeline Stage Engine (~7 hours)
- [ ] Compute deterministic lead qualification scores (`0-100`) in `src/controllers/user.js` based on `investment`, `teamSize`, `role`, and `when` urgency.
- [ ] Extend `src/models/user.js` with pipeline stage history (`New`, `Qualified`, `Discovery Call Scheduled`, `Proposal Sent`, `Closed Won`, `Waitlist`).

## 2. Webhook Integrations & Calendar Booking Sync (~6 hours)
- [ ] Add signed webhook endpoints for Calendly / Cal.com to automatically transition leads to `Discovery Call Scheduled` when a consultation is booked.
- [ ] Add configurable Slack/Discord webhook notifications for high-tier (`€20,000+`) incoming applications.

## 3. Schema Validation, Rate Limiting & OpenAPI Specification (~6 hours)
- [ ] Add strict request validation middleware using `zod` for `/api/user/create`, `/api/user/waitlist`, and `/api/user/update/:userId`.
- [ ] Add IP-based rate limiting (`express-rate-limit`) on public intake and password-reset endpoints.
- [ ] Publish an OpenAPI 3.0 specification and interactive `/api/docs` endpoint.

## 4. Automated Jest + Supertest Integration Suite (~6 hours)
- [ ] Implement automated integration tests covering all scenarios in `POSTMAN_TEST.md` (10-field creation, missing field HTTP 400 rejection, waitlist opt-in timestamps, and admin status updates).
