## 2026-02-02 - Missing Security Headers
**Vulnerability:** The application was missing standard HTTP security headers (X-Frame-Options, X-Content-Type-Options, etc.), leaving it potentially vulnerable to clickjacking and MIME sniffing.
**Learning:** Default Next.js configuration does not include these headers automatically; they must be explicitly configured in `next.config.ts`.
**Prevention:** Always verify `next.config.ts` includes a `headers()` configuration with defense-in-depth headers for new projects.
