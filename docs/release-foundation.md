# NgoXi release foundation

Status: proposed engineering baseline for review. Do not merge or deploy without approval.
The goal is to finish the current web experience, share its API with Android/iOS, and pilot the pickup network before expanding.

## Product boundaries
- NgoXi: buyer shopping, order tracking, messaging, QR entry points and profile.
- NgoXi Business: seller and virtual seller workspaces.
- NgoXi Connect: logistics staff, campus agents and partner pickup shops.
- NgoXi HQ: private, permission-scoped administration and operational reporting.
- One identity per person; privileged roles and station assignments require explicit approval. Do not grant privileges through public signup.
- Preserve existing MongoDB identifiers, product media, accounts, and order history. Add backward-compatible fields and APIs; test migrations on staging.

## Workstream A: finish existing web
1. Audit actual buyer/seller/admin behavior with regression tests and synthetic fixtures.
2. Buyer: four primary tabs (proposed Home, Messages, Orders, Profile); text search, pagination, categories/modes, product sharing, address/phone/pickup selection, authenticated chat and transaction cards.
3. Seller: verified onboarding, real edit flow (not duplicate posting), product images/variants, discount/group/Mamba eligibility, hide/archive and safe deletion, order statuses, shop/contact settings and reviews.
4. Keep existing payment/receipt interfaces in sandbox or approved external mode only. Do not enable live processing or payout until legal and provider approvals.
5. Replace mock financial or order data in production views with server-backed data or explicit empty states.

## Workstream B: order and logistics
- Use one authoritative order lifecycle and separate package/custody lifecycle. An order can have several parcels.
- Confirm payment through authorized sandbox/external workflows; shipping details must belong to the seller's order. Distinguish tracking entered from actual carrier/warehouse receipt.
- Record China inbound, Tanzania arrival, warehouse sorting, bulk dispatch, station acceptance, ready-for-pickup and verified customer collection.
- Separate public product/seller/location QR codes from expiring collection credentials. Order ID alone is not proof of ownership.
- Buyer scans approved pickup-point QR to enter collection flow; server checks authenticated buyer, correct station, package eligibility and one-time handover confirmation.
- Custody events, inventory reconciliation, incident handling, idempotent commission ledger and server-calculated reporting.
- Store immutable historical events; use corrections/reversals rather than destructive edits.

## Workstream C: portfolio engine
Role-specific dashboards for buyer, seller, virtual seller, logistics staff, campus agent, pickup shop and admin.
Use shared metric definitions and audited source events: orders, deliveries, referrals, conversion, fees, expenses, earnings, pending/available/paid/reversed balances, service quality and training. Clearly label synthetic data. Financial data and private identity details must remain access-controlled.

## Workstream D: mobile
React Native + Expo + TypeScript proposed for customer, business and connect apps. Reuse existing APIs via shared typed client; keep website operational. Add versioned APIs, secure mobile sessions, camera/QR, push notifications and a controlled offline scan queue. Final delivery and commission require server validation. Use separate dev/staging/prod configurations, Android preview APK and iOS beta builds. Store release depends on review and approvals.

## Future vision (not launch blockers)
Wardrobe with user-added items and NgoXi items, outfit suggestions, optional avatar/virtual styling, fashion challenges, improved image search and sponsored placement with clear labeling. Validate cost, privacy, rights and feasibility before implementing.

## Release gates
- Web and physical-device smoke tests; no unresolved critical security issues.
- No duplicate earnings or unauthorized role/collection operations.
- Backup/restore tested; inventory and ledger reconciliation verified.
- Pilot partners approved/trained; legal, payment and courier arrangements verified before live operation.
- No production DB access, secrets, auto-merge or auto-deployment by coding agents.
- Record decisions, tests, unresolved issues and rollback steps in each PR.

## First sprint
Catalog pagination and deterministic sorting; complete buyer order profile validation; audit seller product edit and visibility; align order status labels; verify real messaging data. Follow with role approval and the custody/collection workflow. Keep changes small and independently reviewable.
