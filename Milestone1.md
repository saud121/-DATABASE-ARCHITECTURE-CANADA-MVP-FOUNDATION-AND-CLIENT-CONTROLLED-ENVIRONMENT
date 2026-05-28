# Phase 1 Database Schema — My Pathways Pro
###  DATABASE ARCHITECTURE, CANADA MVP FOUNDATION AND CLIENT-CONTROLLED ENVIRONMENT

> **Version:** 1.1 — For Client Review
> **Date:** May 28, 2026
> **Status:** DRAFT — Pending Client Approval
> **Client:** Tangeancy Inc. (Lee Clark)
> **Developer:** Saud Khan

---

## Schema Overview

The schema is organized into **6 domains** across **19 tables**:

| Domain | Tables | Purpose |
|---|---|---|
| **Core Pathway Data** | `countries`, `pathways`, `pathway_eligibility`, `pathway_documents`, `pathway_country_restrictions`, `pathway_sources` | Immigration pathway records, eligibility rules, required documents, country restrictions, source citations |
| **User System** | `users`, `user_profiles`, `user_consents` | User accounts, detailed profile data for matching, GDPR/PIPEDA-compliant consent tracking |
| **Recommendation Engine** | `match_results`, `recommendation_sessions` | Pathway scoring, eligibility gate results, match output, recommendation history |
| **Access & Billing** | `subscription_plans`, `user_subscriptions`, `subscription_events` | Tiered access control, subscription lifecycle, payment event logs |
| **Communication** | `email_preferences`, `email_log` | Layer 1 email alert preferences, delivery tracking, unsubscribe management |
| **Admin & Audit** | `admin_reviews`, `deletion_requests`, `audit_log` | Verification workflow, account deletion flow, immutable change tracking |

### Table Relationship Summary

```mermaid
erDiagram
    countries ||--o{ pathways : "has many"
    pathways ||--o| pathway_eligibility : "has one"
    pathways ||--o{ pathway_documents : "requires"
    pathways ||--o{ pathway_country_restrictions : "restricts"
    pathways ||--o{ pathway_sources : "cited by"
    pathways ||--o{ admin_reviews : "reviewed by"
    pathways ||--o{ match_results : "matched to"

    users ||--o| user_profiles : "has one"
    users ||--o| user_consents : "consents"
    users ||--o{ match_results : "receives"
    users ||--o{ recommendation_sessions : "requests"
    users ||--o| user_subscriptions : "subscribes"
    users ||--o| email_preferences : "configures"
    users ||--o{ email_log : "receives emails"
    users ||--o{ deletion_requests : "requests deletion"

    recommendation_sessions ||--o{ match_results : "contains"
    subscription_plans ||--o{ user_subscriptions : "purchased as"
    user_subscriptions ||--o{ subscription_events : "logs events"
```

### Table Count by Domain

| Domain | Count | Tables |
|---|---|---|
| Core Pathway Data | 6 | countries, pathways, pathway_eligibility, pathway_documents, pathway_country_restrictions, pathway_sources |
| User System | 3 | users, user_profiles, user_consents |
| Recommendation Engine | 2 | recommendation_sessions, match_results |
| Access & Billing | 3 | subscription_plans, user_subscriptions, subscription_events |
| Communication | 2 | email_preferences, email_log |
| Admin & Audit | 3 | admin_reviews, deletion_requests, audit_log |
| **Total** | **19** | |

---

## Enums & Types

> All enums are PostgreSQL custom types for type safety and query performance.

### Pathway & Data Enums

```sql
-- Pathway classification
CREATE TYPE pathway_category AS ENUM (
    'work',
    'study',
    'investment',
    'family',
    'humanitarian',
    'visitor',
    'citizenship',
    'other'
);

-- Stay duration type
CREATE TYPE stay_type_enum AS ENUM (
    'permanent',
    'temporary',
    'tied_to_employment',
    'tied_to_study',
    'seasonal'
);

-- Visa entry type
CREATE TYPE entry_type_enum AS ENUM (
    'single',
    'multiple',
    'unlimited'
);

-- Pathway operational status
CREATE TYPE pathway_status_enum AS ENUM (
    'active',
    'paused',
    'closed',
    'incomplete',
    'discontinued',
    'seasonal'
);

-- Data verification status
CREATE TYPE verification_enum AS ENUM (
    'unverified',
    'verified',
    'flagged',
    'outdated',
    'incomplete'
);

-- Education levels (ordered lowest → highest)
CREATE TYPE education_level_enum AS ENUM (
    'none',
    'high_school',
    'diploma',
    'bachelors',
    'masters',
    'doctorate'
);

-- Required document types
CREATE TYPE document_type_enum AS ENUM (
    'passport',
    'bank_statement',
    'insurance_proof',
    'criminal_record',
    'degree_certificate',
    'language_test',
    'job_offer_letter',
    'medical_exam',
    'photos',
    'birth_certificate',
    'marriage_certificate',
    'reference_letter',
    'tax_returns',
    'proof_of_funds',
    'other'
);

-- Country-of-origin restriction types
CREATE TYPE restriction_enum AS ENUM (
    'eligible',
    'excluded',
    'requires_visa',
    'visa_exempt'
);

-- Source citation types
CREATE TYPE source_type_enum AS ENUM (
    'official_government',
    'legal_firm',
    'news',
    'community',
    'internal'
);
```

### User & Access Enums

```sql
-- User roles
CREATE TYPE user_role_enum AS ENUM (
    'user',
    'admin',
    'super_admin'
);

-- User account status
CREATE TYPE account_status_enum AS ENUM (
    'active',
    'suspended',
    'pending_deletion',
    'deleted'
);

-- Subscription status
CREATE TYPE subscription_status_enum AS ENUM (
    'trial',
    'active',
    'past_due',
    'cancelled',
    'expired'
);

-- Subscription event types
CREATE TYPE subscription_event_enum AS ENUM (
    'trial_started',
    'upgraded',
    'downgraded',
    'renewed',
    'cancelled',
    'expired',
    'payment_succeeded',
    'payment_failed',
    'refunded',
    'reactivated'
);

-- Account deletion status
CREATE TYPE deletion_status_enum AS ENUM (
    'requested',
    'processing',
    'completed',
    'cancelled'
);
```

### Communication Enums

```sql
-- Email template types (Layer 1)
CREATE TYPE email_type_enum AS ENUM (
    'welcome',
    'profile_completion_reminder',
    'recommendation_ready',
    'subscription_confirmation',
    'subscription_cancelled',
    'payment_failed',
    'password_reset',
    'account_deletion_confirmation',
    'admin_notification'
);

-- Email delivery status
CREATE TYPE email_status_enum AS ENUM (
    'queued',
    'sent',
    'delivered',
    'bounced',
    'failed',
    'unsubscribed'
);

-- Email alert frequency
CREATE TYPE email_frequency_enum AS ENUM (
    'instant',
    'daily',
    'weekly',
    'monthly',
    'never'
);
```

### Audit Enums

```sql
-- Audit log actions
CREATE TYPE audit_action_enum AS ENUM (
    'INSERT',
    'UPDATE',
    'DELETE'
);
```

### Enum Summary

| Category | Enum Count | Total Values |
|---|---|---|
| Pathway & Data | 8 | 38 |
| User & Access | 5 | 22 |
| Communication | 3 | 17 |
| Audit | 1 | 3 |
| **Total** | **17** | **80** |

---

## Structural Decisions

### Why 19 Tables (Not Fewer)

The contract requires separate, auditable, query-friendly systems for pathways, users, matching, payments, emails, and admin review. A flatter schema would create:
- JSON blob fields that can't be indexed or queried efficiently
- Mixed concerns that make RLS (Row Level Security) policies impossible to enforce cleanly
- Audit trail gaps where changes to sub-entities can't be tracked independently

### Key Architectural Choices

| Decision | Rationale |
|---|---|
| **UUID primary keys** | Better for distributed systems, Supabase-native, prevents ID enumeration attacks |
| **Separate `pathway_eligibility` table** | Keeps human-readable text on `pathways` (e.g., "CAD $56,400/year") while storing machine-comparable values on `pathway_eligibility` (e.g., `min_income_usd: 42300.00`). The recommendation engine queries eligibility; the UI displays pathways. |
| **`pathway_documents` as separate rows** | Each pathway may require 3-15 documents. Normalizing avoids a JSON array that can't be filtered, counted, or joined. Enables queries like "which pathways don't require a criminal record check?" |
| **`pathway_country_restrictions` table** | Only stores exceptions (excluded or special-requirement countries), not all 195 × 41 combinations. Keeps the table small while enabling "can someone from Country X apply for Pathway Y?" queries. |
| **`user_consents` separate from `user_profiles`** | Contract requires separate consent checkboxes for terms, marketing, and data storage with individual timestamps. Separating consents makes PIPEDA/GDPR compliance auditable and avoids coupling legal data with profile data. |
| **`recommendation_sessions` + `match_results`** | Each recommendation run is a session. The `profile_snapshot` (JSONB) freezes the user's profile at that moment, enabling "what changed since last time?" comparisons. Match results link to sessions, not directly to profiles. |
| **`subscription_events` log** | Contract requires "payment event logs or admin-visible status updates." The `user_subscriptions` table tracks current state; `subscription_events` tracks the full lifecycle history (upgrade → payment failed → renewed → cancelled). |
| **`email_log` table** | Contract requires "email status logging" and "unsubscribe" tracking. Every Layer 1 email (welcome, profile-completion, recommendation-ready) gets a delivery record. Enables "did this user receive their recommendation email?" audits. |
| **`deletion_requests` table** | Contract requires an "account deletion or deletion-request flow." Tracks the full lifecycle from request → processing → data purge → confirmation. Separate from `users` so the request record persists even after the user row is anonymized. |
| **PostgreSQL `text[]` arrays** for multi-value fields | Used for `application_method`, `guarantor_type`, `dependent_permit_type`, `language_type`, `blocking_criteria`. PostgreSQL-native, indexable with GIN, avoids unnecessary join tables for simple lists. |
| **`audit_log` is append-only** | No UPDATE or DELETE operations permitted. Partitioned by month for performance. Captures old/new values as JSONB for complete change history. |

### Canada MVP Pilot Configuration

- `countries` table will have a single row with `is_mvp_pilot = true` for Canada
- All 41 Canadian pathways are pre-loaded from our verified scraping pipeline
- `pathway_status` defaults to `'active'` — only verified pathways appear in recommendations
- `verification_status` defaults to `'unverified'` — admin must explicitly verify before pathways are user-facing
- Recommendation engine query: `WHERE pathway_status = 'active' AND verification_status = 'verified' AND country_id = <canada_id>`

---

## Security & Privacy Considerations

> [!CAUTION]
> The contract (Section 9) requires: *"Developer must design Phase 1 to minimize unnecessary collection, exposure, retention, and export of sensitive personal data."*

### Sensitive Fields Inventory

| Table | Sensitive Fields | Risk Level | Protection |
|---|---|---|---|
| `user_profiles` | `annual_income_usd`, `total_savings_usd` | **High** — Financial data | Column-level encryption at rest, RLS restricts to owner + admin |
| `user_profiles` | `has_criminal_record`, `has_medical_conditions` | **High** — Legal/medical | Column-level encryption, excluded from exports by default |
| `user_profiles` | `date_of_birth` | **Medium** — PII | RLS restricts to owner + admin |
| `users` | `email` | **Medium** — PII | Unique constraint, not exposed in public APIs |
| `user_consents` | All consent timestamps | **Medium** — Legal compliance | Immutable after acceptance, audit-logged |
| `match_results` | `eligibility_breakdown` | **Low** — Derived data | Contains profile-derived scores, RLS to owner |
| `recommendation_sessions` | `profile_snapshot` | **Medium** — Frozen PII copy | Contains point-in-time profile data, same RLS as profiles |
| `subscription_events` | `payment_provider_id` | **Low** — External reference | No card numbers stored; Stripe handles PCI compliance |

### Row Level Security (RLS) Policy Summary

```
users            → Users see only their own row. Admins see all.
user_profiles    → Users see only their own profile. Admins see all.
user_consents    → Users see only their own consents. Admins see all. No UPDATE on accepted consents.
match_results    → Users see only their own matches. Admins see all.
recommendation_sessions → Users see only their own sessions. Admins see all.
user_subscriptions → Users see only their own subscription. Admins see all.
email_log        → Users see only their own emails. Admins see all.
deletion_requests → Users see only their own requests. Admins see all.
pathways         → Public read for verified+active records. Admin write.
audit_log        → Admin read only. No user access. Append only.
```

### Data Minimization Rules

1. **No unnecessary fields collected** — Every `user_profiles` field maps to at least one eligibility gate or scoring factor
2. **No real user data in testing** — Contract Section 9 prohibits real data in demos/screenshots. Seed data uses synthetic profiles only
3. **Deletion flow purges PII** — When a deletion request is completed:
   - `user_profiles` fields are nullified
   - `users.email` is anonymized (hashed)
   - `users.account_status` set to `'deleted'`
   - `recommendation_sessions.profile_snapshot` is purged
   - `audit_log` and `deletion_requests` records are **retained** for legal compliance
4. **Admin views mask sensitive fields** — Admin dashboard shows `has_criminal_record: Yes/No` but never shows raw financial amounts unless explicitly expanded

### Compliance Alignment

| Regulation | Relevant Provisions | Schema Support |
|---|---|---|
| **PIPEDA** (Canada) | Consent, access, correction, deletion rights | `user_consents` with separate checkboxes; `deletion_requests` flow; `audit_log` for access tracking |
| **GDPR** (if EU users) | Right to erasure, data portability, consent granularity | Same as above + `profile_snapshot` purging; export function in Milestone 4 |
| **CASL** (Canada Anti-Spam) | Separate marketing consent | `user_consents.consent_marketing` separate from terms acceptance |

---

## Scaling Considerations

### Current MVP Scale (Phase 1)

| Entity | Expected Volume | Growth Rate |
|---|---|---|
| Countries | 1 (Canada) | +5-10 per future phase |
| Pathways | 41 (Canada) | +30-150 per country added |
| Users | 0-500 (MVP launch) | Depends on marketing |
| Match results | ~20 per user per session | Grows with users × sessions |
| Audit log | ~50-100 entries/day | Grows with all write operations |
| Email log | ~2-5 per user/week | Grows with users × email frequency |

### Tables That Will Grow Fastest

| Table | Growth Driver | Mitigation |
|---|---|---|
| `audit_log` | Every INSERT/UPDATE/DELETE across all tables | **Partitioned by month** on `created_at`. Old partitions can be archived to cold storage. |
| `match_results` | Every recommendation session generates 1 row per pathway scanned (41+ rows per session) | **Indexed** on `(user_id, pathway_id, created_at)`. Consider retention policy — archive sessions older than 12 months. |
| `email_log` | Every Layer 1 email creates a row | **Indexed** on `(user_id, email_type, created_at)`. Purge delivered records older than 6 months. |
| `subscription_events` | Every payment webhook creates a row | Low volume. No immediate concern. |
| `recommendation_sessions` | Each user request creates 1 session + `profile_snapshot` JSONB | JSONB snapshots are the largest payload. Consider compressing or referencing profile version instead of full copy. |

### Index Strategy

```sql
-- High-priority indexes for recommendation engine performance
CREATE INDEX idx_pathways_country_status ON pathways(country_id, pathway_status, verification_status);
CREATE INDEX idx_match_results_user ON match_results(user_id, created_at DESC);
CREATE INDEX idx_match_results_session ON match_results(session_id);
CREATE INDEX idx_eligibility_pathway ON pathway_eligibility(pathway_id);

-- User lookup indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_user_profiles_nationality ON user_profiles(nationality);

-- Admin/audit indexes
CREATE INDEX idx_audit_table_record ON audit_log(table_name, record_id, created_at DESC);
CREATE INDEX idx_admin_reviews_pathway ON admin_reviews(pathway_id, created_at DESC);
CREATE INDEX idx_email_log_user ON email_log(user_id, created_at DESC);

-- Country restriction lookups (critical for matching)
CREATE INDEX idx_restrictions_pathway ON pathway_country_restrictions(pathway_id);
CREATE INDEX idx_restrictions_country ON pathway_country_restrictions(country_id);

-- GIN indexes for array fields
CREATE INDEX idx_pathways_app_method ON pathways USING GIN(application_method);
CREATE INDEX idx_pathways_language ON pathways USING GIN(language_type);
```

### Multi-Country Scaling (Future Phases)

When expanding beyond Canada:
- `countries` table supports unlimited countries via `is_mvp_pilot` flag
- `pathways` are already scoped by `country_id` — no schema changes needed
- `pathway_country_restrictions` scales linearly (only exceptions stored, not all combinations)
- `recommendation_sessions.target_country_id` enables per-country filtering
- The recommendation engine query simply changes the country filter — no code restructure required

### Performance Boundaries

| Scenario | Estimated Query Time | Bottleneck |
|---|---|---|
| 1 user, 41 Canada pathways | < 50ms | None |
| 1 user, 500 global pathways | < 200ms | `pathway_eligibility` joins |
| 10,000 users, daily recommendations | ~5 min batch | `match_results` insert volume |
| 100,000 audit log rows | < 100ms with partition | Partition pruning |


