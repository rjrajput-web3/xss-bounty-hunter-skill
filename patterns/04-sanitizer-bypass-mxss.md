# Sanitiser bypass and mutation XSS (mXSS)

## Root cause

A sanitiser parses attacker HTML in one context (server, or a detached document) and the browser re-parses the serialised result in another (innerHTML in a live page, foreign content such as SVG/MathML, template or noscript contexts). Parser differences mutate 'safe' markup into active content. Misconfigured allowlists (extra tags, attributes, or schemes) are the simpler variant.

## Detection

- Identify the sanitiser, version, and exact allowlist config; custom regex 'sanitisers' are a finding waiting to happen.
- Test foreign-content elements, formatting-element nesting, and context changes between sanitise-time and render-time.
- Check whether sanitised output is later inserted via innerHTML into a different parsing context than it was cleaned in.
- Verify the fix version: known mXSS CVEs in old sanitiser releases are in-scope gold when the deployed version is old.

## Proof bar

Stored or reflected payload that survives the deployed sanitiser and executes on render, with sanitiser name/version/config and the mutation step explained. A payload the sanitiser strips is a negative result: log it, do not report it.

## Fix

Use a current, maintained sanitiser with a minimal allowlist, sanitise in the same parsing context as rendering where possible, and keep it patched. CSP with no unsafe-inline limits blast radius.
