---
title: Cloudflare
---

### Cloudflare Domain Redirect

1. **DNS → Records:** Add a proxied `A` record (`@`, `www`) → `192.0.2.1` (RFC 5737 dummy IP).
2. **Rules → Redirect Rules:** Create a Single Redirect for all requests → target URL (`301`/`302`).
