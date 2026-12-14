# XSS Bounty Hunter Skill

An agent skill for auditing cross-site scripting the way triagers
judge it: stored, reflected, and DOM XSS, sanitiser bypass and
mutation XSS (mXSS), and attribute/URL-context injection.

Most XSS checklists are payload lists. This kit is a proof chain:
source, sink, encoding context, sanitiser and CSP state, and the
exact victim step. That chain is what separates a paid report from
a self-XSS close.

## Quickstart

```bash
git clone https://github.com/rjrajput-web3/xss-bounty-hunter-skill.git
cd xss-bounty-hunter-skill
python3 -m unittest discover -s tests -v   # 6 self-tests
```

Then load `SKILL.md` into your agent, fill in
`templates/SINK-MAP.md` for the target, and run
`checklists/XSS-AUDIT-CHECKLIST.md` pattern by pattern.

## What's inside

| Path | What it is |
|---|---|
| `SKILL.md` | Agent workflow: map, test, mitigation hunt, prove, report |
| `patterns/` | 5 XSS patterns: root cause, detection, proof bar, fix |
| `checklists/XSS-AUDIT-CHECKLIST.md` | Run-before-you-report checklist |
| `templates/SINK-MAP.md` | Per-surface source/sink/context map |
| `templates/REPORT-TEMPLATE.md` | Report shape with victim step |
| `tests/` | Self-tests for kit structure |

## The 5 patterns

1. Stored XSS via unsanitised rich text / markdown
2. Reflected XSS via context-encoding mismatch
3. DOM XSS via unsafe sinks (source-to-sink in client JS)
4. Sanitiser bypass and mutation XSS (mXSS)
5. Attribute and URL-context injection (javascript: and friends)

## License

MIT. Test only systems you own or are authorised to test.
