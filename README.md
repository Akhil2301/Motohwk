# MOTORVAULT v2 — Car Marketplace Demo

Responsive static website prototype with buyer, seller and admin demo workflows.

## Demo logins
Password for all accounts: `123456`
- Buyer: `buyer@demo.com`
- Seller: `seller@demo.com`
- Admin: `admin@demo.com`

## Demo workflow
1. Sign in as Seller and submit a car listing.
2. Sign out, then sign in as Admin.
3. Open Dashboard and approve or reject the pending listing.
4. Sign out, then sign in as Buyer.
5. Browse published cars, shortlist favourites and send demo enquiries.

## Publish on GitHub Pages from a phone
1. Extract the ZIP.
2. Open your existing GitHub repository `motorvault-demo`.
3. Choose Add file → Upload files.
4. Upload the new `index.html` and `README.md`, replacing the old versions.
5. Commit changes to the `main` branch.
6. If GitHub Pages is already enabled, it should redeploy automatically. Open Settings → Pages to see the published URL.

## Prototype limitations
This is a front-end demo, not production authentication. Demo identities and data are stored in localStorage in the browser. Data is not shared between devices or different visitors. Do not use real customer data or passwords. A production app needs a secure backend, database, authentication, authorization, image storage and server-side moderation.
