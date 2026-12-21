# MOTORVAULT — Car Marketplace Demo

A responsive, front-end car marketplace demo that can be hosted as a static website.

## Demo accounts
All accounts use password `123456`.

- Buyer: `buyer@demo.com`
- Seller: `seller@demo.com`
- Admin: `admin@demo.com`

## Features
- Responsive desktop and mobile layout
- Search and filter sample vehicle listings
- Car details and demo enquiries
- Buyer shortlist (saved cars)
- Seller listing submission
- Admin listing approval
- Browser localStorage persistence

## Run locally
Open `index.html` in a modern browser. No build tools or laptop-only setup are required.

## Publish using GitHub Pages from your phone
1. Download and extract `motorvault-demo.zip` on your phone.
2. In your mobile browser, open https://github.com and sign in.
3. Create a new public repository named `motorvault-demo`.
4. Open the repository, choose **Add file → Upload files**, and upload `index.html` and `README.md` from the extracted folder.
5. Commit the files.
6. Open **Settings → Pages** in the repository.
7. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
8. Wait for GitHub Pages to publish. The site URL will be shown on the Pages screen.

## Important demo limitations
This is a front-end prototype. Accounts are hard-coded demo identities, and data is stored in each browser using localStorage. It is not secure authentication and does not sync between devices or users. Do not enter real customer information. A production marketplace needs a backend, database, secure authentication, image storage, validation and moderation.
