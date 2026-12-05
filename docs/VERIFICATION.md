# Relay verification status

**Snapshot date: 6 December 2026**

This page distinguishes completed local checks from work that has not yet been performed. The application source and test implementation remain private.

## Completed locally

| Area | Result | Scope |
| --- | --- | --- |
| Unit tests | 9 passing | Password hashing and verification, malformed-value rejection, QR uniqueness/format, recommendation safeguards and local attribution |
| Browser E2E | 2 passing | Demo attribution and keyboard accessibility; full organiser/participant connection journey |
| Local evaluation | 25 passing runs | Seven fictional profiles, maximum three results, expected relevance order, known unique IDs, injection resistance and public fields only |
| Production build | Passed | Web and server bundles built successfully |
| PWA offline check | Passed | Application shell available offline; no `/api/` response caching |
| Production dependency audit | 0 known vulnerabilities | Dated local audit snapshot, not a continuing guarantee |
| Native CORS checks | Passed | Credentialed preflight restricted to the exact native origin in development and production checks |

## End-to-end journey covered

The full browser scenario exercises:

1. organiser registration and event creation;
2. two independent participant accounts;
3. QR rotation and rejection of the previous token;
4. a pending connection request with no private email or website exposed;
5. mutual acceptance;
6. email sharing when allowed;
7. continued website masking when not allowed.

The accessibility scenario checks initial focus, Tab and Shift+Tab containment, Escape and focus restoration.

## Local evaluation result

The deterministic baseline ran 25 times against seven fictional profiles. It returned the expected three ordered candidate IDs, with no duplicates, unknown candidates or injected instructions followed. Grok was not called.

This is a repeatable software baseline, not a human study or evidence of real-world recommendation quality.

## Not yet completed or claimed

- No real xAI call or model-quality evaluation.
- No GitHub Actions CI run on the private implementation.
- No publicly hosted demo at the time of this snapshot.
- No compiled or signed APK.
- No physical Android camera test.
- No production Docker image build in the development environment.
- No real student, attendee, customer or pilot data.
- No external security audit, production certification or commercial traction.

## Evidence policy

Future updates should report only reproducible results and date each external-provider or device-dependent check. Planned controls must remain separate from implemented controls. No fabricated stars, downloads, users, contributions, testimonials or adoption metrics are used.
