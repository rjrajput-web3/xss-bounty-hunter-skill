---
name: xss-bounty-hunter
description: Audit web apps for stored, reflected, and DOM XSS, sanitiser bypass / mXSS, and attribute/URL-context injection. Use when a target renders user content, reflects parameters, or ships a rich client.
---

# XSS Bounty Hunter

XSS pays when you prove execution in someone else's session on the
target origin. An alert box in your own account is a lead, not a
finding. This skill forces the source, sink, context, and victim
chain into the open before you report.

## Workflow

1. **Map sources and sinks** with `templates/SINK-MAP.md`: every
   user-controlled field and parameter, where it renders, for whom,
   in what context (body, attribute, script, URL, DOM sink).
2. **Run the 5 patterns** in `patterns/` in order: stored,
   reflected, DOM, sanitiser/mXSS, attribute/URL context.
3. **Hunt mitigations before claiming**: auto-escaping, sanitiser
   name/version/config, CSP (is unsafe-inline present?), Trusted
   Types, cookie flags. Note which survive your payload.
4. **Prove impact** with two test accounts where stored, one
   victim-clickable URL where reflected/DOM. Execution in the app
   origin, victim role named, interaction stated honestly.
5. **Report** with `templates/REPORT-TEMPLATE.md`: exact request
   or URL, sink context, sanitiser/CSP state, victim step, fix.

## Rules

- In-scope assets and test accounts only; never store payloads
  where real users will trigger them. Clean up after proof.
- No cookie theft from real users, no worming, no persistence
  beyond the proof the program asks for.
- Self-XSS and click-heavy chains: state them as they are or
  drop them. A pattern match is a lead, not a finding.
