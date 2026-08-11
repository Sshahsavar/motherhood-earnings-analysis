# The Economic Impact of Motherhood Timing on Real Earnings

An empirical labor economics study evaluating the long-term lifecycle earnings impact of the Age at First Birth (AFB) among women in the United States using the IPUMS Current Population Survey (CPS) Fertility Supplements (1995–2024).

---

## 📌 Project Overview

This study investigates the "Motherhood Wage Penalty" by evaluating how the timing of a first child ($FRAGE1$) impacts long-term female labor force participation and real weekly earnings. Using high-dimensional fixed-effects models, weighted regressions, and CPI-adjusted real earnings metrics, the project isolates the direct wage effect of birth timing from the mediating mechanisms of educational attainment and structural labor market shifts over a 30-year span.

### Key Empirical Findings
* **Demographic Shift:** Between 1995 and 2024, the median age at first birth shifted significantly rightward—from 75% of mothers having their first child by age 25 in 1995 to reaching that threshold at age 30 by 2012–2024.
* **The Education Channel:** Initial models indicate a **~2% increase in real weekly earnings per year of delayed motherhood**. However, controlling for educational attainment reduces this direct effect to $<1\%$, demonstrating that educational accumulation is the primary channel through which birth timing impacts earnings.
* **Labor Force Participation Peak:** Employment rates among women aged 40–50 follow an inverted U-shape relative to birth timing, peaking for women who had their first child at **age 28**.
* **Temporal Dynamics:** The marginal return to higher education on earnings remains massive but shows a slight attenuation when comparing 1995 to 2024 cohorts.

---

## 🛠️ Data Sources & Sample Design

1. **IPUMS Current Population Survey (CPS):**
   * **Fertility Supplement (1995, 2012–2024 biennial):** Captures individual birth histories, marital duration, and $FRAGE1$.
   * **Core March CPS:** Provides labor force status ($EMPSTAT$), weekly earnings ($EARNWEEK2$), and demographics.
2. **Bureau of Labor Statistics (BLS):**
   * **Consumer Price Index (CPI-U):** All earnings variables are deflated to **June 2024 real dollars**.

### Sample Restrictions
* **Age Window:** Restricted to women aged **40–50** to capture completed formal education and stable peak lifecycle earnings while avoiding early retirement noise.
* **Motherhood Bounds:** Restricted to women whose age at first birth occurred at or before age 40 ($FRAGE1 \le 40$).
* **Cleaned Sample Size:** $N = 57,331$ observations.

---

## 🔬 Econometric Specification

The core empirical model estimates real log weekly earnings ($\ln Y_{ist}$) using fixed-effects OLS via `fixest`:

$$\ln(\text{RealEarn}_{ist}) = \beta_0 + \beta_1 \text{FRAGE1}_{ist} + \mathbf{X}_{ist}'\boldsymbol{\gamma} + \mathbf{E}_{ist}'\boldsymbol{\delta} + \mu_s + \lambda_t + \varepsilon_{ist}$$

Where:
* $\text{FRAGE1}_{ist}$: Age at first birth (years).
* $\mathbf{X}_{ist}$: Vector of individual controls (Age, $\text{Age}^2$, Marital Status, Race).
* $\mathbf{E}_{ist}$: Discrete education indicators (*Less than High School*, *High School*, *College*, *Graduate*).
* $\mu_s, \lambda_t$: State of residence and Year fixed effects.
* **Standard Errors:** Clustered at the state level ($\text{STATEFIP}$) to account for within-state spatial correlation in labor market institutions.

---

## 💻 Tech Stack & R Dependencies

This project is built in **R** and formatted via **R Markdown / knitr**.

```r
library(tidyverse)    # Data manipulation & ggplot2
library(haven)        # IPUMS import
library(fixest)       # High-dimensional fixed-effects regressions (feols)
library(modelsummary) # Model output tables
library(kableExtra)   # Table formatting
library(scales)       # Axis and currency formatting
