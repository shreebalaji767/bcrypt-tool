# Bcrypt Studio

A static, responsive browser utility for bcrypt password hashing.

## Tools
- **Hash generator:** create bcrypt hashes with a selectable cost factor (4–15).
- **Hash verifier:** compare a candidate password against an existing bcrypt hash.
- **Password maker:** generate random passwords with selectable character sets and length.
- **Hash inspector:** view the bcrypt version, cost factor, embedded salt and hash length.
- **Cost benchmark:** time a single hash at the selected cost factor on the current device.
- **Password maker improvement:** guarantees at least one character from each selected character set, then securely shuffles the result.

## Privacy and implementation
- Password hashing and comparison happen in the browser using [bcrypt.js 3.0.3](https://github.com/dcodeIO/bcrypt.js).
- The application has no backend, database, analytics or password-submission endpoint.
- Bcrypt's 72-byte UTF-8 input limit is checked before hashing and verification to avoid silent truncation.
- Hash and compare use the asynchronous API so the page can remain responsive during work.
- The password generator uses the browser Web Crypto API, rejection sampling to avoid modulo bias, and a cryptographically random shuffle. It includes at least one character from each enabled character set.
- The pinned bcrypt.js UMD build is loaded from jsDelivr; an internet connection is needed to load it.

## Performance benchmark
The benchmark measures one bcrypt hash at the currently selected cost factor on the current device. It is a rough local comparison only; benchmark production settings on the actual server and under realistic load.

## GitHub Pages deployment
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**, then save.
4. The site URL is https://shreebalaji767.github.io/bcrypt-tool/.

## Important security note
This is a utility/demo, not an authentication system. Do not use browser-side hashing as a replacement for a vetted server-side password storage workflow. Never store plaintext passwords. Do not enter real credentials on shared or untrusted devices.

## License
The site source is provided for reuse. bcrypt.js is distributed under the BSD-3-Clause license; see its upstream repository for details.
