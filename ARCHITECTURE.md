# Architecture Notes

## Status
This document records the current direction and constraints. It is not a finalized technical design. Do not create production infrastructure or select frameworks without user approval.

## Candidate deployment arrangement
```text
Customer / Merchant / Super Admin
              |
           Frontend
           Vercel*
              |
         HTTPS API calls
              |
      Cloudflare Workers*
          /         \
         /           \
  Cloudflare D1*   Cloudflare R2*
  relational data  images/files
```
`*` Indicates a proposed direction requiring validation and approval.

## Responsibilities to evaluate
- **Frontend:** customer storefronts and role-specific dashboards.
- **Backend/API:** authentication checks, authorization, business rules, validation, order operations, and signed/controlled file access.
- **D1:** structured relational records such as stores, products, options, orders, and users, subject to a designed schema.
- **R2:** product images and other approved file assets. Store object identifiers and relevant metadata in the database; avoid treating public file URLs as authorization.
- **GitHub:** version control, documentation, code review, and deployment automation.

## Tenant-isolation design constraints
- Resolve the authenticated actor on the server.
- Determine the actor's permitted store scope from trusted server-side identity/role data.
- Apply store ownership filters to every merchant-scoped read, update, and delete.
- Verify that products, cart items, and orders all belong to the expected store.
- Do not rely on frontend route parameters or hidden UI controls for security.
- Add negative tests that attempt cross-merchant access and confirm denial.

## Virtual try-on workstreams
1. **Garment preparation:** investigate extracting garment appearance/shape from ordinary images or applying garment templates. Validate quality and merchant workflow.
2. **Live experience:** investigate camera permission, body pose/landmark detection, garment alignment, rendering performance, and device/browser compatibility.
3. **Privacy:** prefer local processing; define consent and retention before any server-side image/video processing.

Candidate technologies mentioned for investigation: MediaPipe Pose Landmarker, JavaScript, WebGL, and Three.js. No technology is selected.

## Decisions still required
- Frontend framework and application structure.
- Backend framework/API conventions and deployment model.
- Authentication/session provider and account lifecycle.
- Database schema, migrations, constraints, and backup/restore process.
- R2 access model, upload limits, image processing, and deletion lifecycle.
- Environments (development/staging/production), CI/CD, observability, and cost limits.
- Checkout and WhatsApp handoff details.
