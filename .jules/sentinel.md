## 2026-02-04 - [Gap in Security Configuration]
**Vulnerability:** The `next.config.ts` file was completely empty, missing critical security headers (X-Frame-Options, etc.) that were believed to be implemented.
**Learning:** Do not assume security configurations exist based on project knowledge or documentation; always verify the actual source code.
**Prevention:** Implement automated verification tests that curl local endpoints to assert the presence of security headers.
