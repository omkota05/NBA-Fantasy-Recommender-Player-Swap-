# 🏀 NBA Fantasy Helper Pipeline

> A mathematical and AI-driven edge for your Fantasy Basketball league.

This pipeline calculates algorithmic player values, identifies breakout waiver wire targets, recommends roster drops, and uses an LLM to evaluate the pros and cons of potential swaps.

---

## Features

| Feature | Description |
|---------|-------------|
| Advanced Metric Generation | Custom Dynamic Performance Index (DPI) for true current player value |
| Daily Waiver Report | Flags players as "Skyrocketing", "Heating Up", or "Crashing" |
| Smart Swap Recommender | Pairs best available free agents with your roster's weakest links |
| LLM Deep Dive Analysis | Llama-3 verdicts, trade-off analysis, and trash-talk lines |
| Backtesting Engine | Validates DPI correlation and accuracy against historical data |

---

## The Math: Dynamic Performance Index (DPI)

The DPI Framework moves beyond basic season averages by computing four components:

| Component | Formula | Description |
|-----------|---------|-------------|
| Baseline Talent (B_season) | Trimmed Mean (±5%) | Season Fantasy Points, outliers removed |
| Weighted Form (P_recent) | Weighted moving average | Last 5 games, most recent weighted highest |
| Trajectory Score (T_slope) | Linear regression slope | Last 10 games — catches breakouts/slumps early |
| Risk Penalty (V_penalty) | Coefficient of Variation (capped 10%) | Volatility discount |

**Master Formula:**

```
DPI = [(0.4 * Baseline) + (0.6 * Form) + (2.0 * Trajectory)] * (1 - Risk)
```

---

## Installation

```bash
pip install nba_api huggingface_hub pandas scipy numpy
```

### API Keys Required

- **Hugging Face Token**: Required to call the LLM (`meta-llama/Meta-Llama-3-8B-Instruct` by default).
  In Google Colab, add it to your Secrets tab as `HF_TOKEN`.

---

## Usage

Run the notebook cells sequentially:

```
1. Setup & Imports         — Install requirements, set up environment
2. Block List              — Update TAKEN_PLAYERS_RAW with owned players in your league
3. Config & Model Loader   — Load API keys, spin up Hugging Face Inference Client
4. DPI Engine              — Load scoring rules and math functions
                             (adjust calculate_custom_fpts for your league's scoring)
5. Daily Report            — Update MY_ROSTER and UNDROPPABLES with your current team
                             Outputs top waiver targets and your weakest links
6. My Team Analyzer        — DPI-ranked list for your roster specifically
7. Swap Recommender        — Suggests direct 1-for-1 swaps
                             e.g. "Add Donovan Mitchell 🔄 Drop Aaron Wiggins"
8. The Closer (Deep Dive)  — Feeds swap box scores into LLM for human-readable analysis
                             including minutes/efficiency sustainability
9. DPI Backtest Engine     — (Optional) Runs predictive simulation to test accuracy
```

---

## Customization

### League Scoring
Update multipliers in `calculate_custom_fpts` to match your league's points system:

```python
# Example: change steals/blocks value
STEAL_PTS = 3.0   # default: 2.0
BLOCK_PTS = 3.0   # default: 2.0
```

### Speed vs. Depth
Adjust `PLAYER_SAMPLE_SIZE` in the Daily Report cell:

```python
PLAYER_SAMPLE_SIZE = 300   # fast (200–450 recommended)
PLAYER_SAMPLE_SIZE = None  # scan all active players (slower, API rate limits apply)
```

### LLM Selection
Swap models by changing `ACTIVE_MODEL` in the Model Loader cell:

```python
ACTIVE_MODEL = "meta-llama/Meta-Llama-3-8B-Instruct"  # default
ACTIVE_MODEL = "google/gemma-7b-it"                    # alternative
ACTIVE_MODEL = "microsoft/Phi-3-mini-4k-instruct"      # lighter alternative
```

---

## Notes

- Best run in **Google Colab** or a local Jupyter Notebook environment.
- NBA data is fetched via `nba_api` — be mindful of rate limits when scanning large player pools.
- The DPI model is designed for **points-based** fantasy leagues. Category leagues may require formula adjustments.
