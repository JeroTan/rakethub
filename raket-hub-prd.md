# Product Requirements Document: RaketHub

**Version**: 1.0
**Date**: 2026-05-05
**Author**: Sarah (Product Owner)
**Quality Score**: 100/100

---

## Executive Summary

RaketHub is a zero-commission, hyperlocal service marketplace designed for Filipino neighborhoods, leveraging cultural values of *diskarte* (resourcefulness) and *bayanihan* (communal unity). It eliminates traditional gig-economy friction by enabling pseudonymous participation, decentralized offline payments, and community-driven trust via the "Suki" system. Built on Cloudflare's edge stack (AstroJS + ElysiaJS + D1), RaketHub delivers instant loading even on slow connections while maintaining structural resistance to platform disintermediation. The monetization model relies on non-intrusive ads and a micro-subscription (₱30/month) to expand trusted contact limits—aligning sustainability with user value.

---

## Problem Statement

**Current Situation**: Filipino neighbors seeking local help face fragmented discovery (Facebook groups, word-of-mouth), trust barriers (mandatory ID uploads on global platforms), and commission fees that discourage small-scale *raket* participation.

**Proposed Solution**: A frictionless, pseudonymous, hyperlocal marketplace where:
- Customers post tasks visible only within a customizable radius (e.g., 3km)
- Workers discover opportunities without identity friction
- Payments happen offline or via personal e-wallets (no platform escrow)
- Trust is built through community "Suki" ratings, not bureaucratic verification

**Business Impact**:
- Target: 500+ active users across 10+ barangays by Month 3
- ≥70% of posted tasks receive ≥3 worker responses within 2 hours
- ≥3 active posts per barangay concurrently during MVP
- At 5% Suki conversion (25 users × ₱30/mo), projected revenue = ₱750/mo; with Cloudflare free/low-tier infra (~₱500/mo), the model becomes self-sustaining at 500-user scale

---

## Success Metrics

**Primary KPIs:**
- **Active Users**: 500+ unique users with ≥1 task interaction/week by Month 3
- **Task Engagement**: ≥70% of posts receive ≥3 worker responses within 2 hours
- **Suki Conversion**: ≥5% of active users subscribe to expand trusted contacts (₱30/mo)
- **Neighborhood Density**: ≥3 active posts per barangay concurrently during MVP

**Validation**:
- Metrics tracked via anonymized event logging in Cloudflare Workers
- Weekly dashboard review by single admin; monthly stakeholder report
- A/B test notification timing for task expiration to optimize completion rates

---

## User Personas

### Primary: Kapitbahay (The Customer)
- **Role**: Neighborhood resident needing occasional help (repairs, errands, tutoring)
- **Goals**: Find trustworthy help quickly without sharing personal details upfront
- **Pain Points**: Fear of scams, commission fees, slow responses on existing platforms
- **Technical Level**: Intermediate (comfortable with mobile web, prefers simple flows)

### Secondary: Raketero (The Worker)
- **Role**: Local skilled neighbor offering services (handyman, tutor, delivery)
- **Goals**: Earn extra income flexibly without platform fees or ID bureaucracy
- **Pain Points**: High commission cuts, complex onboarding, unreliable payment systems
- **Technical Level**: Novice-to-Intermediate (needs intuitive, low-friction interface)

---

## User Stories & Acceptance Criteria

### Story 1: Post a "Raket" as Residente

**As a** Residente
**I want to** post a task with title, description, budget, and visibility radius
**So that** I can find nearby workers without revealing my exact location upfront

**Acceptance Criteria:**
- [ ] User can set radius (1km, 3km, 5km) during post creation
- [ ] Post appears only to workers within selected radius (verified via D1 Haversine query)
- [ ] User can choose pseudonymous alias (e.g., "Kuya Jun - Handyman") instead of real name
- [ ] Post auto-expires after 24h if not marked complete; user receives in-app banner + optional push notification 2h prior

### Story 2: Discover & Connect as Raketero

**As a** Raketero
**I want to** browse hyperlocal tasks matching my skills and initiate chat
**So that** I can earn income from neighbors without upfront identity verification

**Acceptance Criteria:**
- [ ] Worker sees only tasks within their service radius (calculated via D1 Haversine)
- [ ] Tasks can be filtered by array-based categories (e.g., `["plumbing", "electrical"]`)
- [ ] Chat initiates only after worker expresses interest; both parties see aliases until deal finalization
- [ ] Anonymous accounts capped at 5 posts/chats per 24h to prevent spam

### Story 3: Build Trust via Suki System

**As a** Residente or Raketero
**I want to** save trusted partners as "Suki" and rate completed tasks
**So that** I can build reliable neighborhood networks without platform intermediation

**Acceptance Criteria:**
- [ ] Users can save up to 10 Suki contacts for free; expansion requires ₱30/mo micro-sub
- [ ] After mutual "Mark Complete" confirmation (with haptic feedback modal), both parties prompted to rate
- [ ] Suki ratings display as community trust score (no numeric inflation; simple 3-tier: ⭐/⭐⭐/⭐⭐⭐)
- [ ] Expired/uncompleted tasks can be re-posted with one click or flagged for admin review

---

## Functional Requirements

### Core Features

**Feature 1: Hyperlocal Radius Feed**
- Description: Tasks visible only within user-defined geographic radius using D1 Haversine calculation
- User flow: Post creation → radius selection → D1 query filters → feed display
- Edge cases: User moves location mid-session; radius expansion fallback if no results
- Error handling: Graceful empty-state messaging; suggestion to expand radius

**Feature 2: Pseudonymous Chat Lifecycle**
- Description: In-app chat activates only after mutual interest; aliases shown until deal finalization
- User flow: Task view → "I'm Interested" → chat opens → mutual "Mark Complete" → rating prompt → chat archives
- Edge cases: Task expires mid-chat; one party unresponsive; dispute reporting
- Error handling: Auto-archive after 7 days of inactivity; report flow triggers soft-ban review

**Feature 3: Suki Monetization Engine**
- Description: Free tier allows 10 saved contacts; micro-subscription (₱30/mo) unlocks unlimited
- User flow: Save contact → counter displays (7/10) → prompt to subscribe at limit → Stripe/GCash webhook handling
- Edge cases: Subscription lapse; refund requests; multi-device sync
- Error handling: Graceful downgrade to 10-contact limit; clear reactivation path

### Out of Scope
- In-app payment processing or escrow services
- Government ID verification or KYC flows
- Multi-language support beyond English/Filipino (Phase 2)
- Native mobile apps (PWA-first approach for MVP)

---

## Technical Constraints

### Performance
- API response time < 200ms for radius-filtered queries (Cloudflare Workers edge caching)
- D1 Haversine queries: 500ms timeout fallback → auto-expand radius to 5km if latency exceeded
- AstroJS hybrid SSR ensures < 1.5s LCP on 3G connections

### Security
- Pseudonymity by default: real names/locations hidden until mutual chat acceptance
- Rate limiting: Anonymous accounts capped at 5 posts/chats per 24h
- Community reporting flow complies with Philippine Internet Transactions Act (RA 11967) "ordinary diligence" standard

### Integration
- **Cloudflare D1**: SQLite with math functions for Haversine distance calculation
- **Cloudflare Workers**: Zero cold-start serverless routing for ElysiaJS backend
- **Cloudflare Pages**: AstroJS frontend deployment with automatic cache invalidation

### Technology Stack
- Frontend: AstroJS (Cloudflare adapter), Tailwind CSS, Alpine.js for interactivity
- Backend: ElysiaJS with Cloudflare Worker adapter
- Database: Cloudflare D1 (serverless SQLite)
- Infrastructure: Cloudflare Workers (free/low-tier), Pages, D1, Queues (for notifications)
- Compatibility: Mobile-responsive PWA; Chrome, Safari, Firefox on Android/iOS; no IE support

---

## MVP Scope & Phasing

### Phase 1A: Core Discovery (Weeks 1-3)
- Hyperlocal radius feed with D1 Haversine filtering
- Anonymous task posting with alias support
- Basic chat activation on mutual interest
- Task expiration (24h) with notification flow

### Phase 1B: Monetization Engine (Weeks 4-5)
- Suki contact saving (free tier: 10 contacts)
- Micro-subscription integration (₱30/mo via GCash/Stripe)
- Ad placement framework (non-intrusive banner slots)

### Phase 1C: Trust & Safety (Weeks 6-7)
- Community reporting flow with soft-ban automation
- Single-admin moderation dashboard
- Suki rating system with 3-tier trust display

**MVP Definition**: A functional hyperlocal marketplace where neighbors can post/discover tasks pseudonymously, chat securely, and build trust via Suki—without payments, IDs, or commissions.

### Phase 2: Enhancements (Post-Launch)
- Push notification service (Cloudflare Workers + Firebase)
- Multi-language toggle (Filipino/English)
- Worker skill verification badges (optional, non-mandatory)

### Future Considerations
- Native mobile apps via Capacitor
- Barangay-level analytics dashboard for community organizers
- Integration with local government livelihood programs

---

## Risk Assessment

| Risk | Probability | Impact | Mitigation Strategy |
|------|------------|--------|---------------------|
| Low initial adoption in target barangays | Medium | High | Run lightweight pilot with 20-30 real users; leverage community champions for organic growth |
| Anonymous accounts used for spam/scams | Medium | Medium | Rate limiting (5 actions/24h); community reporting + soft-ban automation; admin review SLA < 24h |
| D1 Haversine queries exceed latency on edge | Low | Medium | 500ms timeout fallback → expand radius; pre-filter with bounding box; monitor via Cloudflare Analytics |
| Micro-sub conversion below 5% target | Medium | Low | A/B test pricing (₱20 vs ₱30); offer 7-day free trial; highlight Suki value in onboarding |
| Offline payment disputes damage trust | Low | High | Clear in-app disclaimer: "Payments handled privately"; rating system incentivizes honest completion |

---

## Dependencies & Blockers

**Dependencies:**
- Cloudflare D1 math function support for Haversine (confirmed available)
- GCash/Stripe webhook integration for micro-subscriptions (Phase 1B)
- Community champion recruitment for pilot barangays (pre-launch)

**Known Blockers:**
- None at PRD signoff; technical spike recommended for D1 Haversine performance validation before Phase 1A build

---

## Appendix

### Glossary
- **Raket**: Filipino slang for side hustle or small gig
- **Suki**: Trusted repeat customer/provider relationship in Filipino commerce
- **Barangay**: Smallest administrative division in the Philippines (neighborhood/village)
- **Soft Ban**: Temporary visibility restriction pending admin review (not account deletion)

### UX Micro-Interaction Specs
- **Expiration Notification**: In-app banner appears 2h before deadline; optional push if user enabled
- **Mark Complete Flow**: Modal with "Confirm Completion" button; mobile haptic feedback on tap; post-confirmation rating prompt slides up
- **Empty Feed State**: Friendly illustration + "Expand radius?" CTA + "Post your first raket!" prompt

### Technical Fallbacks
- **D1 Query Timeout**: If Haversine calculation >500ms, auto-expand search radius to 5km and log metric for optimization
- **Anonymous Rate Limit**: 5 posts/chats per 24h per device fingerprint; graceful messaging when limit reached
- **Chat Archive**: Auto-archive after 7 days of inactivity; re-activatable by mutual consent within 30 days

### References
- Philippine Internet Transactions Act (RA 11967) compliance guidelines
- Cloudflare D1 Documentation: SQLite math functions
- AstroJS Cloudflare Adapter Setup Guide
- ElysiaJS + Workers Integration Pattern

---

*This PRD was created through interactive requirements gathering with quality scoring to ensure comprehensive coverage of business, functional, UX, and technical dimensions. Culturally intentional for Filipino neighborhoods. 🇵🇭✨*