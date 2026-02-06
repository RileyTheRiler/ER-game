## 2025-02-26 - Security Header Implementation
**Vulnerability:** Missing HTTP security headers in `next.config.ts`, leaving the application vulnerable to clickjacking, MIME sniffing, and MITM attacks.
**Learning:** Default Next.js configuration does not include aggressive security headers like HSTS or X-Frame-Options. `preload` in HSTS is dangerous for new deployments without domain readiness verification. `X-Frame-Options: DENY` can break internal framing; `SAMEORIGIN` is safer.
**Prevention:** Always explicitly configure `async headers()` in `next.config.ts` with a defense-in-depth approach, validating each header against the specific application needs (e.g., framing requirements).
