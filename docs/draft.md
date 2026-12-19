# TRX Online Store — Draft Specification

Status: repository baseline. Requirements below reflect decisions confirmed in the planning conversation; implementation and production deployment remain pending.

## 1. Product direction

- Product: TRX Online Store.
- Platform: mobile-first responsive web application.
- Visual direction: modern, minimal, Apple Store-inspired storefront.
- Primary color direction: black.
- Navigation: bottom navigation.
- UI density: balanced.
- Product listing: two-column grid.
- Header: standard.
- Product detail: single primary product image.
- Home hero: minimal.
- Main page action: section-level bottom action.

## 2. Application pages

1. Home
2. Shop
3. Product Detail
4. Search
5. Cart
6. Wishlist
7. Checkout
8. Login / Register
9. Orders
10. Order Detail
11. Profile

Guest checkout is the selected checkout direction. Cart and wishlist state are client-side/local for the initial application flow.

## 3. Browser local storage

Use these keys for customer-side state:

- `trx_users`
- `trx_cart`
- `trx_wishlist`

Implementation must validate and safely parse stored JSON, handle missing or malformed values, and avoid storing payment credentials or other sensitive secrets in localStorage.

## 4. Supabase integration

### Product catalog

Use the existing Edge Function endpoint as the product catalog source:

`https://axednjikcambzbkxyqpp.supabase.co/functions/v1/trx-products`

The current direction is to use this Edge Function instead of creating a `trx_products` database table. Confirm the live response contract and access policy before implementing the client integration.

### Database tables

The planned application tables are:

- `trx_payment`
- `trx_shipping`

Their exact columns, constraints, indexes, RLS policies, and relationships must be derived from the approved schema and verified against the connected Supabase project before any migration is written or applied.

Do not create, alter, or drop production tables as part of this baseline commit.

## 5. Security and production safeguards

- Never place Supabase service-role keys or other server secrets in frontend code.
- Use only public client configuration in the browser.
- Validate checkout totals and payment/shipping decisions on a trusted backend before accepting an order.
- Do not treat localStorage as an authoritative source for identity, pricing, payment status, or order status.
- Production database changes require a reviewed migration and separate explicit approval.
- Deployment to production is a separate decision from creating this repository baseline.

## 6. Implementation sequence

1. Repository and CI foundation.
2. Frontend application shell and design system.
3. Storefront pages and product catalog integration.
4. Local cart and wishlist flows.
5. Authentication and customer profile flows.
6. Checkout, payment, shipping, and order integration.
7. Automated checks, security review, and production readiness audit.

## 7. Open verification items

- Confirm which Supabase project is authorized for ongoing connector operations. A previous connector lookup for project ref `fqjrpphwtcjbkbetivhf` was denied; the connector listed `axednjikcambzbkxyqpp` as accessible.
- Inspect the live `trx-products` Edge Function response, authentication requirements, and CORS behavior.
- Inspect the actual `trx_payment` and `trx_shipping` schema before designing migrations.
- Define the final checkout/order API contract and payment provider behavior.
- Configure GitHub Actions and verify the build before enabling production database deployment.

## 8. Baseline commit boundaries

This draft and README establish documentation only. They do not include application source code, database migrations, Edge Function changes, production secrets, GitHub Actions deployment workflows, or production deployment configuration.
