# Ask Me Restaurant — Digital Storefront Demo

Responsive front-end concept for Ask Me Restaurant, Jos.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## Included

- Restaurant landing page and searchable, filterable sample menu
- Cart with quantities and contextual meal / drink / salad suggestions
- Demo checkout with pickup or delivery selection and transfer, cash or POS preference
- Demo order confirmation
- Feedback capture interaction
- Admin workspace with order queue, availability controls and illustrative sales charts

## Prototype limitations

This is a visual and interaction prototype. Menu items and prices are illustrative placeholders and must be replaced with the restaurant's approved menu. Orders and feedback remain in the current browser session; they are not sent to the restaurant or stored in a shared database. No real payment processing, rider dispatch, SMS, WhatsApp or email notifications are connected. Admin changes are local to the current browser session.

Restaurant contact details supplied during discovery:
- No. 3 Beach Road, Jos
- 09036869736 / 07088346606

Before launch, confirm menu, prices, hours, delivery coverage and process, order recipient, cancellation policy, data handling, and domain/hosting ownership.

## Separate staff page

- Customer storefront: `/`
- Restaurant team workspace: `/admin`

The admin workspace is a separate full-page route and is not displayed as an overlay or linked from the customer header. The demo route has no authentication; do not use it with real customer or sales data. A production version must add protected staff sign-in and role-based access before launch.

See [IMAGE_CREDITS.md](./IMAGE_CREDITS.md) for temporary menu-photo sources and reuse notes. Replace illustrative imagery with restaurant-approved photos before production.
