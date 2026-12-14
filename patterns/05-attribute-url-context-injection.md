# Attribute and URL-context injection (javascript: and friends)

## Root cause

User data lands in href/src/action attributes or unquoted attributes. Even with HTML escaping, a javascript: or data:text/html URL executes on click, and unquoted attributes allow breaking out into event handlers. Profile links, redirect targets, and markdown links are the usual surfaces.

## Detection

- Map every user-controlled URL field and where it renders (profile, comment links, markdown, redirects).
- Test scheme allowlisting, not blocklisting: case, whitespace, control characters, and entity tricks before the scheme.
- Check unquoted or partially quoted attributes in templates and client-side string building.
- Confirm click requirement and victim role; a self-click-only link in your own profile is weaker than one rendered to others.

## Proof bar

Payload link rendered to a victim account that executes script on click (state the click honestly), or attribute breakout executing without click. Name the field, the rendering page, and the missing scheme/quote control.

## Fix

Allowlist URL schemes (http/https/mailto) after normalisation, always quote attributes, and encode attribute values. Add rel=noopener on user links.
