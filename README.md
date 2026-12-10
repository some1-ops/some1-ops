<p align="center">
  <a href="https://sonnev.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg" />
      <img alt="alexander (some1-ops) — Co-founding SONNEV" src="assets/hero-dark.svg" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://sonnev.com"><img src="https://img.shields.io/badge/company-SONNEV-000000?style=flat-square&labelColor=181818&color=F9EAD6" alt="SONNEV" /></a>
  <a href="https://zrea.sonnev.com"><img src="https://img.shields.io/badge/latest-ZREA%20(MIT%20OSS)-7FC8A0?style=flat-square&labelColor=181818" alt="ZREA" /></a>
  <a href="https://nodal.sonnev.com"><img src="https://img.shields.io/badge/Nodal-1%2C663%2B%20Capabilities-F5F1EA?style=flat-square&labelColor=181818" alt="Nodal" /></a>
  <a href="https://gate.sonnev.com"><img src="https://img.shields.io/badge/Gate-Agent%20Policy%20Rails-B39C89?style=flat-square&labelColor=181818" alt="Gate" /></a>
  <a href="https://www.npmjs.com/org/sonnevhq"><img src="https://img.shields.io/badge/npm-%40sonnevhq-A3A6AE?style=flat-square&labelColor=181818" alt="npm @sonnevhq" /></a>
  <a href="https://x.com/sonnevhq"><img src="https://img.shields.io/badge/X-%40sonnevhq-A3A6AE?style=flat-square&labelColor=181818" alt="X @sonnevhq" /></a>
</p>

---

### Yo. I'm Alexander.

I'm **18**, building out of **Nigeria** and shipping globally as co-founder of **[SONNEV](https://sonnev.com)**.

Most people my age are either tweaking their Neovim config for the 47th time or writing LinkedIn threads about how they're *"humbled to announce"* a todo app. Meanwhile, I got slightly too annoyed at bloated AI tooling, sketchy autonomous agents with production API keys, and slow developer workflows—so I started building the infrastructure I actually wanted to exist.

Turns out *"let me fix this one annoying thing"* escalates quickly.

<p align="center">
  <img src="assets/live-terminal.svg" alt="Animated terminal showing some1-ops bio, SONNEV portfolio, and ZREA benchmarks" width="100%" />
</p>

---

### Things I've Actually Shipped (Not Pitch-Deck Vaporware)

| System | What It Actually Does | Status / Receipts |
| :--- | :--- | :--- |
| **[ZREA](https://zrea.sonnev.com)** | *Zero-Bloat Reverse Engineer Anything.* Replaces 200-tool (~3.35 MB) RE MCP servers with **5 tools in 2,154 bytes**, a **4.2 KB `SKILL.md`**, `5.35 ms` SQLite cache, mandatory local PII redaction, and clean-room differential parity testing. | MIT OSS · `npx @sonnevhq/zrea setup` · [Repo](https://github.com/SonnevCo/zrea) |
| **[Gate](https://gate.sonnev.com)** | Deterministic execution barrier & Ed25519 cryptographic audit ledger for autonomous AI agents. Because *"please don't drop prod"* in a system prompt is not security. | Beta · `@sonnevhq/gate` · [MCP Proxy](https://www.npmjs.com/org/sonnevhq) |
| **[Nodal](https://nodal.sonnev.com)** | Universal AI capability registry, CLI (`@sonnevhq/nodal`), Streamable HTTP MCP gateway, and discovery engine indexing **1,663+ verified Agent Skills & MCP servers**. | Beta · `npx @sonnevhq/nodal init` |
| **[Ghostwriter](https://ghostwriter.sonnev.com)** | Strategic communication & negotiation engine that diagnoses leverage before drafting—with strict human-in-the-loop approval so it never emails your investor something feral. | Beta · [ghostwriter.sonnev.com](https://ghostwriter.sonnev.com) |
| **[Messiah](https://messiah.sonnev.com)** | Personal AI assistant in Telegram (`@usemessiah_bot`) that actually takes actions across connected apps—with a hard Approve/Deny barrier on every write, send, or delete. | Beta · [messiah.sonnev.com](https://messiah.sonnev.com) |
| **[ScaleWithMotion](https://scalewithmotion.sonnev.com)** | High-retention video editing studio & social automation pipelines for creators and media brands. | Live · [scalewithmotion.sonnev.com](https://scalewithmotion.sonnev.com) |
| **[Campwork](https://campwork.site)** | University student freelance marketplace with milestone escrow so students can get paid before graduating. | In dev · [campwork.site](https://campwork.site) |

---

### Engineering Principles (Learned the Hard Way)

- **Measure everything or shut up.** If someone claims *"zero bloat"*, show the byte count (`2,154 B`), the latency (`5.35 ms`), and the caveats.
- **Deterministic rails > probabilistic vibes.** AI is great at reasoning; code should handle permissions, redaction, budgets, and verification.
- **Windows is not a second-class citizen.** If your CLI breaks the second someone runs it on `win32` without POSIX pipes, it's unfinished.
- **Keep local open-source cores genuinely free.** ZREA's CLI, 5-tool MCP server, SQLite daemon, analyzers, and clean-room sandbox are MIT-licensed with zero local paywalls.

### Daily Weapons

```txt
Languages   : TypeScript (strict: true, always), JavaScript, SQL, Python, Shell
Runtime     : Node.js 24 (node:sqlite enjoys zero native-gyp pain), Next.js 16, React 19, Tailwind v4
Protocols   : Model Context Protocol (MCP stdio & Streamable HTTP), OpenAPI 3.1, Zod, CDP / Playwright
Infra       : Supabase (Postgres + RLS), Vercel, GitHub Actions, npm (@sonnevhq) & GitHub Packages (@sonnevco)
Design DNA  : Obsidian Glass — pure #000000, warm #F5F1EA, hairline rims, zero purple SaaS slop
```

---

### Backing / Funding / Sponsors (Zero Desperation, Full Transparency)

Look—I'm 18, self-funded, shipping real developer infrastructure and open-source tools out of Nigeria, and co-founding **[SONNEV](https://sonnev.com)** with a chip on my shoulder and an alarming amount of commits.

I'm not begging for coffee money and I don't need a 14-call *"synergy alignment"* loop. **But if you're an angel investor, pre-seed fund, devtool grant program, or open-source sponsor** who likes backing young engineers who ship deterministic agent infrastructure, lean MCP protocols, and live products before most people finish their second tutorial—we should probably talk.

- **Back SONNEV / Angel & Seed Conversations:** [contact.sonnev.com](https://contact.sonnev.com/contact?product=sonnev&from=github-profile) · `alexander@sonnev.com`
- **Sponsor My Open-Source Work (ZREA, Nodal CLI, Gate SDK):** [github.com/sponsors/some1-ops](https://github.com/sponsors/some1-ops)
- **Company GitHub & Packages:** [github.com/SonnevCo](https://github.com/SonnevCo) · [npmjs.com/org/sonnevhq](https://www.npmjs.com/org/sonnevhq)
- **Socials:** [@sonnevhq on X](https://x.com/sonnevhq) · [Instagram](https://instagram.com/sonnevhq) · [YouTube](https://youtube.com/@sonnevhq)

---

<p align="center">
  <sub>If you made it down here, star <a href="https://github.com/SonnevCo/zrea"><strong>SonnevCo/zrea</strong></a> and try <code>npx @sonnevhq/zrea doctor</code>. Your context window will thank you.</sub>
</p>
