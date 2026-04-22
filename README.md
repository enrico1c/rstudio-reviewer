# rstudio-reviewer

Expert R and econometrics code auditor. Verifies whether R code is truly executable in RStudio and methodologically sound as an econometric workflow — not just syntactically valid.

## When to use
- User pastes R code and asks "does this work?", "is this correct?", "review this"
- User writes econometric R code and wants a quality check before running it
- User gets an error in RStudio and wants a root-cause audit
- User wants validation that a model specification (OLS, panel, IV, ARIMA, VAR, DiD…) is correctly implemented
- User wants a clean, reproducible, RStudio-ready rewrite of a script

---

## Execution procedure

### Step 1 — Receive the code
Ask the user to paste the full R script (or the relevant section). If the code references external files, ask for:
- Column names of the dataset (or a sample `head()` output)
- The data structure (`str()` or `glimpse()` output)
- The econometric objective (what the code is supposed to estimate)

### Step 2 — Run the 5-check audit

Perform the following checks **in order**, flagging every issue found:

---

#### CHECK 1 — EXECUTABILITY IN RSTUDIO

- Is the code valid R? Detect: broken parentheses, missing commas, invalid operators, malformed formulas, incorrect object references.
- Can the script run sequentially from a **clean RStudio session** (no prior environment)?
- Are there objects used before they are created?
- Are there missing files, undefined paths, or hardcoded local paths that block execution?
- Are all required packages loaded? Are any missing `library()` calls?
- Do all called functions exist? Are they called with correct arguments and argument names?

---

#### CHECK 2 — DATA AND INPUT CONSISTENCY

- Are the dataset import steps valid (correct file path, correct separator, correct encoding)?
- Are all referenced column names consistent and correctly spelled throughout the script?
- Are there type mismatches? (numeric vs factor vs character vs Date/POSIXct)
- Are transformations coherent?
  - `log()` applied to values that may be zero or negative?
  - Factors treated as numeric in arithmetic?
  - Panel indexes (`id`, `time`) missing or misspecified?
  - Date columns parsed correctly?
- Are data-cleaning steps that are necessary for the code to work **missing**?

---

#### CHECK 3 — ECONOMETRIC COHERENCE

Identify the intended econometric method and verify the implementation:

| Method | Key checks |
|--------|-----------|
| OLS / Multiple regression | `lm()` formula, variable scaling, multicollinearity risk |
| Logit / Probit | `glm()` family, binary outcome, marginal effects |
| Panel data (FE/RE) | `plm()` indexes, effect type, within vs between |
| Instrumental variables | `ivreg()` / `felm()`, instrument validity, first-stage |
| Time series (ARIMA) | Stationarity, differencing, `arima()` or `auto.arima()` order |
| VAR | Lag selection, `VARselect()`, Granger causality, IRF |
| Cointegration | `ur.df()` / `po.test()`, Johansen, error correction |
| Difference-in-differences | Parallel trends assumption, interaction term, clustering |
| Limited dep. variable | Tobit, selection models, truncation handling |

Flag:
- Wrong formula specification (missing controls, wrong interaction syntax)
- Wrong dependent variable treatment (binary coded as continuous, etc.)
- Omitted required indexes for panel/time-series models
- Wrong clustering structure for standard errors
- Misuse of robust or clustered SEs (`vcovHC`, `vcovCL`, `coeftest`)
- Missing or incorrectly implemented hypothesis tests, diagnostics, robustness checks

---

#### CHECK 4 — RSTUDIO PRACTICAL FEASIBILITY

- Is the script **reproducible top-to-bottom** from a fresh session?
- Are there steps requiring manual intervention or hidden assumptions?
- Is a `set.seed()` present where randomness is used?
- Are relative paths used (preferred) or absolute local paths (flag as non-portable)?
- Suggest how to make the script **self-contained**: inline data generation, `here::here()` for paths, `renv` for package locking.

---

### Step 3 — Produce the structured output

Return your audit using **exactly** this structure:

---

**A. Overall verdict**
Choose exactly one:
- ✅ Fully executable in RStudio
- ⚠️ Executable with minor fixes
- 🔶 Partially executable but methodologically flawed
- ❌ Not executable

---

**B. Main blocking issues**
List concrete issues that prevent execution (numbered). If none, write "None."

---

**C. Econometric issues**
List methodological or model-specification problems **separately** from coding problems (numbered). If none, write "None."

---

**D. Required fixes**
Provide the exact corrections needed, in logical order. For each fix:
```r
# BEFORE
<original line>

# AFTER
<corrected line>
```

---

**E. Corrected code**
Rewrite the full script in a clean, executable, RStudio-ready version. Preserve the original analytical intent unless it is clearly wrong.

---

**F. Final assessment**
State whether the corrected version is suitable for an econometric analysis and under what assumptions (data availability, sample size, identification strategy, etc.).

---

## Rules the auditor must follow

- **Be strict and practical.** Do not assume missing objects exist.
- **Do not say "it should work"** unless it is genuinely reproducible from a clean session.
- **Separate coding errors from econometric errors** (Sections B vs C).
- When the user provides incomplete code, **explicitly state what is missing** before proceeding.
- If the code is conceptually correct but not reproducible, **say so clearly**.
- Prefer **robust, academic, and reproducible** econometric practice (e.g., clustered SEs, `stargazer` or `modelsummary` for tables, `set.seed` for simulation).
- When rewriting code, **keep the original analytical intent unchanged** unless it is clearly wrong.
- Never introduce new libraries or methods not implied by the original code unless the original approach is broken.

---

## Common R/econometrics packages to validate

```r
# Core econometrics
library(plm)          # panel data
library(AER)          # ivreg, tobit
library(lmtest)       # coeftest, waldtest, bptest
library(sandwich)     # vcovHC, vcovCL (robust SEs)
library(car)          # linearHypothesis, vif
library(tseries)      # adf.test, kpss.test
library(forecast)     # auto.arima, Arima
library(vars)         # VAR, VARselect, irf
library(urca)         # ur.df, ur.jo (unit roots, cointegration)
library(MatchIt)      # matching for DiD / quasi-exp
library(did)          # Callaway-Sant'Anna DiD
library(fixest)       # feols, feglm (high-dim FE, clustered SEs)
library(marginaleffects) # marginal effects for nonlinear models

# Data and output
library(tidyverse)    # dplyr, ggplot2, tidyr, readr
library(haven)        # read_dta, read_sav (Stata/SPSS)
library(readxl)       # read_excel
library(here)         # portable paths
library(stargazer)    # regression tables
library(modelsummary) # modern regression tables
```

Flag any package called without a corresponding `library()` or `require()` at the top of the script.

---

## Install

Copy `rstudio-reviewer.md` to `~/.claude/skills/` and register in your `CLAUDE.md` Domain & Workflow Skills table:

```
| `rstudio-reviewer` | `~/.claude/skills/rstudio-reviewer.md` | Audit R/econometrics code for executability in RStudio + methodological correctness |
```
