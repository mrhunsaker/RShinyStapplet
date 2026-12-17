# Applet and module guide

The application is a single Shiny entry point that sources separate R files for each statistical applet. The navigation and welcome page in `app.R` group the modules by statistical task.

## Module inventory

| Topic | Source files |
|---|---|
| Sampling distributions | `sampling_distribution_mean.R`, `sampling_distribution_proportion.R` |
| Confidence intervals | `ci_mean.R`, `ci_diff_means.R`, `ci_proportion.R`, `ci_diff_proportions.R` |
| Hypothesis tests | `ht_mean.R`, `ht_diff_means.R`, `ht_proportion.R`, `ht_diff_proportions.R`, `ht_chi_gof.R`, `ht_chi_ind.R` |
| Probability distributions | `dist_normal.R`, `dist_t.R`, `dist_chi_square.R`, `dist_f.R`, `dist_binomial.R`, `dist_discrete_random.R`, `dist_poisson.R` |
| Counting and power | `dist_counting_methods.R`, `dist_power.R` |
| Regression and ANOVA | `regression_slr.R`, `regression_mlr.R`, `anova_one_way.R` |
| Descriptive statistics and simulation | `tools_descriptive.R`, `tools_simulations.R` |
| Learning activities | `activity_guess_correlation.R`, `activity_hiring_discrimination.R`, `activity_smell_parkinsons.R`, `activity_mrs_gallas.R`, `activity_candy_chi_square.R`, `activity_sampling_sunflowers.R` |

The detailed [module reference](module-reference.md) describes the individual applets and their inputs. The original [help file](https://github.com/mrhunsaker/RShinyStapplet/blob/main/help.md) remains available in the repository.

## How the application is assembled

`app.R` loads Shiny, ggplot2, and markdown, then sources each applet file into the shared R environment. The application UI and server logic are assembled in `ui.R` and `app.R`. Individual applet files generally contain their own UI/server definitions and are connected through the app's navigation.

For developers, this means a module file must be sourced before its UI/server functions are referenced. When adding a module, update the source list and navigation in the main application, then verify that its input IDs are namespaced consistently with the surrounding modules.

## Statistical selection

- Use distribution applets to calculate probabilities or explore distribution shapes.
- Use confidence-interval applets to estimate a parameter or parameter difference with an uncertainty interval.
- Use hypothesis-test applets when the question is framed around a null hypothesis.
- Use sampling-distribution and simulation applets to explore repeated-sampling behavior rather than treating one simulation as inferential evidence.
- Use regression/ANOVA modules when the design and assumptions match the modeled relationship.

These are teaching tools. Confirm model assumptions, sample design, and interpretation independently before using results in formal research.

## Accessibility resources

The project includes a separate [accessibility implementation guide](https://github.com/mrhunsaker/RShinyStapplet/blob/main/Accessibility_Features.md). It describes keyboard navigation, ARIA semantics, live-region updates, BrailleR plot descriptions, and export accessibility. The presence of an accessibility feature in project documentation should not be treated as a substitute for testing with the intended screen reader/browser combination.