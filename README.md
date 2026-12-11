# ARAKS Edge Fusion · PHASE0

A browser-based research terminal for tracking displayed liquidity in perpetual futures. The original PHASE0 follows qualifying price-level concentrations through observed touches, execution matches, replenishment, absorption and sweeps.

## Run locally

From the repository root, run `python -m http.server 8000 --bind 127.0.0.1` and open `http://127.0.0.1:8000/`. The standalone entry point is `index.html`.

## Modes and controls

- **Open lifecycle demo** loads the original deterministic synthetic scenarios and requires no live exchange feed.
- **Start live WIDE → DEEP** discovers public Binance USDⓈ-M markets and tracks selected liquidity zones. Bybit and OKX supply secondary observations where available.
- **Stop** closes the active scan. Symbol search, filters, sorting, display density, per-symbol charts, the price ladder, timeline, and evidence export remain available.

## Interpretation

Public depth aggregates orders by price. Attribution and lifecycle flags describe observable responses of those aggregates. Path, cost, and reward-to-risk estimates depend on the displayed book and original configured rules. Probability, predictive accuracy, and profitability remain unvalidated. Venue availability and browser storage durability vary by environment.

## Verification and release

The working copy retains the original inline stylesheet and embedded worker byte for byte. Interface translations preserve the controls and research model. Publishing the standalone HTML also exposes its embedded research source. The existing GitHub Pages deployment path is used when a release is approved.

**Author** Grigor Hindoyan. No open-source license is granted.

© 2026 Grigor Hindoyan. All rights reserved.
