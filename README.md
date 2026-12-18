# Hi, I'm Daniel

IT support specialist and AI-assisted developer in Vancouver, British Columbia. I plan C#/.NET
systems, mobile apps, and Python tools, mostly for problems I ran into first as the person
supporting the software. Claude Code and Codex write most of the code; I write the plan, test
every release, and support what ships.

The thing I care most about in what I ship is that it fails loudly. A program that turns an error
into an empty result will quietly poison your data, so I would rather it stop and tell you what
went wrong. That, secure defaults, and real test suites are most of what I'm optimizing for.

**Portfolio with screenshots of everything below: [danvano.github.io](https://danvano.github.io)**

## Work projects

Built at Pharmolution Systems for its sister company Alttek, an IT services company for health care in Western Canada. The source is private, so these link to my
portfolio instead.

- **[WinRxUpdate](https://danvano.github.io/projects/winrxupdate/)** updates pharmacy dispensing
  software on every workstation at every site from one dashboard, instead of a technician remoting
  into each PC after hours. Three tiers over mutual TLS with its own PKI, signed packages, Native AOT
  services and 906 automated tests. Sole developer. Live at 18 pharmacies, where a release now
  takes 5 to 8 minutes to schedule and check.
- **[Pharmacy Cold-Chain Compliance Platform](https://danvano.github.io/projects/pharmacy-compliance/)**
  records fridge and freezer temperatures from wireless sensors, escalates alerts until staff
  respond, and turns daily reviews into signed monthly PDF logs. Blazor, PostgreSQL and offline-first
  SQLite at each pharmacy, with 766 tests. Live trial on real sensors.
- **[Atera Kanban Extension](https://danvano.github.io/projects/atera-kanban/)** puts our help desk
  tickets on a drag-and-drop Kanban board inside Edge. Blazor WebAssembly plus a small .NET companion
  that keeps the API token out of the browser. Used by the support team every day.
- **[Offline-First Ticket App](https://danvano.github.io/projects/ticket-system/)** lets pharmacy
  staff raise a support ticket without an account. Tickets wait on disk through outages and land in
  Atera with the PC's diagnostics attached.
- **[Alttek Website](https://danvano.github.io/projects/alttek-website/)** moved the company site
  off Weebly into hand-written HTML, CSS and JavaScript with a hardened PHP contact form. Live at
  [alttek.ca](https://alttek.ca).
- **[Diecast Collector Storefront](https://danvano.github.io/projects/diecast-storefront/)** is a
  custom Shopify theme with maker, brand and model navigation for about 6,000 one-of-a-kind cars,
  plus store setup automation that only writes when you tell it to.

## Personal projects

- **[Grocery Sense](https://github.com/DanVano/Grocery_Sense)** is a .NET 10 / MAUI Blazor Hybrid
  app for Android and iOS. It scans grocery receipts, learns what you normally pay, matches flyer
  deals against your list, and plans a shopping trip and a week of meals around what's actually on
  sale. Azure Document Intelligence for OCR, SQLite with a hand-written migration ledger, fuzzy
  product matching, decimal-safe money handling and 700 tests in CI. It's a full C# port of a
  [Python prototype](https://github.com/DanVano/Grocery_Sense_prototype_python) I built first,
  which has 740 tests of its own.
- **[AudioProgram](https://github.com/DanVano/AudioProgram)** is a Python/PyQt6 desktop app that
  turns a Shazam export into a clean, tagged MP3 library. I hand-coded the early versions; later
  ones are AI-assisted. Downloads land in staging for review
  before anything touches the real library, every rename and move goes into an append-only undo
  ledger, file replacement is atomic, and 240+ tests run in CI.

## Tools

C# · .NET 10 · ASP.NET Core · Blazor · .NET MAUI · Python · JavaScript · PowerShell · SQLite ·
PostgreSQL · Entity Framework Core · Shopify Liquid · xUnit · pytest · Azure / Microsoft 365 ·
GitHub Actions · mutual TLS and PKI

dvanovcan@gmail.com
