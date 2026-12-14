# XSS Audit Checklist

Run before reporting. Any unchecked box that matters = not ready.

- [ ] Source, sink, and encoding context named exactly
- [ ] Execution proven in a victim session (second account for
      stored; victim-clickable URL for reflected/DOM)
- [ ] Victim role and required interaction stated honestly
- [ ] Sanitiser name, version, and config recorded (or none)
- [ ] CSP recorded: unsafe-inline / unsafe-eval present or not
- [ ] Cookie flags noted before claiming session impact
- [ ] Self-XSS ruled out; payload cleaned up after proof
- [ ] Duplicate check: disclosed reports and known issues read
- [ ] Fix matches root cause (encoding, sanitiser, scheme list)
