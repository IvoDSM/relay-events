# Grok integration and honest attribution

## Product role

Grok is intended to help a participant understand which public event profiles may be relevant and why. It can return up to three structured recommendations, each containing:

- an authorised candidate identifier;
- a concise reason grounded in the supplied public fields;
- an editable icebreaker.

Relay does not send the icebreaker automatically. The participant remains in control of every connection request.

## Data boundary

The intended provider input is limited to:

- candidate and current-profile identifiers;
- display name;
- headline;
- organisation;
- what the person is looking for;
- what the person is offering.

Private email, website, password information, session tokens, QR tokens and unauthorised candidates are excluded from the provider request. Profile text is treated as untrusted content rather than instructions.

## Output safeguards

Structured output is schema-validated. Returned candidate IDs are checked against the authorised set. Unknown IDs are discarded and duplicate IDs are removed. Recommendations are not allowed to create new profiles or expose private contact fields.

## Local baseline

When xAI is not completely configured or is unavailable, Relay can use a deterministic local baseline. The interface and stored feedback identify that source as local. The fallback is never labelled or promoted as a Grok response.

## Current verification status

The provider integration path and safeguards have been tested with a mocked provider. **No real xAI call has been made or validated in the current development environment.** The published evaluation result concerns only the deterministic local baseline and makes no Grok quality, latency or availability claim.

## Required next evaluation

Before claiming Grok-powered behaviour, run a separately dated evaluation with the exact configured model. Record the model identifier, date, fixture version, output validity, relevance criteria, failure cases and latency. Keep the local baseline and Grok results separate, and use fictional profiles unless appropriate privacy and provider reviews have been completed.
