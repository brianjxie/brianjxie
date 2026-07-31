## Brian Xie

**I build research tools where the model reads and code decides.**

Applied AI for investment research. The pattern I keep coming back to: give the language model
exactly one job — read a source document and report what it says — and write ordinary code for
everything on both sides of it. Matching, arithmetic, screening, date logic, dedup, and every
document build stay deterministic. Verification runs in layers, and code applies the verdict,
never the agent that produced the value.

That split keeps the billed surface small. It also means a program can check most of the failure
modes, which is the part a human can't afford to do by hand.

---

### What's here

**[finance-showcase](https://github.com/brianjxie/finance-showcase)** — architecture and
agent-harness record for **financeAI**, a buy-side equity research platform: nine Claude Code
skills over a per-analyst coverage database, plus a local cockpit that queues them as detached
background agent runs and funnels what they find into one review inbox. ~70k lines, 53 tables,
92 test suites, one developer. No agent writes to the database, and most of the design follows
from that single rule.

**[earnings-summary](https://github.com/brianjxie/earnings-summary)** — one of those skills,
extracted and runnable. A company's quarterly release and call transcript become a buy-side memo,
with beat/miss computed in Python and a verbatim source quote behind every number.

**[curio-showcase](https://github.com/brianjxie/curio-showcase)** — engineering record for
[Curio](https://trycurioapp.com), a social taste platform shipped to the iOS App Store. AI brought
in only where a deterministic rule couldn't keep up.

The financeAI monorepo itself stays private, because it holds a working analyst's coverage data.
The showcase documents the engineering in full, and individual skills get extracted, sanitized,
and published standalone.

---

📧 [brianxie45@gmail.com](mailto:brianxie45@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/brianjxie/)

Happy to walk through any of it live, including what didn't work.
