# Relay

**Meet the right people. Keep only what you choose.**

Relay is a proprietary, privacy-first event-networking MVP for professional events, schools, open days and alumni gatherings. Organisers can publish an event and its programme; participants can create a free temporary profile, discover relevant attendees and request a connection through an opaque QR code.

Private contact details are revealed only after mutual acceptance and according to each person’s sharing choices.

> **Product position:** Privacy-first event networking with expiring profiles, consent-based QR connections, and explainable recommendations powered by Grok when xAI is configured.

## Public brief, private implementation

This repository is Relay’s public project brief. It contains product, privacy, security and verification documentation. **The application source code is private and is not published under an open-source licence.** No public deployment, user adoption or real xAI call is claimed on this page.

The MVP has been implemented and exercised in a local development environment. See [Verification status](docs/VERIFICATION.md) for exact evidence and limitations.

## The problem

Professional events make it easy to collect contacts, but difficult to control what happens to one’s identity and contact details afterwards. Relay reverses the usual default: meet first, decide together, then share only what each person has chosen.

## What the MVP implements

- **Organiser accounts and events** — registration, login, public event pages and programme activities.
- **Temporary or persistent profiles** — event end, seven days, thirty days or until deletion.
- **Participant-controlled visibility** — directory visibility can be disabled.
- **Opaque QR connections** — a QR contains a random token, never a readable name, email or profile payload. Rotation invalidates the previous token.
- **Mutual consent** — pending and declined connections reveal no private contact details.
- **Selective sharing** — after acceptance, email and website are shared independently according to each participant’s preferences.
- **Explainable matching** — up to three suggestions, each with a reason and an editable icebreaker. Nothing is sent automatically.
- **Responsive web and installable PWA** — with an Android scanning path based on Capacitor and ML Kit.
- **Accessible interactions** — keyboard-contained dialogs, Escape handling and focus restoration.

## Where Grok fits

When xAI is configured, Grok can rank an authorised set of public networking profiles and return structured, explainable suggestions. The intended prompt contains only public networking fields: display name, headline, organisation, goals and offerings, plus candidate identifiers.

Private contact fields, password data, sessions and QR tokens are excluded. Returned identifiers are validated against the authorised candidate set, filtered and deduplicated.

Without a complete xAI configuration, Relay uses a deterministic local baseline that is explicitly labelled as local. **A local suggestion is never presented as Grok output.** The provider path has been tested with a mock; no real xAI call has yet been validated. See [Grok integration](docs/GROK.md).

## Privacy by product design

- Public directory payloads contain only explicitly public networking fields.
- A QR scan creates a request, not an exchange of contact details.
- Expiry and visibility rules are enforced server-side.
- The service worker does not cache API responses.
- Demo identities and organisations are fictional.
- No real student or attendee data belongs in a public demo, screenshot, fixture or issue.

Read the [Privacy model](PRIVACY.md) and [Security notes](SECURITY.md), including current production limitations.

## Verification snapshot

Local verification completed on 6 December 2026 includes:

- 9 passing unit tests;
- 2 passing end-to-end browser scenarios;
- 25 passing deterministic recommendation-evaluation runs;
- successful production web and server builds;
- a validated offline PWA shell with no API-response caching;
- 0 known production dependency vulnerabilities in the recorded audit snapshot.

These are development-environment results, not a claim of external certification. GitHub Actions CI, a real xAI evaluation, an APK build and physical-camera testing remain to be completed. Full details and scope are in [Verification status](docs/VERIFICATION.md).

## Demo boundary

The local demonstration uses invented people and organisations only. Its event journey covers organiser registration, event creation, independent participants, QR rotation, connection requests, mutual acceptance and per-field contact sharing.

A public hosted demo and product captures can be linked here once they are deployed and reviewed. Until then, Relay is not presented as publicly deployed or adopted.

## Technology

React 19 · TypeScript · Vite · Tailwind CSS · Hono · tRPC 11 · Zod · Drizzle ORM · MySQL · AI SDK · Capacitor 8

This high-level stack disclosure does not include application source code, credentials, environment files or deployment secrets.

## Roadmap and commercial direction

The next priorities are a reviewed public demo, private CI, a real model-specific xAI evaluation, production hardening, automated deletion workflows and physical Android testing. Relay may later offer paid organiser capabilities while preserving free participation and consent-based networking. No pricing, customers or commercial traction are claimed.

See [Roadmap](ROADMAP.md).

## Ownership

© 2026 Ivo Da Silva — [thewolflabs.com](https://thewolflabs.com). All rights reserved.

Relay is developed independently. This public brief does not grant a licence to copy, modify, redistribute or commercially exploit the software or its materials. See [LICENSE](LICENSE).
