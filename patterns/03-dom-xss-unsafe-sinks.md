# DOM XSS via unsafe sinks (source-to-sink in client JS)

## Root cause

Client-side code reads attacker-controllable sources (location.hash/search, postMessage, stored values, API fields) and writes them to dangerous sinks such as innerHTML, document.write, insertAdjacentHTML, or framework raw-HTML props, without sanitisation. Server-side filters never see the payload.

## Detection

- Inventory sources and sinks in the JS bundle; trace each pair end to end.
- Check postMessage handlers for missing origin checks feeding a sink.
- Look at hash-based routing, preview panes, and error banners: classic DOM sinks.
- Framework raw-HTML escape hatches (dangerouslySetInnerHTML, v-html, bypassSecurityTrustHtml) deserve a manual trace each.

## Proof bar

A URL (or message from a test page you control) that executes script on the target origin in a fresh browser profile, with source and sink identified in the bundle. A sink with only trusted input is not a finding.

## Fix

Prefer textContent and framework text binding; sanitise with a maintained library when HTML is truly needed; validate postMessage origins; deploy Trusted Types where supported.
