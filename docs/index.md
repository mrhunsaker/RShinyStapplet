# Stapplet Shiny Suite

An accessible collection of interactive R Shiny applets for teaching and exploring introductory statistics and probability. The suite combines calculators, statistical procedures, simulations, classroom activities, and exportable results.

[Source repository](https://github.com/mrhunsaker/RShinyStapplet) · [Detailed module help](module-reference.md) · [Original help file](https://github.com/mrhunsaker/RShinyStapplet/blob/main/help.md)

## What is included

| Area | Topics and activities |
|---|---|
| Probability distributions | Normal, binomial, Poisson, chi-square, F, and discrete random variables |
| Counting and power | Permutations, combinations, arrangements, multinomial counting, and power analysis |
| Confidence intervals | Single means and proportions; differences in means and proportions |
| Hypothesis tests | Tests for means and proportions; chi-square goodness-of-fit and independence |
| Regression and ANOVA | Simple linear regression and one-way analysis of variance |
| Sampling and simulation | Sampling distributions, probability experiments, and descriptive statistics |
| Classroom activities | Interactive activities including correlation-guessing and discrimination/sampling tasks |

The repository's `help.md` is the detailed user guide. It describes individual modules and their input/output conventions; consult it when using a particular applet.

## Run locally

Requirements: R 4.0 or newer and the packages used by the application. The README identifies Shiny, ggplot2, dplyr, DT, shinyjs, shinyWidgets, htmltools, readr, gridExtra, BrailleR, and viridis among the dependencies. If a dependency is missing, install it from CRAN.

```r
install.packages(c(
  "shiny", "ggplot2", "dplyr", "DT", "shinyjs",
  "shinyWidgets", "htmltools", "readr", "gridExtra",
  "BrailleR", "viridis"
))
```

From the repository root, launch the application:

```r
shiny::runApp()
```

Alternatively, open `app.R` in RStudio and use **Run App**. The repository also includes platform-specific launcher scripts under `launch_Scripts/`; use the script matching your shell.

## Typical use

1. Select a module from the app's navigation.
2. Read the module-specific instructions and enter values or paste data as requested.
3. Adjust parameters such as distribution settings, sample size, confidence level, or test options.
4. Review the numerical results, tables, plots, and accompanying descriptions.
5. Use the module's download controls when you need to retain results for a lesson or analysis.

Input requirements vary by module. For example, distribution calculators generally ask for distribution parameters and a value or interval, while confidence-interval modules may accept raw observations or summary statistics. Follow the instructions shown in the selected module rather than assuming all modules share one data format.

## Accessibility and exports

The suite emphasizes keyboard navigation, ARIA semantics, screen-reader descriptions, and color-conscious plotting. Some modules use BrailleR to produce plot interpretations; hidden descriptive text and live regions are used to expose results to assistive technology. Plot areas are designed with a minimum height of 400 pixels. Export options vary by module and can include data, plots, and text summaries in CSV, PNG, or TXT formats.

## Further reading

- [Full module-by-module help](https://github.com/mrhunsaker/RShinyStapplet/blob/main/help.md)
- [Repository README and setup details](https://github.com/mrhunsaker/RShinyStapplet/blob/main/README.md)
- [Issues and feature requests](https://github.com/mrhunsaker/RShinyStapplet/issues)

Statistical outputs are educational aids. Users remain responsible for checking assumptions, selecting an appropriate procedure, and interpreting results in the context of their study.

## Developer and module guides

- [Applet and module guide](module-guide.md)
- [Detailed module reference](module-reference.md)
- [Accessibility features](https://github.com/mrhunsaker/RShinyStapplet/blob/main/Accessibility_Features.md)


## Developer and module guides

- [Applet and module guide](module-guide.md)
- [Detailed module reference](module-reference.md)
- [Accessibility features](https://github.com/mrhunsaker/RShinyStapplet/blob/main/Accessibility_Features.md)
