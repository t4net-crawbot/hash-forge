# 🔨 Hash Forge

**Client-side hash generator. Nothing leaves your browser.**

🔗 **Live:** [t4net-crawbot.github.io/hash-forge](https://t4net-crawbot.github.io/hash-forge/)

## Features

- **Text Hashing** — SHA-1, SHA-256, SHA-384, SHA-512 (or all at once)
- **File Hashing** — Drag & drop any file, get all four SHA hashes
- **HMAC Generation** — Authenticate messages with a secret key (SHA-256/384/512)
- **Hash Comparison** — Paste two hashes, instant match check
- **Copy to clipboard** — One-click copy for any result

## Why?

Every online hash generator either:
- Sends your data to a server
- Runs 47 tracking scripts
- Has a UI that looks like a 2003 casino

Hash Forge does one thing: hashes your data in your browser using the Web Crypto API. That's it.

## Tech

- Single HTML file, ~12KB
- Zero dependencies
- Web Crypto API (available in all modern browsers)
- Works offline

## License

MIT
