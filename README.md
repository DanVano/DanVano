# Hi, I'm Daniel

Software developer in Vancouver, British Columbia, with an IT and infrastructure background. I
build C#/.NET systems, mobile apps, and Python tools, mostly for problems I ran into first as the
person supporting the software.

The thing I care most about in my own code is that it fails loudly. A program that turns an error
into an empty result will quietly poison your data, so I would rather it stop and tell you what
went wrong. That, secure defaults, and real test suites are most of what I'm optimizing for.

## Projects

**[Grocery Sense](https://github.com/DanVano/Grocery_Sense)** is a .NET 10 / MAUI Blazor Hybrid
app for Android and iOS. It scans grocery receipts, learns what you normally pay, matches flyer
deals against your list, and plans a shopping trip and a week of meals around what's actually on
sale. No accounts and no server of mine in the middle. Azure Document Intelligence for OCR, SQLite
with a hand-written migration ledger, fuzzy product matching, decimal-safe money handling end to
end, and an xUnit suite that runs on every push. It's a full C# port of a
[Python/Tkinter prototype](https://github.com/DanVano/Grocery_Sense_prototype_python) I built
first.

**WinRxUpdate** *(work, private)* is an internal .NET platform I designed and built as sole
developer. It updates pharmacy software across every machine at 15 client sites from one
internet-facing dashboard, instead of a technician touching each machine after hours. Three tiers,
mutual TLS with certificate pinning, SHA-256 signed artifacts, Native AOT services, and 540+
automated tests gating the publish. In production. Employer-owned, so it's described here and not
linked.

**[AudioProgram](https://github.com/DanVano/AudioProgram)** is a Python/PyQt6 desktop app that
turns a Shazam export into a clean, tagged MP3 library. Downloads land in staging for review
before anything touches the real library, every rename and move goes into an append-only undo
ledger, file replacement is atomic, and 240+ tests run in CI.

## Systems work you can't see on this profile

Most of the architecture I'm proudest of is employer-owned and private, so here's the short
version of what it involved:

- **Certificate-based device trust.** A self-issued CA for pharmacy POS terminals, so a till
  proves what it is before it can transact, and a lost device can be revoked centrally.
- **Offline-first sync with server-side revalidation.** Tills keep selling through a network
  outage and reconcile on reconnect; the server never trusts a client-computed total, it
  recomputes it.
- **Event-sourced inventory.** Stock as an append-only ledger rather than a mutable count, so
  every discrepancy has a traceable cause.
- **Fail-closed security posture.** No plaintext control traffic, no default credentials, and
  dependency pinning with CVE review before upgrades.

Happy to walk through any of it in detail.

## Tools

C# · .NET 10 · ASP.NET Core · MAUI Blazor · Python · PowerShell · SQLite · PostgreSQL · xUnit ·
pytest · Azure / Microsoft 365 · GitHub Actions

dvanovcan@gmail.com
