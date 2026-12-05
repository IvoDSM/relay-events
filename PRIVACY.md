# Relay privacy model

Relay is designed to minimise event-networking data. This document describes the MVP’s intended and locally verified software behaviour. Each future deployment operator remains responsible for its own legal privacy notice, retention schedule, contracts and regulatory obligations.

## Data handled

An organiser account stores a name, email address and salted password hash. An event stores its public description, location, dates and programme.

A participant profile stores a display name, headline, optional organisation, networking goals, offered skills, optional private email and website, visibility and sharing preferences, an expiry date and an opaque QR token. Sessions use random tokens stored only as SHA-256 hashes. Connections store the two profile IDs, event, status and response time. Optional recommendation feedback stores relevance and the actual recommendation source.

The demonstration seed contains fictional identities and organisations only. Real student or attendee data must not be placed in a public demonstration, issue, test fixture or screenshot.

## Visibility and contact sharing

The directory exposes only display name, headline, organisation and networking fields. Email, website, QR token and internal identifiers are excluded from its public profile payload.

A QR scan creates a pending connection. Pending responses do not include either party’s private contact fields. After acceptance, each party receives only the fields the other person has explicitly allowed. Declined connections reveal no contact details.

Disabling directory visibility prevents new discovery through the directory. Existing connection records remain subject to the deployment’s retention policy.

## Expiry and deletion

Profile expiry is enforced by the server for directory visibility, recommendations, active sessions and QR connections. Available choices are event end, seven days, thirty days or persistent-until-deleted.

**Current limitation:** expiry removes access rather than guaranteeing immediate physical erasure. A production operator must add and document automated deletion, backup expiry and account-deletion workflows before promising erasure at a specific time.

## QR codes

Participant QR values contain `relay:` followed by a random 192-bit URL-safe token. They contain no readable name, email, organisation or profile JSON. Rotating a QR invalidates the previous token. An expired token or a token from another event is rejected.

Anyone who obtains a current QR can request a connection while its profile is valid; acceptance remains necessary before contact sharing. A displayed QR should therefore be treated as a bearer capability and not posted publicly.

## Grok and local recommendations

Without complete xAI configuration, recommendations use transparent local rules. With xAI configured, only explicit public networking fields and candidate IDs are intended to be sent to the configured provider. Private contact fields, password data, sessions and QR tokens are not part of the prompt.

A deployment enabling Grok must disclose that processing, assess the provider’s terms and international-transfer implications, and establish an appropriate data-processing basis. Real profiles should not be sent until that review is complete.

## PWA and Android

The service worker never caches `/api/` responses. Native API access is restricted to the exact Capacitor origin and requires HTTPS. Android backup and cleartext traffic are disabled in the prepared native configuration. Browser or operating-system features outside Relay’s control may still retain their own logs or caches.

## Production responsibilities

Before collecting real data, document the controller and contact point, purposes, legal bases, recipients, retention, user rights, hosting locations, breach response and complaint route. Add appropriate access controls, operational deletion, rate limits, monitoring, backup policy and processor agreements. Relay’s technical defaults support privacy but do not by themselves establish legal compliance.
