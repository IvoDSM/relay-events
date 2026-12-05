# Relay security notes

## Current controls in the private MVP

- Passwords use Node.js `scrypt` with a fresh 128-bit random salt and a 512-bit derived key.
- Password verification uses `timingSafeEqual` after a length check.
- Session tokens contain 256 random bits; only their SHA-256 hashes are stored.
- Session cookies are HTTP-only. Production web cookies are Secure and SameSite=Lax; the exact native Capacitor origin uses Secure and SameSite=None.
- Participant QR tokens contain 192 random bits and can be rotated.
- Profile expiry, event ownership, visibility and connection authorisation are checked server-side.
- Private contact fields are selected only for accepted connections and allowed preferences.
- tRPC request bodies are limited to 128 KiB; Relay has no upload endpoint.
- Native CORS allows only `https://localhost`, content-type requests and GET/POST/OPTIONS.
- The service worker does not cache API responses.
- The xAI key remains server-side. Model output is schema-validated and candidate IDs are filtered and deduplicated.

## Demo boundary

The demo login is intentionally unauthenticated because it enters public fictional personas. Development enables it by default. Production enables it only with an explicit demo setting.

The interactive demo must never be enabled on a deployment containing real data. Persona switching is restricted to four seeded fictional accounts.

## Known limits

Relay is an MVP, not a completed security certification. Before a real deployment, add or verify at least:

- reverse-proxy and application rate limits for login, registration, QR connection and demo endpoints;
- generic login timing and monitoring for credential attacks;
- CSRF/origin review for every new mutation and deployment origin;
- automated physical deletion after profile expiry and user-initiated erasure;
- carefully tested security headers, including Content Security Policy, HSTS and frame restrictions;
- secret rotation, database least privilege, encrypted backups and incident response;
- structured logs without tokens, cookies, personal payloads or provider prompts;
- real-device Android and real-provider xAI testing;
- dependency review and repeatable private CI checks.

These planned controls are not described as already implemented.

## Dependency audit snapshot — 6 December 2026

The local `npm audit --omit=dev` run reported **0 known vulnerabilities** in production dependencies. The full audit reported **6 moderate development-only advisories** in the local toolchain. Those development tools are not shipped as the production runtime. No forced downgrade was applied.

This is a dated snapshot, not a permanent security guarantee. It must be reassessed before every release.

## Reporting a vulnerability

Do not open a public issue containing exploit details, secrets or personal data. Use the repository’s private GitHub Security Advisory flow when available:

https://github.com/IvoDSM/relay-events/security/advisories/new

Include reproduction steps, impact and a minimal fictional fixture. Never include a real access token or attendee record.
