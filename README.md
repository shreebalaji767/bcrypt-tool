# Bcrypt Studio

A static browser-based bcrypt hash generator and verifier, designed for GitHub Pages.

## Features
- Generate bcrypt hashes with configurable cost (4–15 rounds).
- Verify a password against an existing bcrypt hash.
- Copy generated hashes.
- Responsive dark interface.
- Passwords are processed in the browser; this project does not send them to an application server.

## Deploy on GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose **main** and **/(root)**, then save.
4. Wait for the deployment, then visit https://shreebalaji767.github.io/bcrypt-tool/.

The page loads bcrypt.js from jsDelivr, so an internet connection is required.

## Security note
This is a utility/demo, not an authentication system. Use a vetted server-side password hashing workflow for production accounts. Never store plaintext passwords. Browser-side hashing does not replace secure server-side password storage.
