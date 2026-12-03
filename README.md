# Markiq

**Market intelligence. Clearer decisions.**

Markiq is a local-first research and market-analysis workspace for Indian equities. It brings together sector analysis, price-structure research, swing-strategy testing and company fundamentals in one application.

> **Project status:** Baseline copy and rebrand. Existing analytical behaviour is intended to be preserved while the project is evaluated for staged improvements. No strategy-performance claim should be interpreted as a guarantee of future results.

## What Markiq includes

### Sector Map
- Sector and industry grouping for the Indian equity universe.
- Sector performance and relative-strength views.
- Breadth and market-context analysis.
- Sector-related news context.

### Smart Money / Market Structure
- Price-structure concepts such as Break of Structure (BOS) and Change of Character (CHoCH).
- Fair Value Gaps (FVG), order-block and liquidity-sweep style annotations.
- Market and chart context for discretionary research.

These are price/indicator-derived interpretations. They do not reveal actual institutional orders or verified participant identity.

### Swing Strategy Lab
- A library of existing swing-trading strategies.
- Historical signal analysis and backtesting workflows.
- Entry, exit, stop and trade-management logic.
- Strategy reports and comparative analysis.

Backtest results are historical simulations. Data coverage, survivorship bias, corporate actions, transaction costs, slippage, multiple testing and execution assumptions can materially affect results.

### Fundamental Research
- Company financial and operating metrics.
- Peer and industry context.
- Business and financial research utilities.
- Combined fundamental and technical context.

## Technology

The baseline project is a Python application with:
- Python 3.10+
- NumPy and pandas
- A lightweight local HTTP server
- HTML, CSS and JavaScript frontend
- Lightweight Charts for interactive charting
- Market and financial data integrations used by the original modules

See [requirements.txt](requirements.txt) and the installation scripts for current dependencies and setup.

## Getting started

### Windows

1. Install Python 3.10 or newer.
2. Clone the repository:

   ```bash
   git clone https://github.com/raghav7510/MarkIQ.git
   cd MarkIQ
   ```

3. Run the installer:

   ```bat
   install.bat
   ```

4. Start the application:

   ```bat
   run.bat
   ```

### macOS / Linux

1. Install Python 3.10 or newer.
2. Clone the repository:

   ```bash
   git clone https://github.com/raghav7510/MarkIQ.git
   cd MarkIQ
   ```

3. Run:

   ```bash
   chmod +x install.sh run.sh
   ./install.sh
   ./run.sh
   ```

The application is intended to run locally. Consult the startup output and project scripts for the active local URL and port.

## Repository layout

```text
MarkIQ/
├── app.py             # Local application server and routing
├── lab/               # Swing strategies, research and analysis
├── sm/                # Smart Money / price-structure analysis
├── sx/                # Sector and market analysis
├── web/               # Frontend pages and assets
├── docs/              # Project documentation and screenshots
├── requirements.txt
├── install.bat
├── install.sh
├── run.bat
├── run.sh
└── LICENSE
```

## Development principles

1. **Preserve established behaviour:** Existing strategies and workflows should not be casually rewritten.
2. **Improve with evidence:** Changes should address documented limitations and have measurable acceptance criteria.
3. **Test before changing:** Add regression coverage before modifying core analytical logic.
4. **Make data limitations visible:** Record provenance, freshness, missing data and assumptions.
5. **Avoid overclaiming:** Signals and backtests are research tools, not guaranteed predictions or investment advice.

## Roadmap

The initial Markiq baseline should be preserved first. Proposed evaluation areas include:
- Data-source reliability, freshness tracking and validation.
- Corporate-action-aware and point-in-time historical datasets.
- Smart Money signal validation and correct volume-based calculations.
- Robust out-of-sample, walk-forward and portfolio-level backtesting.
- Sector breadth, momentum and earnings intelligence.
- More transparent fundamental research and data provenance.
- UI/UX refinements and automated regression tests.

Roadmap items are proposals, not claims that these features are already implemented.

## Data, privacy and security

- Do not commit API keys, credentials, personal tokens or private datasets.
- Keep local caches and generated data outside version control unless explicitly intended.
- Review external data-provider terms and rate limits before deploying or redistributing data.
- This project does not provide brokerage execution or personalised investment advice.

## Attribution and licence

Markiq is intended as a rebranded copy of the upstream **Market Lab** project:

https://github.com/heysanjeevv/market-lab

The upstream licence and applicable copyright notices must be retained in [LICENSE](LICENSE). This README does not imply that the upstream author endorses Markiq.

## Disclaimer

For educational and research purposes only. Nothing in Markiq constitutes investment, trading, legal, tax or financial advice. Markets involve risk, and simulated performance does not guarantee live results. Verify data and assumptions independently before relying on an analytical output.
