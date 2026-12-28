# Project Master — MultiVendor E-commerce Platform

## 1. Project identity
- **Project name:** MultiVendor E-commerce Platform
- **Repository:** `https://github.com/MohammedFarouk-OK/MultiVendor-Ecommerce-Platform`
- **Short description:** A modern multi-vendor e-commerce platform.
- **Current repository state:** Not inspected by this documentation package. An AI agent must inspect the actual repository before reporting its contents or implementation status.

## 2. Product vision
Build a multi-vendor e-commerce platform where each merchant has an independent storefront and shareable store/product links. Customers who enter a store link should see only that store's products and information. Merchants must be isolated from one another's data.

## 3. User roles and intended capabilities

### Super Admin
Intended platform-wide capabilities:
- Manage merchants and stores.
- Manage platform-level products/categories where applicable.
- Manage accounts, roles, permissions, settings, and platform policies.
- View platform-level orders, audit records, and statistics.
- Manage storage and operational settings.

The exact permission matrix is not yet approved.

### Merchant
Intended merchant-scoped capabilities:
- Manage only their own store profile and settings.
- Manage their own products, images, prices, sizes, colors, and stock quantities.
- Manage and review orders belonging to their own store.
- Configure their WhatsApp contact details.
- View their own store statistics.

A merchant must never access another merchant's private data or modify another merchant's resources.

### Customer
Intended customer capabilities:
- Browse a specific storefront without being required to create an account.
- View products belonging only to that storefront.
- Select available product options such as size and color.
- Where enabled for a product, provide height and weight as sizing inputs.
- Place an order and provide delivery/contact details.
- Continue the order through the relevant merchant's WhatsApp contact flow.

Final checkout, privacy, retention, and order-confirmation rules remain to be specified.

## 4. Storefront and tenant-isolation requirements
- Each merchant has a distinct storefront and shareable URL, for example `/store/{store_slug}`. This is an illustrative route, not an approved implementation decision.
- A storefront must return products belonging only to its owner.
- Every product must be associated with its owning store (conceptually `store_id`).
- A cart and order must belong to one store only. Products from multiple stores must not be silently combined into one cart/order.
- A product link must retain the context of its owning store.
- Merchants may read and modify only resources they own.
- Tenant isolation must be enforced by backend authorization and data access rules, not merely by hiding interface elements.
- Never trust a client-supplied `store_id`, merchant ID, or resource owner as proof of authorization. Derive identity from the authenticated session and verify resource ownership on the server.
- Prevent insecure direct object reference (IDOR) vulnerabilities.

## 5. Hosting direction under consideration
The user has expressed interest in this general arrangement:
- **Vercel:** frontend hosting.
- **Cloudflare Workers:** backend/API execution.
- **Cloudflare D1:** SQLite-based relational data storage.
- **Cloudflare R2:** product images and other file storage.
- **GitHub:** source control, project documentation, and deployment workflow.

This is a direction to evaluate, not a finalized architecture. Frameworks, authentication provider, deployment topology, environments, backup strategy, and cost limits have not yet been approved.

## 6. Live virtual try-on feature
The desired customer experience is a live camera-based clothing preview:
- A shirt should be aligned with the upper body.
- Trousers should be aligned with the lower body.
- A matching outfit may show both together.
- The customer should see the clothing overlay respond to body movement through the camera, rather than only seeing a static uploaded photo.
- Merchants should upload ordinary product photos. They should not be required to create 3D assets manually.
- The platform should investigate ways to prepare suitable digital clothing assets from ordinary product images or reusable templates, with merchant review/approval if needed.
- Do not promise that one or a few ordinary 2D photos can automatically produce a photorealistic, accurate 3D garment. This is a difficult technical problem and requires a feasibility prototype.
- Candidate technologies previously discussed include MediaPipe Pose Landmarker, JavaScript, WebGL, and Three.js. These are research candidates only, not approved technology choices.
- Prefer on-device camera processing where feasible. Do not upload camera streams to a server without a clear need and explicit user consent.
- Treat garment-asset preparation and live camera rendering as separate technical workstreams.

## 7. Quality and security principles
- Server-side authorization for every protected operation.
- Strict merchant/store data isolation.
- Input validation and safe file-upload handling.
- Secure authentication and session management once the approach is selected.
- Privacy-conscious handling of camera and customer information.
- Audit important administrative and merchant actions where appropriate.
- Test both allowed and forbidden access paths, especially cross-merchant access.
- Do not claim production readiness without security, functional, and deployment verification.

## 8. Working conventions
- Keep project documentation in the repository.
- Record approved decisions and their rationale.
- Keep proposed ideas separate from approved requirements.
- Track implementation and test evidence separately.
- Do not begin product implementation merely to establish the documentation system.
