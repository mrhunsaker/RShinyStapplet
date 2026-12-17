# Worked examples: ANOVA and simple linear regression

These examples use the input controls and parsing paths implemented in `anova_one_way.R` and `regression_slr.R`. They are teaching demonstrations, not substitutes for checking assumptions or reviewing the model output.

## Example 1: one-way ANOVA

Use the **One-Way ANOVA** module when one quantitative response is observed in three or more independent groups and the instructional question concerns equality of group means.

### Enter the data

The module's default example uses two columns, `Group` and `Value`, with one observation per line. Paste this deliberately small dataset:

```csv
GroupA,25
GroupA,28
GroupA,23
GroupA,26
GroupB,32
GroupB,35
GroupB,30
GroupB,33
GroupC,22
GroupC,24
GroupC,21
GroupC,25
```

The UI supplies an example in this same two-column, headerless format. The server parses the text as CSV and assigns the columns `Group` and `Value`; do not add a header row to this particular input field.

### Run and inspect

1. Leave the significance level at 0.05 for the initial demonstration.
2. Select **Run ANOVA Analysis**.
3. Review the group-distribution plot and descriptive statistics before reading the ANOVA table.
4. Inspect the F statistic and p-value, then compare the p-value with the selected alpha.
5. Use the downloadable results for a teaching record; retain the original data alongside the output.

The omnibus null hypothesis is that all population means are equal. A small p-value is evidence against that joint null; it does not identify which pairs differ. Use an appropriate follow-up procedure if pairwise comparisons are part of the question.

### Interpretation checklist

- Are observations independent, and are groups genuinely separate?
- Is the response quantitative and measured on a comparable scale?
- Are group distributions and residuals reasonably compatible with the model?
- Is there severe heteroscedasticity or influential outlying data?
- Are sample sizes sufficient for the intended inference?

The app's plot and summary do not establish these assumptions automatically. The example values are synthetic and should not be described as empirical findings.

## Example 2: simple linear regression

Use the **Simple Linear Regression** module when the goal is to describe the linear association between one explanatory variable and one quantitative response.

### Enter paired observations

In variable-entry mode, enter the following paired values. Each X value must correspond to the Y value in the same position.

| X | Y |
|---:|---:|
| 1 | 2.1 |
| 2 | 3.9 |
| 3 | 6.2 |
| 4 | 8.1 |
| 5 | 9.8 |

Set the explanatory variable name to `StudyHours` and the response name to `Score`. Alternatively, choose paste-data mode and supply:

```csv
x,y
1,2.1
2,3.9
3,6.2
4,8.1
5,9.8
```

If using paste mode, keep the **Data includes header row** option consistent with the pasted data.

### Explore the model

1. Keep **Show Regression Line** enabled.
2. Enable **Show Confidence Interval for Slope** to display uncertainty in the estimated slope.
3. Enable **Show Residual Plot** and inspect residual structure.
4. Optionally enable the slope hypothesis test, descriptive statistics, or prediction interval.
5. Download the summary, data, or plot when needed.

The fitted line summarizes the conditional mean of Y as a linear function of X. The slope is the estimated change in mean Y for a one-unit increase in X. A confidence interval for the slope describes uncertainty in that population parameter; a prediction interval concerns a future individual response and is wider.

### Interpretation checklist

- Check the scatterplot for curvature, clusters, and influential points.
- Check residuals for nonlinearity, changing spread, and dependence.
- Distinguish association from causation; this applet does not create random assignment.
- Do not extrapolate beyond the observed X range without substantive justification.
- State the units of both variables and the population to which inference is intended to apply.

## Reproducibility notes

For a reproducible classroom exercise, record the exact input rows, module, selected options, and software version. Simulation-based outputs may vary between runs because random sampling is used. A screenshot alone is not a complete record of the data or settings.
