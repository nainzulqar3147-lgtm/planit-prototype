# Planit — Event Services Marketplace Prototype

**Live production prototype:** https://planit-prototype.vercel.app  
**Source repository:** https://github.com/nainzulqar3147-lgtm/planit-prototype

## Product direction

Planit is designed as a two-sided marketplace that connects customers planning events with independent event service providers. The customer experience focuses on discovery, comparison, event briefs and booking status. The vendor experience focuses on business onboarding, service listings, review and enquiries.

The interface borrows general marketplace patterns (search, category browsing, provider cards, filters, saved plan and booking progress) without copying another company's branding or assets.

## Working prototype features

- Search and browse provider offers by category and city.
- Provider cards with service scope, pricing basis, service area and sample/demo approval labels.
- Event plan with per-guest, per-hour and per-event budget estimates.
- Quote-only offers where a fixed price would be misleading.
- Event brief submission and local customer request history.
- Vendor application with business details and initial service listing.
- Demo review desk with approve/reject decisions.
- Demo vendor enquiry inbox after local approval.
- Responsive layout and PWA shell.

## Pricing integrity

Published public Karachi price references are used as planning benchmarks. They are not Planit partner offers or verified live quotes. The app shows the source and the scope caveat on each reference listing. Customer prices should be confirmed in a written quote before a booking is treated as confirmed.

See [MARKET_RESEARCH.md](MARKET_RESEARCH.md) and [PRODUCT_STRATEGY.md](PRODUCT_STRATEGY.md).

## Critical prototype limitations

All sample provider names are fictional. No ratings, reviews, completed jobs or real verification claims are used. "Approved in demo" means only that a local browser demo reviewer clicked approve; it is not real-world vetting.

Applications, decisions, event requests and enquiry responses are saved in the visitor's browser only. There is no shared database, secure authentication, role-based admin access, vendor notification, date availability engine, payment gateway, escrow, refunds, tax calculation or cross-device sync. The review desk is openly accessible and is included only to demonstrate the workflow. Do not enter CNIC, bank account, card or password details.

## Production work required

1. Backend database and secure API for users, vendor profiles, listings, requests, quotes, bookings and audit records.
2. Authentication with customer, vendor reviewer and admin roles; server-side authorization.
3. Secure document storage and manual identity/business verification policy.
4. Vendor availability calendars, quote versioning, messaging, cancellation and dispute workflows.
5. Payment gateway integration, deposit/payout rules, reconciliation, refunds and tax review.
6. Vendor terms, customer terms, privacy notice, consent, retention and security controls.
7. Pilot onboarding with actual Karachi providers and written, date-specific price quotes.
