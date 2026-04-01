# Secure Comms Client

End-to-end encrypted messaging client. Single HTML file, no dependencies, no install.

All encryption happens in the browser using Web Crypto API (AES-256-GCM, PBKDF2 key derivation). The server only stores and forwards opaque encrypted blobs — it never sees plaintext.

## How It Works

1. Two parties agree on a **channel name** and **passphrase** (shared out-of-band)
2. Both open `index.html` in any browser
3. Enter the server URL, channel name, and passphrase
4. Messages are encrypted in the browser before sending
5. Messages are decrypted in the browser after receiving
6. Server burns messages after retrieval

## Deployment

**GitHub Pages (recommended):**
Push this repo to GitHub, enable Pages. Access from any browser anywhere.

**Local:**
Just open `index.html` in a browser.

**Any static hosting:**
Netlify, Vercel, S3, or any web server. It's a single HTML file.

## Security

- AES-256-GCM encryption (Web Crypto API)
- PBKDF2 key derivation (100,000 iterations)
- 12-byte random IV per message
- Server stores only encrypted blobs
- Burn-after-reading by default
- No accounts, no metadata, no logs
- Works over Tor
