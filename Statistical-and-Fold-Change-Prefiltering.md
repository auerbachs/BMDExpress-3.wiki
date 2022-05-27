Prefiltering
========================================

Introduction
------------

[Video tutorial demonstrating how to setup statistical filtering](https://www.youtube.com/watch?v=YmzF4rXagzo&list=PLX2Rd5DjtiTeR84Z4wRSUmKYMoAbilZEc&index=6)

The number of probes contained within a given genomics platform is typically on the order of tens of thousands. By selecting only probes with a statistically significant dose response, the computation required to complete the subsequent analysis steps is minimized. Curve Fit, ANOVA, Williams trend [4], ORIOGEN (Order Restricted Inference for Ordered Gene Expression) [5], and fold change filters can be used to remove probes with small or statistically insignificant dose dependent expression changes. **Note:** The user can model all probes that are loaded in the expression data file (i.e., skip prefiltering and go directly to BMD modeling), however we recommend prefiltering to reduce noise and modeling run time.

**Curve Fit** prefiltering works by running the ToxicR (EPA BMDS v3) curve fitting process in combination with the Wald method for confidence interval estimation to accelerate the modeling process. The models that are run are selected by the user along with a BMR threshold (recommended threshold of 2 or higher), and a max fold change cutoff. For each probe a best model is select by first identifying and the models with convergent BMD, BMDL, and BMDU values and then selecting amongst those based on the lowest AIC. If the best model yields a BMD below the highest dose used in the study then a probe is considered dose-responsive, and is reported in the results. Note that BMD/BMDL ratios and global goodness of fit p-value are not included as criteria for reporting probe as dose responsive.

The **ANOVA** test is a test of the null hypothesis that the responses at the different doses are all the same. The alternative hypothesis for ANOVA is that the responses are not all the same, with no restriction on the direction of change of the responses.

The two-sided **William’s** trend test compares a null hypothesis of no dose response with an alternative hypothesis of monotonically increasing or monotonically decreasing response (i.e., a response that either never decreases with increasing dose, or never decreases with increasing dose, with at least one change in response with increasing dose). An isotonic regression (nonparametric regression that fits a monotonic response to the data) is used to obtain estimates of dose specific response and resulting test statistics.

**ORIOGEN** is a non-parametric procedure that simultaneously identifies significant genes, and groups them according to patterns of inequalities. The implementation of ORIOGEN implemented in BMDExpress 2 computes the overall significance p-value for a gene by testing a null hypothesis of no dose response, against the union of alternate dose response profiles (such as monotone, umbrella shaped etc.).  Adaptive bootstrap techniques are employed during significance p-value computation, and multiple correction stages thereby minimizing compute time.

After choosing a data set(s) from the Data Tree, select 'Curve Fit Prefilter', 'One-way ANOVA', 'Williams Trend', or 'ORIOGEN' from the 'Tools' menu. Fill in the parameters, and click, 'Start'.

![Select ANOVA](media/select-anova.png?raw=true)

[Video tutorial describing data filtering setup in detail](https://www.youtube.com/watch?v=YmzF4rXagzo&index=6&list=PLX2Rd5DjtiTeR84Z4wRSUmKYMoAbilZEc)

### Curve Fit Prefilter Options
- **Expression Data:** Choose data to be filtered.
- **Hill, Power, Exp 3, Exp 5, Power:** Tick boxes of desired models to fit.
- **BMR Factor, Variance:** Choose modeling parameters. For BMR, we recommend 2 or higher. The higher the BMR, the lower the false discovery.
- **Fold Change :** Optionally choose a fold change cutoff to remove probes prior to curve fitting.
#### NOTEL/LOTEL Determination
- **P-Value:** Statistical threshold applied to the NOTEL/LOTEL test
- **Fold Change Value:** Threshold for NOTEL/LOTEL determination that is applied in combination with the p-value. Note: If data are loaded in linear form (i.e., "NONE" designation for transformation) the arithmetic mean of the dose groups is used to calculate the fold change values. If data are log transformed when loaded the geometric mean of the dose groups is used to determine fold change values.
- **Dunnett's or T-Test:** Both test are pairwise tests. The t-test option is a [students t-test](https://en.wikipedia.org/wiki/Student%27s_t-test) and the [Dunnett's test](https://en.wikipedia.org/wiki/Dunnett%27s_test) is statistical test that takes into account multiple comparisons that are common in gene expression data.
#### Execution Parameters
- **Number of Threads:** Number of concurrent processes to assign.
- **Progress Bar:** Approximation of percent completion.

- **Note:** The curve fit prefilter is the only prefilter that will work with expression data where there is only one replicate per dose level, however the paired NOTEL/LOTEL calculations will fail as expected due to lack of biological replicates

![Popup CFprefilter parameters](media/popup-cfprefit-parameters.png?raw=true)

### One-Way ANOVA Options
- **Expression Data:** Choose data to be filtered.
- **P-value Cutoff:** A filter based on the *p*-value. Set to 0.05 by default; also includes 0.1 and 0.01 as default options, but you can enter any value.
- **Multiple Testing Correction:** False discovery rate correction applied to the selected *p*-value.[2]
- **Filter Out Control Genes:** Remove platform specific internal control genes (e.g. AFFX\_xxxxx) from the analysis.
- **Use Fold Change Filter:** If this option is unchecked, all other options in this section will be disabled.
- **Fold Change**: A minimum fold change for inclusion in the BMD computation may be selected. Note: If data are loaded in linear form (i.e., "NONE" designation for transformation) the arithmetic mean of the dose groups is used to calculate the fold change values. If data are log transformed when loaded the geometric mean of the dose groups is used to determine fold change values.
#### NOTEL/LOTEL Determination
- **P-Value:** Statistical threshold applied to the NOTEL/LOTEL test
- **Fold Change Value:** Threshold for NOTEL/LOTEL determination that is applied in combination with the p-value. Note: If data are loaded in linear form (i.e., "NONE" designation for transformation) the arithmetic mean of the dose groups is used to calculate the fold change values. If data are log transformed when loaded the geometric mean of the dose groups is used to determine fold change values.
- **Dunnett's or T-Test:** Both test are pairwise tests. The t-test option is a [students t-test](https://en.wikipedia.org/wiki/Student%27s_t-test) and the [Dunnett's test](https://en.wikipedia.org/wiki/Dunnett%27s_test) is statistical test that takes into account multiple comparisons that are common in gene expression data.
#### Execution Parameters
- **Number of Threads:** Number of concurrent processes to assign.
- **Progress Bar:** Approximation of percent completion.

- **Note:** The one-way ANOVA along with the NOTEL/LOTEL calculation will fail with expression data where there is only one replicate per dose level.

![Popup ANOVA parameters](media/popup-anova-parameters.png?raw=true)

### Williams Trend Test Options
- Note: you may need to enlarge the set box to see all setting options
- **Expression Data:** Choose transcriptomic data set to be filtered.
- **P-value Cutoff:** A filter based on the *p*-value. Set to 0.05 by default; also includes 0.1 and 0.01 as default options, but you can enter any value.
- **Number of Permutations:** This is the number of randomized dose-response sets used in computation of the trend, and associated statistics.
- **Multiple Testing Correction:** False discovery rate correction applied to the selected *p*-value.[2]
- **Filter Out Control Genes:** Remove platform specific internal control genes (e.g. AFFX\_xxxxx) from the analysis.
#### Fold Change
- **Use Fold Change Filter:** If this option is unchecked, all other options in this section will be disabled.
- **Fold Change**: A minimum fold change for inclusion in the BMD computation may be selected.
#### NOTEL/LOTEL Determination
- **P-Value:** Statistical threshold applied to the NOTEL/LOTEL test
- **Fold Change Value:** Threshold for NOTEL/LOTEL determination that is applied in combination with the p-value
- **Dunnett's or T-Test:** Both test are pairwise tests. The t-test option is a [students t-test](https://en.wikipedia.org/wiki/Student%27s_t-test) and the [Dunnett's test](https://en.wikipedia.org/wiki/Dunnett%27s_test) is statistical test that takes into account multiple comparisons that are common in gene expression data.
#### Execution Parameters
- **Number of Threads:** Number of concurrent processes to assign.
- **Progress Bar:** Approximation of percent completion.

- **Note:** The Williams trend test along with the NOTEL/LOTEL calculation will fail with expression data where there is only one replicate per dose level.

![Popup Williams Trend Test parameters](media/popup-williams-parameters.png?raw=true.png)

### ORIOGEN Options
- Note: you may need to enlarge the set box to see all setting options
- **Expression Data:** Choose transcriptomic data set to be filtered.
- **P-Value Cutoff:** A filter based on the *p*-value. Set to 0.05 by default; also includes 0.1 and 0.01 as default options, but you can enter any value.
- **Number of Permutations:** This is the number of randomized dose-response sets used in computation of the trend, and associated statistics.
- **Number of Initial Bootstrap Samples:** ORIOGEN uses an adaptive bootstrap p-value computation to maximize computational efficiency. This option sets the starting number of bootstrap samples used to compute the p-value for all the probes. ORIOGEN will start with this number of bootstrap samples and then gradually increase it, if necessary, until the number of samples reaches the maximum (set in the next option).
- **Number of Maximum Bootstrap Samples:** Maximum number of bootstrap samples used to compute the p-values for all the probes
- **Shrinkage Adjustment Percentile:** Used to control for false positives that can be identified when probes exhibit minimal variability. Default is set to 5.0, which reflects 5th percentile standard deviation of all probes in the data set. As the parameter decreases fewer probes are likely to pass the filter.
- **Multiple Testing Correction:** False discovery rate correction.[2]
- **Filter Out Control Genes:** Remove platform specific internal control genes (e.g. AFFX\_xxxxx) from the analysis.
#### NOTEL/LOTEL Determination
- **P-Value:** Statistical threshold applied to the NOTEL/LOTEL test
- **Fold Change Value:** Threshold for NOTEL/LOTEL determination that is applied in combination with the p-value
- **Dunnett's or T-Test:** Both test are pairwise tests. The t-test option is a [students t-test](https://en.wikipedia.org/wiki/Student%27s_t-test) and the [Dunnett's test](https://en.wikipedia.org/wiki/Dunnett%27s_test) is statistical test that takes into account multiple comparisons that are common in gene expression data.
Configure ORIOGEN and Fold Change options. Click 'Start'.
#### Execution Parameters
- **Number of Threads:** Number of concurrent processes to assign.
- **Progress Bar:** Approximation of percent completion.

- **Note:** The Oriogen trend test along with the NOTEL/LOTEL calculation will fail with expression data where there is only one replicate per dose level

![Popup ORIOGEN parameters](media/popup-oriogen-parameters.png?raw=true)

### Prefilter Results

[Video tutorial describing data filtering results](https://www.youtube.com/watch?v=YDOwjQtfLLc&index=7&list=PLX2Rd5DjtiTeR84Z4wRSUmKYMoAbilZEc)

Results are tabulated in the results table. Output consists of:

- **Probe ID:** Unique identifier for the probe/probe set in the row.
- **Gene ID:** List of genes included in unique probe/probe set.
- **Gene Symbol:** Gene symbols included in probe/probe set.
- **Df1:** Between dose group degrees of freedom (ANOVA only)
- **Df2:** Within dose group degrees of freedom (ANOVA only)
- **F-Value:** F-value from the one-way ANOVA. An F-value is defined as the variation between sample means / variation within the samples.
- **Unadjusted P-Value:** Nominal P-value from the test performed
- **Adjusted P-Value:** P-value following Benjamini-Hochberg correction
- **Max Fold Change:** Maximum value for all fold change dose levels.
- **Max Fold Change Unsigned:** Absolute value of the Maximum value for all fold change dose levels.
- **Fold Change Dose Level 1, 2, etc…:** Fold change for each dose level from control.
- **Profile:** Pattern of response observed in the data over the different dose groups. "U" indicates up-regulation, and "D" indicates down-regulation. Each dose is compared to the previous dose. For example if you run a 4 dose study including "0" dose the profile of UUD indicates that the probe trend increased for the first 2 positive dose levels and decreased at the 3rd (ORIOGEN only)
- **NOTEL/LOTEL T-Test p-Value level _n_:** (ORIOGEN and Williams only)
- **NOTEL:** <u>*N*</u>o <u>*o*</u>bserved <u>*t*</u>ranscriptional <u>*e*</u>ffect <u>*l*</u>evel. Highest dose at which there was not an observed transcriptional effect for a transcript/gene.
- **LOTEL:** <u>*L*</U>owest <u>*o*</u>bserved <u>*t*</u>ranscriptional <u>*e*</u>ffect <u>*l*</u>evel. Lowest dose at which there was an observed transcriptional change a the transcript/gene.

![Main ANOVA complete](media/main-anova-complete.png)

At the top of the main panel, there is a set of [toggles](overview-of-the-main-view.md#toggles-panel) that control various aspects of the prefilter analysis results view.

### Prefilter Visualizations

<details>
  <summary>Click to show default visualizations.</summary>

- **Max Fold Change Vs. *-log<sub>10</sub> Adjusted *P*-value***

    ![MFC Log10 adjusted p-value](media/anova-charts/mfc--log10-adjusted-p-value.png)
- **Max Fold Change Vs. *-log<sub>10</sub> Unadjusted *P*-value***

    ![MFC Log10 unadjusted](media/anova-charts/mfc--log10-unadjusted-p-value.png)

There are more visualizations available after clicking on `Select Graph View` dropdown list:

- **Unadjusted P-Value Histogram**

    ![Unadjusted p-value Histogram](media/anova-charts/unadjusted-p-value-histogram.png)
- **Adjusted P-Value Histogram**

    ![Adjusted p-value Histogram](media/anova-charts/adjusted-p-value-histogram.png)
- **Best Fold Change Histogram**

    ![Max fold change Histogram](media/anova-charts/max-fold-change-histogram.png)
- **Best Fold Change (Unsigned) Histogram**

    ![Max fold change unsigned Histogram](media/anova-charts/max-fold-change-unsigned-histogram.png)
- **Venn Diagram**

![Popup venn](media/popup-venn.png?raw=true)

</details>
<br />

### Table and Visualization Filters

These parameters are changed via the [filter panel](overview-of-the-main-view.md#filters-panel). You must also make sure that the `Apply Filter` box is checked in the [toggles panel](overview-of-the-main-view.md#toggles-panel) for these filters to be applied. The filters will be applied as soon as they are entered; there is no need to click any *apply* button other than the checkbox.
