# Planit Product Strategy
Date: 14 December 2026
Initial operating assumption: Karachi pilot

## 1. Product definition
Planit is a two-sided event-services marketplace. It connects customers and independent providers; it is not a single event-management company claiming to supply every service itself. Customers can search, compare, shortlist, send an event brief and track provider responses. Providers can apply, submit service listings, pass review and respond to enquiries.

## 2. Positioning
Promise: "Find the right team for your event."
Marketplace principles:
- Discovery first, not a large price catalogue.
- Provider identity and service scope are visible.
- Price is displayed with its unit and inclusions.
- Fixed pricing is used only when the scope is sufficiently standard.
- Complex, date-dependent services use request-a-quote.
- A request is not a confirmed booking until availability and a written quote are accepted.

## 3. Pilot focus
Initial geography: Karachi only. The user-facing prototype restricts its marketplace city to Karachi so it does not imply operational coverage elsewhere.
Suggested first customer segments: university/institutional events, SMEs and corporate seminars, and private celebrations in the 30–300 attendee range. Weddings and larger productions can be supported later, but their more complex custom scope should not define the first operating workflow.
Initial categories: catering, venues, décor/styling, audio-visual production, photography/video, and event coordination.

## 4. Customer journey
1. Enter event type, date, city/area and guest count.
2. Browse providers and category listings.
3. Filter and compare service scope, pricing basis, location and provider status.
4. Add offers to an event plan.
5. Submit one event brief, routed to each selected provider.
6. Receive availability and a written itemised quote.
7. Accept quote and agree payment milestones / cancellation conditions.
8. Track booking and completion.

## 5. Vendor journey and verification
Application fields: business/provider name, responsible contact, phone/email, category, service area, one initial service offer, pricing basis, description, optional portfolio link, and consent to provide evidence through a secure process.
Statuses: submitted -> pending review -> approved/rejected -> listing published/hidden.
Review checklist: representative identity, business/contact presence, portfolio authenticity, service capacity, equipment or menu details where relevant, price and inclusions, service radius, cancellation policy, settlement-account name and vendor terms.
Sensitive identity or banking documents must not be collected by this static demo. A production service must use secure storage, limited reviewer permissions, retention policy and audit trail.
An approved vendor's later service additions should go through separate listing approval.

## 6. Pricing display and quote logic
Every price carries a unit: per guest, per hour, per event, per day or quote required. The estimate uses the lower endpoint of published ranges solely as a planning baseline. Venue and other bespoke offers are quote-only when a generic number would imply false precision. Published references, scope caveats and update dates are retained in MARKET_RESEARCH.md.
Never fabricate provider ratings, order counts, response times, reviews, partner status or availability.
Before customer acceptance, the vendor must provide a written quote listing scope, items, quantities, taxes, travel, overtime, exclusions, payment milestones and cancellation terms.

## 7. Monetisation hypothesis
Pilot hypothesis: 8% vendor-side commission on a completed marketplace booking. This is an assumption to test in vendor interviews, not a proven market standard. Do not add a hidden customer markup. The commercial policy needs to define off-platform leakage, refunds, chargebacks, taxes and settlement timing before launch. Alternative later revenue streams: optional promoted placements with clear labels or paid vendor tools, but neither should distort organic search in the pilot.

Illustrative basket:
- venue: PKR 145,000
- 120 lunch boxes × PKR 550 = PKR 66,000
- standard AV planning allowance: PKR 80,000
- basic event styling: PKR 30,000
- photography: 4 × PKR 12,103 = PKR 48,412
- total indicative customer service basket: PKR 369,412
- 8% vendor-side commission assumption: PKR 29,553
This is an example model, not a supplier quotation or revenue claim.

## 8. Trust and safety
- No "verified" label until evidence is reviewed and recorded.
- No fake stars, ratings, completed-job counts, partner logos or stock endorsements.
- Clearly separate sample/reference listings from actual vendor submissions.
- Never treat an unaccepted enquiry as a booking.
- Use secure, permissioned review for CNIC / business documents and bank settlement details.
- Create written rules for cancellations, substitutions, late delivery, no-shows, complaints and refunds.

## 9. MVP boundaries
Current browser prototype: functional navigation, category discovery, search, local shortlist, local quote request records, vendor applications, a local review-desk simulation and demo enquiry responses. Data lives in localStorage and is not shared between users or devices. The review desk is not secure. Payment is not connected.
A production pilot requires backend database/API, authentication/roles, document storage, availability/quote workflow, vendor notifications, payment gateway, logging, privacy and legal review.

## 10. Validation plan
First 2 weeks: interview 15–20 event organisers and 15–20 vendors; validate category demand, quote-response willingness, commission tolerance and current coordination pain.
Next 2–4 weeks: onboard 10–15 real providers manually, verify each one, and collect written price menus and service terms.
Pilot: handle 10–20 genuine event briefs manually; measure vendor response time, quote conversion, event completion, cancellations, disputes, average basket and repeat intent.
Do not advertise marketplace traction until actual customers and completed bookings exist.

## 11. Metrics
Supply: approved providers by category/area, listing completeness, quote response rate.
Demand: event briefs, provider views, shortlist rate, request-to-quote rate, quote-to-booking conversion.
Operations: response time, cancellation rate, on-time completion, refund/dispute rate.
Economics: gross booking value, take rate, net revenue after payment/support costs, customer acquisition cost and contribution margin.

## 12. Competitive context
Existing Karachi platforms already list event services and/or facilitate multi-vendor arrangements. Event Sahulat publishes venue and photography packages with scope and prices; EventGhar positions itself around venue, food, décor and photography as a coordinated bundle. Planit must not claim to be the first marketplace or imply an absence of competition. The proposed distinction to test is a customer-led multi-provider plan: users can independently discover and shortlist providers, compare service terms and send a shared event brief to selected vendors. This is a positioning hypothesis, not a demonstrated competitive advantage.
