## 2026-02-03 - Missing Security Headers in Next.js Config
**Vulnerability:** `next.config.ts` was empty, lacking critical security headers (X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy) despite expectations/memory.
**Learning:** Configuration files in this repo may be reset or not match documentation/memory. Always verify actual file content during audits.
**Prevention:** Explicitly verify `next.config.ts` content and HTTP response headers during security reviews.
