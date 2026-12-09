# Methods this skill covers

Short definitions of the master-index methods this skill owns, and how it applies each one.

## Tracking plan / UTMs / server-side tracking

The written spec of events, fields, naming, UTM conventions and where each is collected (browser or server). Applied from business questions, reconciled with the system of record, with deduplication and consent.

## First-party data / CDP

Data the business collects directly (orders, emails, survey answers), and a customer data platform that unifies it if needed. Applied with consent, minimisation, and a CDP only when the stack requires one.

## Canon Frameworks: Tracking Plan

Operational playbooks from marketing canon that complement the methods above and [tracking-guide.md](tracking-guide.md).

### 1. Analytics Data-Quality and Backend Order Reconciliation Audit

- **Source:** Brian Clifton (*Successful Analytics*)
- **Core rule / steps / formula:**
  Run a 6-point data-integrity audit before trusting any analytics report or ROAS calculation:
  1. **Backend order reconciliation:** Compare GA4/analytics purchase counts and revenue against backend ERP, Stripe, or Shopify orders. Variance must stay within `<= 5%-10%` and any gap must have a documented cause.
  2. **Cross-domain and referral exclusions:** Verify cross-domain session stitching and exclude payment gateways (such as `paypal.com` or `stripe.com`) so checkouts do not trigger self-referrals.
  3. **Internal and bot filtering:** Exclude office, agency, QA, and known bot traffic from production reporting views.
  4. **UTM governance:** Audit UTM casing and naming conventions so `(not set)` and `Unassigned` traffic stays below `5%`.
  5. **PII scrubbing:** Verify no emails, phone numbers, or personal identifiers leak into URLs or event payloads.
  6. **Transaction deduplication:** Confirm unique transaction IDs prevent reload or webhook double-counting.
- **When to use:** Onboarding a new client or account, migrating analytics, or whenever ad platforms and analytics disagree with finance numbers.
- **Failure mode:** Optimizing ad spend and CRO tests on corrupted analytics where payment gateways steal attribution or duplicate order events inflate ROAS by 30%+.
