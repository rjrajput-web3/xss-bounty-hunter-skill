# Reflected XSS via context-encoding mismatch

## Root cause

A request parameter is reflected into the page with encoding that is correct for one context (HTML body) but wrong for the actual sink context (attribute, JavaScript string, URL, CSS). Framework auto-escaping is bypassed by raw-output helpers or string-built markup.

## Detection

- Find every reflection of request data: search, error, redirect and preview pages first.
- Identify the exact sink context before choosing a probe; body, quoted attribute, unquoted attribute, script, and URL contexts each need different breakouts.
- Grep templates for raw/unescaped output helpers and string concatenation into markup.
- Check error pages and JSONP/JSON content-type confusion on API responses rendered in a browser.

## Proof bar

A single victim-clickable URL on the target origin that executes script in the victim's session, with the reflected parameter and sink context named. Note any user interaction beyond one click honestly.

## Fix

Use context-aware auto-escaping templates, never raw-output user data, quote all attributes, and encode for the specific sink context. Serve APIs with correct content types and nosniff.
