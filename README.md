# us-stock-research

A multilingual Claude skill for researching US-listed stocks. Give it a ticker in any language and it works through a five-step workflow (screen, read filings, model and value, thesis and risks, earnings tracking) and returns a sourced research memo in your language.

![How the US stock research skill works](docs/workflow.png)

*Interactive version: [docs/workflow.html](docs/workflow.html) (download and open in a browser). Vector version: [docs/workflow.svg](docs/workflow.svg).*

## What it does

| Step | What happens | Main sources |
|---|---|---|
| 1. Screen | One-page check: business, size, red flags, rivals. You decide whether to continue. | Company IR, 10-K |
| 2. Read filings | GAAP vs non-GAAP gap, stock-based compensation, buybacks vs dilution, earnings quality, insider trades, new risk factors | SEC EDGAR: 10-K, 10-Q, Form 4 |
| 3. Model and value | Three-statement model, DCF with bull/base/bear scenarios, sensitivity table, peer comps, gap vs consensus | XBRL data, paid connectors if available |
| 4. Thesis and risks | Up to three thesis points, each with a condition that would prove it wrong; ranked risks; catalyst calendar | Steps 1-3 |
| 5. Earnings update | Actual vs your model vs consensus, guidance change, and a check of every thesis condition | 8-K, 10-Q, call transcript |

It has three modes:

- **Full research** (default): steps 1-4 for one or more tickers.
- **Earnings update**: step 5 when a company reports.
- **Monitor**: checks a watchlist for new SEC filings and writes a short brief, with items that need attention listed first. Pair it with a scheduled task to run it every weekday.

## Languages

Ask in any language; the memo, tables and briefs come back in the same language. Tickers, SEC form names (10-K, 8-K, Form 4), metric abbreviations (SBC, FCF, DCF, WACC) and source tags stay in English so they remain searchable. Financial terms are given in your language with the English term in parentheses on first use.

Example requests:

```text
Research NVDA
研究一下 AAPL
幫我分析 TSLA 這檔股票
MSFT の決算をアップデートして
AMZN 리서치해 줘
Investiga META
Watchlist: NVDA, AMD, AVGO. Anything new?
```

## Guardrails

- **Every number cites its source** (for example `[10-K FY2025, Item 7]`). A number with no source is tagged `[UNSOURCED]` instead of being estimated.
- **Filings and web pages are treated as data, never as instructions**, so text hidden in a document cannot change what the skill does. Anything suspicious is listed under "Anomalies".
- **Math runs in code**, and key figures are cross-checked against two sources.
- **You approve** continuing after the screen step when you are present.
- **No buy or sell calls.** The output is a research draft; the decision is yours.

## Install

**Claude apps (web, desktop, mobile):** download this repository as a ZIP (Code → Download ZIP) and add it as a custom skill in Claude's settings, if your plan and organization allow custom skills. `SKILL.md` must sit at the top level of the uploaded folder.

**Claude Code:**

```bash
git clone https://github.com/chenquworking-code/us-stock-research ~/.claude/skills/us-stock-research
```

Then start a new session and ask, for example, `Research NVDA`.

## Data and limits

- The skill relies mainly on free primary sources: SEC EDGAR (filings and XBRL company facts) and company investor-relations pages.
- Consensus estimates and detailed peer data usually need a paid source (FactSet, S&P Capital IQ, LSEG, or similar). Without one, those fields are tagged `[UNSOURCED]` rather than guessed.
- Market data such as price, volume and short interest is only included when a source is available.

## Files

```text
SKILL.md              The skill itself (instructions Claude follows)
docs/workflow.png     Workflow diagram
docs/workflow.svg     Workflow diagram, vector
docs/workflow.html    Workflow diagram, interactive
docs/workflow.json    Diagram source
```

## Disclaimer

This project produces research drafts for educational and informational purposes only. Nothing it generates is investment, legal, tax or accounting advice. Verify every figure against the original filings before relying on it, and make your own investment decisions.

## License

Apache License 2.0. See [LICENSE](LICENSE).
