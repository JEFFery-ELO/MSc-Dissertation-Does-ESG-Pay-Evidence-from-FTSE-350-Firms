# Does ESG Pay? ESG Performance and Financial Performance in FTSE 350 Firms (FY2015–FY2025)

MSc Financial Technology dissertation, Manchester Metropolitan University (dissertation mark: 92%).
**Author:** Eloghosa Jeffery Godwin

📄 **[Read the full dissertation (PDF)](Godwin_MSc_Dissertation_ESG_FTSE350.pdf)**

## Research question

Do UK companies with stronger Environmental, Social and Governance (ESG) performance also deliver stronger financial performance? Does the answer depend on company size, on how environmentally exposed the sector is, or on the introduction of mandatory climate disclosure (TCFD)?

## Data

- **Sample:** 205 non-financial FTSE 350 companies, 2,255 firm-years, FY2015–FY2025
- **Source:** LSEG (Refinitiv) Workspace: ESG score and E, S and G pillar scores, controversies score, ROA, ROE, total assets, debt, capex, market capitalisation and board size
- **Financial performance measures:** Return on Assets (ROA), Return on Equity (ROE) and Tobin's Q

> The LSEG data is licensed, so it is **not included** in this repository. The code documents the expected file layout and checks it before running.

## Methods

- Wide-to-long panel reshape with layout validation and a full cleaning audit trail
- Pooled OLS, Random Effects and Fixed Effects estimators compared side by side
- Diagnostic tests: VIF, Modified Wald, Wooldridge, Pesaran CD, Jarque–Bera and Hausman (FE vs RE)
- Two-way (firm and year) fixed effects with **Driscoll–Kraay** standard errors
- Moderation analysis: FTSE 100 vs FTSE 250, environmentally sensitive sectors, post-TCFD period
- Robustness checks: lagged ESG, COVID-year exclusion, capital intensity and growth controls, sample-window sensitivity, controversy decomposition and IV-GMM

## Key findings

1. **The simple comparison and the stricter one disagree.** Pooled OLS suggests higher-ESG firms earn a higher ROA. Once firm and year fixed effects are controlled for, the relationship turns slightly **negative** (about −0.03 percentage points of ROA per ESG point). The apparent "ESG premium" mostly reflects *which* firms score highly, typically larger and more established companies, rather than ESG improvements themselves.
2. **There's no significant within-firm effect on ROE**, and only a weak negative association with Tobin's Q.
3. **Context matters.** ESG is positively associated with ROE among **FTSE 100** firms and in **environmentally sensitive sectors** (Energy, Basic Materials, Utilities), where environmental and social pillar scores are also positively linked to ROA and ROE.
4. **Caveat:** the negative ROA result weakens when COVID years (2020–2022) are excluded or when ESG is lagged by one year, so it should be read as an association, not a causal effect.

## Repository contents

| File | Description |
|---|---|
| `MSc_ESG_FTSE350_Dissertation.ipynb` | Full analysis pipeline in a single notebook cell |
| `Godwin_MSc_Dissertation_ESG_FTSE350.pdf` | The full dissertation |
| `requirements.txt` | Python packages needed |

## How to run

**Google Colab (easiest):** open the notebook in Colab, upload your LSEG extract, set `RAW_FILE` to its file name and run the cell. `linearmodels` installs automatically if it's missing; Colab already has the other packages.

**Locally:**

```bash
pip install -r requirements.txt
jupyter notebook MSc_ESG_FTSE350_Dissertation.ipynb
```

All tables (CSV/Excel) and figures (PNG) are written to an `outputs/` folder.

## Tools

Python · pandas · NumPy · statsmodels · linearmodels · SciPy · matplotlib · seaborn
