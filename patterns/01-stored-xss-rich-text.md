# Stored XSS via unsanitised rich text / markdown

## Root cause

User content (profile, comment, ticket, filename) is saved and later rendered as HTML for other users, often through a markdown or rich-text pipeline that allows raw HTML, event handlers, or unsafe link schemes. The payload fires in a victim's authenticated session, so impact is account-level, not self-XSS.

## Detection

- Map every field that renders for a different user or role (admin views pay most).
- Test the full pipeline: input, storage, markdown conversion, sanitiser, template output. Bugs hide between stages.
- Probe allowed tags/attributes systematically, then link schemes and image sources.
- Check secondary renderers: email digests, PDF export, mobile webviews, admin panels.

## Proof bar

Two test accounts: attacker stores the payload, victim account (ideally higher privilege) opens the page and script executes in the app origin. Screenshot or recording plus the stored request. Self-XSS only = no report.

## Fix

Render user content as text by default; if rich text is required, sanitise with a maintained allowlist sanitiser on output, restrict link schemes to http/https/mailto, and add a strict CSP as defence in depth.
