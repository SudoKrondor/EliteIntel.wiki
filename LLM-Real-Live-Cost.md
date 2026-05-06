# Software is free, but cloud LLMs are not.
## How Much Does Elite Intel Really Cost to Run?
*(Real numbers - xAI/Grok, November 2025)*

> ⚠️ **These prices are specific to xAI/Grok.** OpenAI and Anthropic/Claude have different pricing models and token rates. Actual costs for those providers may be higher or lower. A comparable breakdown for those providers is not yet available.
>
> Running a **local LLM via Ollama** is free (electricity and hardware costs aside). No tokens, no billing.

---

Cloud LLM cost breakdown based on real xAI usage:

| Type of voice command / event | What happens behind the scenes | Approx. cost per event (USD) | Cost in plain English |
|---|---|---|---|
| Normal command or quick query ("Open FSS", "Honk", "Jump", "How much fuel?") | Tiny fresh prompt + huge cached system prompt + tiny answer | **$0.00006 – $0.00009** | Less than one tenth of a cent. 10,000–15,000 of these = 1¢ |
| Sensor ping / small data update (new body scanned, cargo changed) | Super-light fresh part (~150–300 new tokens) | **≈ $0.00006** | ~16,000 of these = 1¢ |
| Full data analysis (DSS results, exobiology report, carrier route calc) | 1,900–2,200 fresh tokens + 100–200 token answer | **$0.00040 – $0.00050** | 2,000–2,500 of these = 1¢ |
| Absolute worst-case single call (nothing cached, long answer) | ~4,500 fresh tokens + 300 token answer | **≈ $0.0013** | Still only one eighth of a cent |

## Real-Life Play Session Costs (xAI)

| Session length / style | Approx. interactions | Total cost (USD) | Approximate equivalent |
|---|---|---|---|
| 2-hour casual run | ~300 light commands + 20 analyses | **$0.04 – 0.06** | Less than a piece of candy |
| 6-hour expedition (high interaction) | ~1,200 interactions | **$0.18 – 0.25** | Less than a bottle of water |
| 30-hour fleet carrier trip | ~6,000 interactions | **$0.90 – 1.30** | Less than a coffee |
| One full month of daily flying (4h sessions) | ~30,000 interactions | **$5.00 – 8.00** | One specialty coffee drink |

## Summary

- Daily use costs less than typical in-game ship insurance premiums.
- The most expensive part of this setup is electricity, not the LLM.
- Extended daily use amounts to approximately one coffee per month.
- Local LLM operation is available at no API cost.

---
*xAI pricing used for calculations (Nov 2025):*
- Input tokens: $0.20 / million
- Cached input tokens: $0.05 / million
- Output tokens: $0.50 / million

----
Community 👉[**Matrix**](https://matrix.to/#/#krondor:matrix.org)👈
