# Causal Inference: Donald Trump and the Cryptocurrency Market

This repository explores potential causal relationships between Donald Trump's public statements or policy-related events and cryptocurrency market behavior. The analyses combine event studies, macroeconomic context, and heterogeneous treatment-effect modeling using Jupyter notebooks.

> **Note:** A causal association in these notebooks should not be interpreted as proof that a statement or event caused a market movement. Cryptocurrency prices are influenced by many simultaneous factors, and observational estimates remain subject to omitted-variable and selection bias.

## Repository overview

| File | Description |
|---|---|
| `Causal Impact Analysis Event 1.ipynb` | Causal-impact analysis for the first Donald Trump-related event. |
| `Causal Impact Analysis Event 2.ipynb` | Causal-impact analysis for the second Donald Trump-related event. |
| `Causal Impact Analysis Event 3.ipynb` | Causal-impact analysis for the third Donald Trump-related event. |
| `Causal Impact Analysis Event 4.ipynb` | Causal-impact analysis for the fourth Donald Trump-related event. |
| `Causal Impact Macroecon.ipynb` | Analysis incorporating macroeconomic variables as context or comparison factors. |
| `Causal Impact EconML` | EconML-based analysis of heterogeneous treatment effects. |

## Methods

The notebooks appear to use the following causal-inference approaches:

- **Event impact analysis** — compares cryptocurrency outcomes before and after selected events.
- **Counterfactual estimation** — examines what market outcomes may have looked like without an intervention.
- **Macroeconomic controls** — considers broader economic conditions that may affect crypto markets.
- **EconML** — explores heterogeneous or conditional treatment effects with machine-learning estimators.
- **Data visualization** — uses plots to communicate trends, model estimates, and uncertainty.

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/herifauzan/causalinference-donaldtrump-kripto.git
cd causalinference-donaldtrump-kripto
```

### 2. Install common dependencies

The notebooks use Python and data-science libraries. A typical environment can be installed with:

```bash
pip install jupyter pandas numpy matplotlib seaborn scipy statsmodels yfinance
```

Some notebooks may also require additional packages. A suitable EconML environment can be created with:

```bash
pip install econml scikit-learn
```

The repository does not currently include a `requirements.txt` or environment lock file, so package versions may need to be adjusted based on the runtime.

### 3. Launch Jupyter

```bash
jupyter notebook
```

Open one of the `.ipynb` notebooks and run its cells from top to bottom.

## Recommended workflow

1. Start with an individual event notebook to understand the event-study setup.
2. Review the intervention date, pre-intervention period, and comparison period in each notebook.
3. Inspect the market and control variables used to construct the counterfactual.
4. Compare results across events and with the macroeconomic analysis.
5. Consult the EconML notebook for conditional or heterogeneous-effect estimates.

## Interpretation guidelines

- Review the pre-intervention trend and model fit before interpreting estimated effects.
- Check whether public, economic, or market news coinciding with the event could explain the result.
- Assess sensitivity to alternative event dates, sample windows, and control series.
- Use confidence intervals or posterior intervals where provided.
- Distinguish a short-term market reaction from persistent causal impact.

## Data

The notebooks may retrieve cryptocurrency and/or financial data through external APIs or Python packages. Because live data sources can change, rerunning a notebook may produce results that differ from earlier outputs. Where datasets are downloaded or cached, note the retrieval date and source before publishing an analysis.

## Reproducibility

To improve reproducibility:

- Pin package and library versions.
- Record exact cryptocurrency symbols and trading venues.
- Save raw data alongside or within the analysis pipeline.
- Store event timestamps and timezone assumptions explicitly.
- Preserve notebook outputs and record random seeds.
- Report uncertainty and sensitivity analyses.

## Contributing

Contributions are welcome. Useful additions include:

- A `requirements.txt` or Conda environment file.
- Clear event names and dates.
- Data-source documentation.
- Robustness and placebo tests.
- Sensitivity analysis for the pre/post windows.
- Consolidated plotting and reusable utility functions.

## License

No license is currently specified in this repository. Please contact the repository owner before reusing or distributing substantial parts of the code.
