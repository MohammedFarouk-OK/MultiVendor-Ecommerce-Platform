# Decision Register

Record only decisions explicitly approved by the user. Proposals belong in Open Questions until approved.

## Approved decisions
No technical architecture or implementation decisions have been formally recorded as approved in this initial package.

## Previously stated project requirements
The following are captured as user requirements, not as implementation choices:
- Multi-vendor platform with independent merchant storefronts.
- Customers entering a store link see only that store's products.
- Merchants are restricted to their own store data.
- A cart/order must not mix products from different stores.
- Customers should be able to browse without an account.
- WhatsApp is part of the intended order handoff.
- Live camera-based clothing preview is desired.
- Merchant uploads should use ordinary clothing photos; manual 3D authoring should not be required of merchants.
- Vercel + Cloudflare Workers + D1 + R2 is a hosting direction to evaluate, not a finalized decision.

## Open questions / proposals
- Which frontend framework should be used?
- Which authentication and session approach should be used?
- What exact roles and permission matrix are required?
- What are the order lifecycle, delivery, payment, cancellation, and refund rules?
- What customer data is required, how long is it retained, and who can access it?
- What are the exact storefront URL and product URL formats?
- What hosting budget and usage limits must be respected?
- What level of virtual try-on accuracy is acceptable, and on which devices?
- Which product image angles and minimum image quality are needed for virtual try-on?

## Decision entry template
For each approved decision, add:
- **ID:** DEC-001
- **Date:**
- **Decision:**
- **Reason:**
- **Alternatives considered:**
- **Impact / affected documents:**
- **Approved by:** User
