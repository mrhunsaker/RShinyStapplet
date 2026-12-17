# RShinyStapplet

A collection of interactive R Shiny applets for exploring introductory statistics and probability. The modules support calculations, visualizations, simulations, and downloadable outputs.

[Source repository](https://github.com/mrhunsaker/RShinyStapplet) · [Issues](https://github.com/mrhunsaker/RShinyStapplet/issues)

## Run locally

Install R and the packages required by the modules you intend to use. From the repository root, launch the main application with:

```r
shiny::runApp()
```

If a module reports a missing package, install the dependency named in that module's source and relaunch the app.

## Module documentation

The [module reference](module-reference.md) describes the applets and their controls. The repository includes distribution calculators, confidence intervals, hypothesis tests, regression, sampling simulations, and activities.

## Worked statistical examples

- [Worked examples: one-way ANOVA and simple linear regression](worked-examples.md) — input formats, run sequence, interpretation, and assumption checks.

## Accessibility and interpretation

Many modules include descriptive text for plots and keyboard-operable controls. Review both visual and text outputs. A p-value or fitted line is not, by itself, a complete statistical conclusion: check study design, assumptions, effect size, uncertainty, and the intended population.

[Repository README](https://github.com/mrhunsaker/RShinyStapplet/blob/main/README.md) · [Module source files](https://github.com/mrhunsaker/RShinyStapplet)
