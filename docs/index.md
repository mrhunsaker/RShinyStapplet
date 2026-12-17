# Stapplet Shiny Suite

An accessible collection of interactive R Shiny applets for teaching and exploring introductory statistics and probability. The suite combines calculators, statistical procedures, simulations, classroom activities, and exportable results.

[Source repository](https://github.com/mrhunsaker/RShinyStapplet) · [Detailed module help](module-reference.md) · [Original help file](https://github.com/mrhunsaker/RShinyStapplet/blob/main/help.md)

## Included topics

| Area | Topics |
|---|---|
| Probability distributions | Normal, binomial, Poisson, chi-square, F, and discrete random variables |
| Counting and power | Permutations, combinations, arrangements, multinomial counting, and power analysis |
| Confidence intervals | Single means and proportions; differences in means and proportions |
| Hypothesis tests | Tests for means and proportions; chi-square goodness-of-fit and independence |
| Regression and ANOVA | Simple linear regression and one-way analysis of variance |
| Sampling and simulation | Sampling distributions, probability experiments, and descriptive statistics |
| Classroom activities | Correlation-guessing and other interactive learning activities |

## Run locally

The README identifies Shiny, ggplot2, dplyr, DT, shinyjs, shinyWidgets, htmltools, readr, gridExtra, BrailleR, and viridis among the dependencies. Install the packages as needed:

```r
install.packages(c(
  "shiny", "ggplot2", "dplyr", "DT", "shinyjs",
  "shinyWidgets", "htmltools", "readr", "gridExtra",
  "BrailleR", "viridis"
))
```

From the repository root:

```r
shiny::runApp()
```

Alternatively, open `app.R` in RStudio and select **Run App**.

## Typical use

1. Select an applet from the navigation.
2. Read the module-specific instructions and enter values or paste data as requested.
3. Adjust parameters such as distribution settings, sample size, confidence level, or test options.
4. Review numerical results, tables, plots, and accompanying descriptions.
5. Use the module's download controls when you need to retain results.

Input requirements vary by module. Follow the instructions shown in the selected applet rather than assuming all modules share one data format.

## Accessibility and interpretation

The suite includes keyboard navigation, ARIA semantics, screen-reader descriptions, and accessible plot/output features. See the [accessibility implementation guide](https://github.com/mrhunsaker/RShinyStapplet/blob/main/Accessibility_Features.md).

Statistical outputs are educational aids. Check assumptions, sampling design, and interpretation before using results in formal research.

## Developer and module guides

- [Applet and module guide](module-guide.md)
- [Detailed module reference](module-reference.md)
- [Original user help](https://github.com/mrhunsaker/RShinyStapplet/blob/main/help.md)
- [Repository README](https://github.com/mrhunsaker/RShinyStapplet/blob/main/README.md)
