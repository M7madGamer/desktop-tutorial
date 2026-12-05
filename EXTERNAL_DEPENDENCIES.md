# External Dependencies — Verification Register

> Status: living document · 2026-12-04 · v0.2: EXT-LOG-03 reworded; EXT-LOG-05, EXT-INFRA-07, EXT-FIN-01 added; EXT-CUR-01 now gates any factor or date entry · v0.3: EXT-INFRA-08 added; EXT-LOG-05 and EXT-AUTH-02 reworded; EXT-CUR-01 also gates denominations and cash increments · 2026-12-05: EXT-DEV-01 not applicable (D-16 = a)
> Nothing here is verified yet. An item becomes **Verified** only when this table records who verified it, how (source/document/test), and when. Design decisions that depend on an unverified item must keep a fallback.

| ID | Item to verify | Why it matters | How to verify | Blocks | Status |
|----|----------------|----------------|---------------|--------|--------|
| **EXT-LEGAL-01** | Sanctions / export-control status for using US/EU cloud, identity and SaaS services for a Syria-focused business, and for the owning entity | Determines whether Firebase/GCP or alternatives can be used at all (R-01) | Qualified legal counsel; provider terms of service; written confirmation from provider sales if possible | G3, Phase 0 decisions | Unverified |
| EXT-LEGAL-02 | Tax obligations (sales/consumption tax, invoicing, marketplace withholding) | Order/ledger fields, invoices | Syrian tax advisor | Phase 5 design freeze (tax = 0 until then, D-14) | Unverified |
| EXT-LEGAL-03 | Data protection and record-retention law (Syria; Turkey KVKK if targeting Turkish residents; others) | Retention table, consent, privacy policy | Counsel | Phase 6 | Unverified |
| EXT-LEGAL-04 | Documents required to register/verify sellers (individual vs company) | Seller onboarding config | Counsel / chamber of commerce guidance | Phase 1 config (not code) | Unverified |
| EXT-LEGAL-05 | Whether a marketplace may collect payments (COD cash and e-wallet) on behalf of sellers; any licence needed | Core business model | Counsel; central bank regulations | G5 (pilot launch), Phase 7 | Unverified |
| EXT-LEGAL-06 | Consumer protection: mandatory return rights, cancellation, disclosure, language requirements | Return window, terms | Counsel | Phase 5 policy values | Unverified |
| EXT-LEGAL-07 | Restricted/prohibited goods list | Moderation policy | Counsel | Phase 2 moderation config | Unverified |
| **EXT-AUTH-01** | Firebase Auth (and Google sign-in) reachable and functional from Syrian networks and devices | Login works at all | Test from real devices on Syrian mobile and fixed networks (P0 spike) | Phase 1 | Unverified |
| EXT-AUTH-02 | Firebase phone-auth SMS delivery to +963 numbers (rate, latency, cost) | Phone OTP sign-in; (v0.3) optional delivery-confirmation reminders by SMS | Controlled test with consenting test numbers | D-07 | Unverified |
| EXT-AUTH-03 | Firebase MFA (Identity Platform) availability and pricing | Admin MFA (BR-ACC-004) | Firebase docs + billing console | Phase 1 admin | Unverified |
| EXT-AUTH-04 | Local SMS gateway options (API, reliability, cost, legality) | Fallback OTP, notifications | Market research + test | D-07 fallback | Unverified |
| **EXT-CUR-01** | SYP redenomination: factor, legal dates, coexistence period, ISO code(s), official names/symbols, note/coin denominations (v0.3: for **every** version in circulation, including the smallest note or coin actually accepted in cash, which fixes `cash_increment_minor`) | Currency versions, cash rounding | Central Bank of Syria official publications | Phase 2 currency seed | Unverified |
| EXT-CUR-02 | Legality of displaying foreign-currency reference prices; acceptable rate source(s) | USD display feature | Counsel + central bank publications | D-13 (feature flag off until then) | Unverified |
| **EXT-PAY-01** | Sham Cash merchant/API availability and official documentation | Phase 7 | Direct contact with provider | Phase 7 (G6) | Unverified |
| EXT-PAY-02 | Sham Cash webhook/authentication mechanism | Payment security | Documentation | Phase 7 | Unverified |
| EXT-PAY-03 | Sham Cash settlement schedule, fees, refunds, disputes | Ledger design for provider clearing | Merchant agreement | Phase 7 | Unverified |
| EXT-PAY-04 | Sham Cash licensing / legal status for marketplace use | Legality | Counsel | Phase 7 | Unverified |
| EXT-PAY-05 | Sandbox / test environment availability | Testing without real money | Provider | Phase 7 | Unverified |
| EXT-PAY-06 | Bank account / payout channels available to the platform for paying sellers and refunds | Payout methods | Bank(s) | Phase 5 | Unverified |
| **EXT-LOG-01** | Courier companies/fleets operating in the pilot area; COD handling terms | Courier parties, D-01 | Contracts negotiated by owner | G2 / Phase 4 | Unverified |
| EXT-LOG-02 | Coverage per governorate/district | Zone activation | Contracts + test deliveries | Zone activation | Unverified |
| EXT-LOG-03 | Data exchange with courier parties (pilot: run sheets + manual/CSV entry; later: our courier app or a provider API) | Integration mode | Contracts; any API documentation | Phase 4 | Unverified |
| EXT-LOG-04 | Remittance frequency, fee netting, liability for loss/shortage | Courier party config, finance | Contracts | Phase 5 | Unverified |
| EXT-LOG-05 | (v0.2) Pilot courier party accepts the run-sheet workflow: signed issue/return, end-of-shift return of sheets and cash, phoning dispatch for exceptions; (v0.3) showing each customer the line's handover reference and waiting while they confirm, and accepting that unconfirmed deliveries are attested by our staff | Pilot operations (ADR-015) | Written agreement; dry run with the party | Phase 4 | Unverified |
| **EXT-GEO-01** | Authoritative list and spellings of governorates/districts (ar/en/tr) | Address model, zones | Official/statistical sources + native review | Phase 1 seed | Unverified |
| **EXT-INFRA-01** | Chosen cloud provider permits the business and accepts payment from the owning entity | Hosting | Provider terms + sales confirmation + counsel | G3 | Unverified |
| EXT-INFRA-02 | Latency/reachability from Syrian networks to candidate regions, CDN, storage domains | Performance, availability | Measurement spike from real devices | D-08 | Unverified |
| EXT-INFRA-03 | Availability of required PostgreSQL extensions (`citext`, `pg_trgm`, `btree_gist`, `unaccent`) on the managed provider/version | Schema | Provider docs + test instance (free/local first) | Phase 0 | Unverified |
| EXT-INFRA-04 | Push notifications (FCM) delivery on devices in Syria; WhatsApp Business API eligibility | Notification channels | Device tests; provider eligibility | Phase 6 | Unverified |
| EXT-INFRA-05 | Map provider availability (tiles/geocoding) for address pins | Address UX | Test | Phase 3 (optional feature) | Unverified |
| EXT-INFRA-06 | Code hosting / CI provider (e.g. GitHub) account terms for the owning entity | Repository, CI | Provider terms | Phase 0 | Unverified |
| EXT-INFRA-07 | (v0.2) Object-storage retention lock / object lock and versioning, customer-managed encryption keys, and CDN path routing + surrogate-key purge on the chosen provider | Run-sheet evidence integrity (ADR-015); SSR caching (ADR-009) | Provider documentation + a test in a free/dev tier | Phase 2 (CDN), Phase 4 (bucket) | Unverified |
| EXT-INFRA-08 | (v0.3) Telephony for delivery confirmation: an IVR provider or inbound SMS gateway reachable from Syrian mobile networks, a Syrian or acceptable international number, per-call/SMS cost, keypad (DTMF) reliability, and caller-ID / sender-ID spoofing risk on Syrian networks | Future confirmation channels B and C (`LOGISTICS_SYSTEM.md` §5.4.2) | Provider terms; controlled test with consenting numbers; spoofing assessment | D-32 (post-pilot channels) | Unverified |
| EXT-FIN-01 | (v0.2) Whether the platform can open a segregated (client-money / trust) account for seller funds, and with which banks or other channels | Treasury roles (D-26, ADR-014) | Counsel + banks | Phase 5 | Unverified |
| **EXT-DEV-01** | Whether the current Google AI Studio build environment can run Express + PostgreSQL + migrations + Vitest and export a project that runs unchanged locally (only if D-16 keeps AI Studio) | Scope of AI Studio use | Hands-on evaluation (P0-18) | D-16 | **Not applicable** (2026-12-05: D-16 = (a), AI Studio is not used; P0-18 is not run). Not verified |

## Verification log

| Date | ID | Verified by | Method / evidence | Result |
|------|----|-------------|-------------------|--------|
| — | — | — | — | — |
