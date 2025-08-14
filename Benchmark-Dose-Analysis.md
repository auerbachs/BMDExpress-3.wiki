Benchmark Dose Analysis
=======================

Introduction
------------

Benchmark dose analysis consists of fitting dose-response data to a collection of parameterized equations (models), followed by choosing the model that best describes the data while minimizing complexity (i.e., the best fit model). Alternatively, non-parametric (GCurveP) modelling may be performed.

To perform BMD computations, select complete or prefiltered results from the *Data Selection Area*, and click `Tools > Benchmark Dose Analysis`. Then choose either `EPA BMDS Models`, `Sciome GCurveP`, or `ToxicR Model Averaging`.

[Video describing Benchmark Dose Analysis setup](https://www.youtube.com/watch?v=Ke-Bri5b2Rc&list=PLX2Rd5DjtiTeR84Z4wRSUmKYMoAbilZEc&index=8)

[Document describing model inputs and outputs, and of the best model selection work flow](https://github.com/auerbachs/BMDExpress-2.0/blob/readthedocs/BMDExpress2-%20running%20BMDS%20models.pdf)

[Document describing GCurveP method and work flow](https://github.com/auerbachs/BMDExpress-2.0/blob/readthedocs/BMDExpress2-%20running%20GCurveP%20models.pdf)

[Document describing ToxicR Model Averaging](https://pmc.ncbi.nlm.nih.gov/articles/PMC9997717/)


### Benchmark Dose Data Options (EPA BMDS Models)

![Popup BMD](https://raw.githubusercontent.com/auerbachs/BMDExpress-2.0/readthedocs/media/popup-bmd.png)

#### Data Options

Lists expression data and any pre-filtering in the current workflow.

#### Continuous Models

Choose model(s) for curve fitting. Some of the models will be selected by default. The number of polynomial models available is automatically determined by the unique number of doses comprising the dose-response data. Any single model or combination of models may be chosen.

Model Equations for continuous models from the EPA BMDS software that are implemented in BMDExpress 3 are shown below, and described in greater depth in the [BMDS User Manual](https://www.epa.gov/sites/production/files/2015-01/documents/benchmark_dose_guidance.pdf). For all equations, µ is the mean response predicted by the model.

- **Polynomial model:** `μ(dose)=β_0+β_(1 )  dose+ β_(2 )  dose^2+ ⋯  + β_(n )  dose^n` where n is the degree of the polynomial.

- **Linear model:** The linear model is a special case of the polynomial model with n fixed at 1.

- **Power model:** `μ(dose)=γ+ β  dose^δ` where 0 < γ < 1, β ≥ 0, and 18 ≥ δ > 0.

- **Hill model:**   μ(dose)=γ+  (v dose^n)/(k^n+ dose^n )

- **Exponential 2:**   μ(dose)=a*exp⁡(sign* b*dose)

- **Exponential 3:**   μ(dose)=a*exp⁡(sign* (b*dose)^d)

- **Exponential 4:**   μ(dose)=a*(c-(c-1)*exp⁡(-1* b*dose))

- **Exponential 5:**   μ(dose)=a*(c-(c-1)*exp⁡(-1* (b*dose)^d ))

#### Parameters

Curve fitting is performed using methods implemented in the U.S. Environmental Protection Agency’s BMDS. Adverse direction is determined automatically in the curve fitting computation (i.e., determined by the linear trend test embedded in the model). Parameters that cannot be altered by the user are: benchmark response (BMR) type (set to Std Dev), relative function convergence (set to 1e-8), parameter convergence (set to 1e-8), BMDL curve calculation (set to 1), BMDU curve calculation (set to 1) and smooth option (set to 0). Hill,Power and all exponential models the power parameter is restriction >1. For all exponential models and the Hill model power is restricted to be >= 1.For poly models power is a fixed value defined by the degree of the polynomial. Confidence level = 95%
- **Confidence Level:** The statistical lower confidence limit applied to the BMD estimated by the model. The resultant lower bound on the BMD is the benchmark dose lower confidence limit (BMDL). 
- **Constant Variance:** Assumption of what the spread of the data is across different dose levels. A constant variance (homoscedasticity) assumption posits that the variability of the response is the same at all doses. In contrast, a non-constant variance (heteroscedasticity) assumption allows the variability to change as the dose increases, often being modeled as proportional to a power of the mean response. In the case of transcriptomic data most of the time it is log transformed to meet assumptions of common statistical tests, hence it homoscedastic (exhibits constant variance) in most cases. Options are constant or non-constant.
- **BMR Type:** Standard deviation or relative deviation.  A relative deviation BMR is a specific percentage change from the fitted value at control. In contrast, an SD-based BMR defines the response as a change from the fitted value at control that is equal to a multiple of the standard deviation of the model. 
- **BMR Factor:** Also called the benchmark response or critical effect size in some publications, the number of standard deviations at which the BMD is defined. The BMR is defined relative to the response at control. Since both the response at control and the standard deviation or relative deviation used to calculate the BMR are parameters estimated as part of the curve fit, the BMR may change when the model used to fit the data changes. With continuous data EPA recommends the use of a standard deviation BMR type with a BMR factor is 1 (equivalent to 1 standard deviation) when the critical effect size is unknown. In case of gene expression (i.e. [EPA ETAP standards](https://www.epa.gov/etap)) the recommended BMR factor is 1.349. In the case of relative deviation (equivalent to a modelled fold change) in the context of gene expression thresholds can vary but empirical assessment indicates a 25% (1.25 fold change) to 50% (1.5 fold change) generally provide reliable results that tend to have greater repeatability compared to standard deviation-based BMR values.
- **BMDU/L Estimation Method:** The Wald method first approximates the variance of the BMD estimate and then uses that variance to construct a confidence interval, typically assuming a normal distribution for the estimate. In contrast, the Profile Likelihood method does not rely on a single variance estimate but instead calculates the confidence limits by finding the range of BMD values for which the log-likelihood of the model does not fall too far below its maximum value. Options: Profile likelihood or Wald/Ewald Method. 
- **Monotonic Poly2:** When selected the poly2 model is restricted to monotonicity.
- **Step-Function Threshold:** This evaluates the fitted curve to determine if there is a percentage of overall change that takes place between 2 dose levels (i.e. it identifies the curves that exhibit rapid/large change between two adjacent dose levels). For example if the setting is 0.5 that would identify fits where 50% or more of the response occurs between 2 dose levels based on the fit of the model.  This identifies curves that are potentially biologically implausible, that said, use of this metric in subsequent analysis steps should be carefully considered particularly when a study employs broad dose spacing (e.g. 10-fold) or a limited number of dose levels (e.g.<=5).

#### Model Selection
- **BMDL and BMDU:** Statistical lower and upper bounds on the computed benchmark dose. Choose whether to compute, and whether to include in best model selection criteria. Options: Compute and utilize BMD and BMDL in best model selection; Compute and utilize BMD, BMDL and BMDU in best model selection; Compute but ignore non-convergence in best model selection; Do not compute
- **Best Poly Model Test:**
    - *Nested Chi Square:* A nested likelihood ratio test is used to select among the linear and polynomial (2° polynomial, 3° polynomial, etc.) models followed by an Akaike information criterion (AIC) comparison (i.e., the model with the lowest AIC is selected) among the best nested model, the Hill model and the power model.
    - *Lowest AIC:* A completely AIC-based selection process is performed.
- ***P*-Value Cutoff:** Statistical threshold for the Nested Chi Square test when selecting the best linear/poly model

- **Flag Hill Model with ‘k’ Parameter &lt; :** If the Hill model is selected as one of the models to fit the data, flag a Hill model if its ‘k’ parameter is smaller than the lowest positive dose, or a fraction (1/2, or 1/3) of the lowest positive dose. This option is included since the Hill model can provide unrealistic BMD and BMDL values for certain dose response curves even when it provides the lowest AIC value. For flagged Hill models, there are multiple options when selecting the best model:
    - *Include Flagged Hill Models:* There is no additional condition applied when selecting the best model.
    - *Exclude Flagged Hill from Best Models:* The flagged Hill model will not be considered when selecting the best model.
    - *Exclude All Hill from Best Models*: All Hill models, either flagged or not, will not be considered when selecting the best model.
    - *Modify BMD if Flagged Hill as Best Model*: If a flagged Hill model is selected as the best model, then modify its BMD value based on a defined fraction of the lowest BMD from the feature/probe set in the data set with a non-flagged Hill model as the best fit model. Note: With this option the user will need to enter a value in the "Modify BMD of flagged Hill as Best Models with Fraction of Minimum BMD". The default value for this parameter is 0.5. Warning: we do not recommend doing this if the object is to identify individual feature or gene BMD values because this can provide an inaccurate estimate of potency. 
    - *Select Next Best Model with P-Value &gt; 0.05*: The next best model will be selected that meets both the minimum AIC value and a goodness-of-fit p-Value &gt; 0.05. If another model can not be identified to replace the flagged Hill model a BMD, BMDL and BMDU value is assigned to the probe that equals 0.5*the lowest BMD, BMDL and BMDU of the best models after excluding the flagged Hill models. 

#### Multiple Threads

- **Warning:** Before selecting the settings in this section the user will want to perform testing to determine the optimal parameter setting to ensure complete model execution. To start the optimization process it is suggested that the user set their threads to no more than 4 times the number of cores available and set the model execution time out to 600 seconds. In windows the number of cores can be found in the "Task Manager" under the "Performance" tab. Once the Benchmark Dose modeling is finished the user will want to check th results table to determine if all models for all features executed to completion (i.e., a "true" value is shown in the "<_model name_> Execution" column). For details see the tutorial video on [Threads and Model Execution Timeout](https://youtu.be/Oualq0CKgY8).

- **Number of threads:** This option allows the user to perform multiple model fit computations in parallel by utilizing multiple CPU cores. The option increases the efficiency of CPU usage and significantly reduces the computational time. For example, a computer with a quad-core processor will theoretically require 1/4<sup>th</sup> the time to complete model fitting when 4 threads are selected rather than 1 thread. In practice, the actual efficiency varies. Try different values to optimize in your particular situation. Open a processor monitoring utility, and observe processor utilization. Typically, utilization of >80% can be achieved when setting the number of threads to be several to 10-fold greater than the number of processor cores. The default recommendation for the number of threads is 4 times the number of cores that are available, assuming that the user is employing the recommended 600 second model time out (see **Model Execution Timeout**). The recommendation is less than this if the user plans to carry out additional computational tasks while modeling is being performed.
    - *N.B. increasing processor utilization by BMDExpress will hinder interactive responsiveness.*

- **Model Execution Timeout (secs):** This option determines how long a model is run on an individual probe. Default setting is 600 seconds. The default should be adequate to fit all models without the model timing out before its finished. Notations are added to the results table in Benchmark Dose Analyses under the column heading "<_Model Name_> Execution Complete". A "True" value indicates the model execution was complete. **Note:** The user has the option of typing in their own value (i.e., using a value not in the drop down) for model time out.

After selecting and checking the appropriate data, models, parameters, and other options, click `Start`. Computation may take minutes to hours depending on the total number of probe set identifiers and data sets submitted for analysis, the number of models to fit, and your computer’s performance characteristics.

### Benchmark Dose Data Options (Sciome GCurveP)
Statistical outliers in the dose-response data can result in a non-monotonic curve fit. Some users interpret this as an unrealistic outcome. [GcurveP](https://github.com/auerbachs/BMDExpress-2/wiki/GcurveP) is a non-parametric curve correction algorithm that is based on the assumption that the correct dose-response curve must exhibit monotonic behavior. It finds a minimal set of corrections needed to restore monotonic behavior of the dose-response curve. It takes the direction of monotonicity (i.e., ascending, flat, or descending) as its input parameter, and iteratively searches from each dose-group of the curve, as its trusted pivot point, for monotonicity violations. It then counts how many other curve points would need adjustments (i.e., by shifting respective dose groups) to restore monotonicity. The final solution is then the set with minimal number of such points that require corrections.

![Popup BMD GCurveP](https://github.com/auerbachs/BMDExpress-2/blob/master/media/popup-gcurvep-parameters.png?raw=true)

#### Data Options

Lists expression data and any pre-filtering in the current workflow.

#### Parameters

- **BMR Factor:**  Also called the benchmark response or critical effect size. It is a multiple of standard deviation (SD) of the probe/gene expression change relative to its expression level at control. It determines the change in expression at which the BMD is defined. We recommend setting a BMR Factor to 3 when using GCurvep because it uses an adjusted standard deviation that down weights outlier values that leads to a compression of the estimated SD. GCurveP does not support the relative deviation BMR type.

- **Bootstraps:** Monotonicity correction is repeated by a bootstrap sampling algorithm. 1000 times is the default.

- **pValue Confidence Interval:** Default is 0.05, which means the software will calculate a 95% confidence interval

#### Multiple Threads

- **Number of Threads:** Not yet implemented.

### Benchmark Dose Data Options (ToxicR Model Averaging)

When analyzing  data using ToxicR Model Averaging, the response variable is assumed to follow either a normal or log-normal distribution, with an option for the variance to be modeled as proportional to a power of the mean. The analysis incorporates prior information for the model parameters, which by default are based on the specifications for continuous data from [Wheeler et al. (2022)](https://pmc.ncbi.nlm.nih.gov/articles/PMC9799099/), but these can be customized by the user. A suite of continuous dose-response models (e.g., Hill, Exponential (3 and 5), Power) is then simultaneously fitted to the data using either a Laplace approximation or MCMC simulation. The final output, such as a benchmark dose (BMD), is not derived from a single best-fitting model; instead, it's a weighted average of the results from all models, with the weights determined by each model’s posterior probability. This approach formally integrates model uncertainty into the final estimate.

#### Data Options
Lists expression data and any pre-filtering in the current workflow.

#### Methods
Allows the user to select between between fitting methods, either Laplace approximation (ToxicR MAP/Laplace Bayesian MA) or MCMC simulation (ToxicR MAP/MCMC Bayesian MA.

#### Continuous Models
Allows user to select models they would like use to fit the data. The default is 4 models (listed below). These four allow for broad coverage of a variety dose-response shapes.

- **Power model:** `μ(dose)=γ+ β  dose^δ` where 0 < γ < 1, β ≥ 0, and 18 ≥ δ > 0.

- **Hill model:**   μ(dose)=γ+  (v dose^n)/(k^n+ dose^n )

- **Exponential 3:**   μ(dose)=a*exp⁡(sign* (b*dose)^d)

- **Exponential 5:**   μ(dose)=a*(c-(c-1)*exp⁡(-1* (b*dose)^d ))

- **Note:** ToxicR model averaging employs priors in the curve fitting process. Those priors are as follows: 

#### Parameters
- **BMR Type:** Standard deviation or relative deviation. A relative deviation BMR is a specific percentage change from the fitted value at control. In contrast, an SD-based BMR defines the response as a change from the fitted value at control that is equal to a multiple of the standard deviation of the model. 
- **Variance:** Assumption of what the spread of the data is across different dose levels. A constant variance (homoscedasticity) assumption posits that the variability of the response is the same at all doses. In contrast, a non-constant variance (heteroscedasticity) assumption allows the variability to change as the dose increases, often being modeled as proportional to a power of the mean response. In the case of transcriptomic data most of the time it is log transformed to meet assumptions of common statistical tests, hence it homoscedastic (exhibits constant variance) in most cases. Options are constant or non-constant.
- **BMR Factor:** Also called the benchmark response or critical effect size in some publications, the number of standard deviations at which the BMD is defined. The BMR is defined relative to the response at control. Since both the response at control and the standard deviation or relative deviation used to calculate the BMR are parameters estimated as part of the curve fit, the BMR may change when the model used to fit the data changes. With continuous data EPA recommends the use of a standard deviation BMR type with a BMR factor is 1 (equivalent to 1 standard deviation) when the critical effect size is unknown. In case of gene expression (i.e. [EPA ETAP standards](https://www.epa.gov/etap)) the recommended BMR factor is 1.349. In the case of relative deviation (equivalent to a modelled fold change) in the context of gene expression thresholds can vary but empirical assessment indicates a 25% (1.25 fold change) to 50% (1.5 fold change) generally provide reliable results that tend to have greater replicate study repeatability compared to standard deviation-based BMR values.
- **Step-Function Threshold:** This evaluates the fitted curve to determine if there is a percentage of overall change that takes place between 2 dose levels (i.e. it identifies the curves that exhibit rapid/large change between two adjacent dose levels). For example if the setting is 0.5 that would identify fits where 50% or more of the response occurs between 2 dose levels based on the fit of the model.  This identifies curves that are potentially biologically implausible, that said, use of this metric in subsequent analysis steps should be carefully considered particularly when a study employs broad dose spacing (e.g. 10-fold) or a limited number of dose levels (e.g.<=5).

#### Multiple Threads

- **Number of threads:** This option allows the user to perform multiple model fit computations in parallel by utilizing multiple CPU cores. The option increases the efficiency of CPU usage and significantly reduces the computational time. For example, a computer with a quad-core processor will theoretically require 1/4<sup>th</sup> the time to complete model fitting when 4 threads are selected rather than 1 thread. In practice, the actual efficiency varies. Try different values to optimize in your particular situation. Open a processor monitoring utility, and observe processor utilization. Typically, utilization of >80% can be achieved when setting the number of threads to be several to 10-fold greater than the number of processor cores. The default recommendation for the number of threads is 4 times the number of cores that are available, assuming that the user is employing the recommended 600 second model time out (see **Model Execution Timeout**). The recommendation is less than this if the user plans to carry out additional computational tasks while modeling is being performed.
    - *N.B. increasing processor utilization by BMDExpress will hinder interactive responsiveness.*
[Video describing Benchmark Dose Analysis results](https://www.youtube.com/watch?v=22pHEniAbKo&list=PLX2Rd5DjtiTeR84Z4wRSUmKYMoAbilZEc&index=9)

### Benchmark Dose Results
![Main BMD results](https://github.com/auerbachs/BMDExpress-2/blob/master/media/main-bmd-results.png?raw=true)

Results are tabulated in the bottom half of the window:

- **Probe ID:** Unique identifier for probe/probe set ID.
- **Entrez Gene IDs:** Entrez Gene ID(s) that map to a probe. Hyperlinked to Entrez Gene page.
- **Gene Symbols:** Gene symbols included in probe/probe set.

When EPA BMDS models are used for curve fitting, there are columns for the "Best" model, and the other models that were computed:
- **BMD:** Benchmark dose
- **BMDL:** Lower bound of the 95% confidence interval of the benchmark dose
- **BMDU:** Upper bound of the 95% confidence interval of the benchmark dose
- **fitPValue:** Global goodness of fit measure. Small p-values indicate that the model is a poor fit to the data. More specifically,  the model identified by AIC is further compared with the dose response from fully saturated model (unconstrained model that is free from any functional form or trajectory constraints)  using conventional likelihood ratio test statistic. The larger p-value for this test indicates that the identified model is not statistically inferior fit than the saturated model, whereas the smaller p-value indicates that the identified model does not fit the data as well as the saturated model and hence it is possible to device a better fitting model.
- **fitLogLikelihood:** A value calculated using the log of the likelihood given the model, used in calculating the AIC. The value is used to compare between different model fits to the same feature. 
- **AIC:** Akaike Information Criterion. Given a set of dose-response models for a probe set/gene the AIC estimates the quality of each model relative to the other models. In most cases with BMDExpress the model with the lowest AIC is selected as the "best model".
- **adverseDirection:** Direction of the dose-response (i.e., up- or down-regulation) as identified by the software
- **BMD/BMDL Ratio**
- **BMDU/BMDL Ratio**
- **BMDU/BMD Ratio**
- **Prefilter P-Value:** statistical cutoff in probe selection step. This will be absent if a p-value is not generated through prefilter statistical test.
- **Prefilter Adjusted P-Value:** statistical cutoff in probe selection step, with adjustment applied. This will be absent if a p-value is not generated through prefilter statistical test.
- **Max Fold Change:** maximum fold change of all probes selected for BMD computation
- **Max Fold Change Absolute Value:** Absolute value of the maximum fold change of all probes selected for BMD computation
- **NOTEL:** No Observed Transcriptional Effect Level; highest dose that does not cause a transcriptional change in a transcript/gene. This will be absent if a p-value is not generated through prefilter statistical test.
- **LOTEL:** Lowest Observable Transcriptional Effect Level; lowest dose resulting in transcriptional change in a transcript/gene. This will be absent if a p-value is not generated through prefilter statistical test.
- **FC Dose Level** _\<n\>_**:** fold change at each dose level _n_
- **Flagged:** Value = "1" indicates that the Hill model was flagged for that probe or gene based on the setting selected in the BMD analysis set up. "0" indicates the Hill model was not flagged
- For each model fit to the data, specific parameters for each probe set/gene are reported. This is done to allow the user to recapitulate the model equations.
- There is also a corresponding set of columns for the "Best" fit model (i.e., BMD, BMDL, BMDU, fitPValue, fitLogLikeihood, AIC, BMD/BMDL, BMDU/BMDL, Prefilter P-value, Prefilter Adjusted P-value, Max Fold Change, Max Fold Change Absolute value),
- **FC Dose Level _n_:** Fold change at dose _n_.
- For a more detailed definition of terms please refer to the [EPA BMDS User Guide](https://www.epa.gov/sites/production/files/2015-11/documents/bmds_manual.pdf)

In the case of GCurveP, there are columns similar to the EPA BMDS model results, plus GCurveP-specific results:

- **fitValue:** fraction of original signal preserved after GCurveP treatment
- **Excecution Complete:** true or false; indicates whether computation completed under the selected initial conditions

#### Curve Viewer

Each probeset ID is a hyperlink to a separate window that displays a plot of the corresponding dose response behavior and model fit curves.

![Popup curve](https://github.com/auerbachs/BMDExpress-2/blob/master/media/popup-curve.png?raw=true)
The curve that is shown initially is the one  with the best fit [as described in the introduction](index.md#basic-workflow), but you can view the fit of other models by using the *Model* dropdown menu.

![Popup curve model](https://github.com/auerbachs/BMDExpress-2/blob/master/media/popup-curve-model.png?raw=true)

The *Mean & Standard Deviation* checkbox toggles the points in the plot to reflect the mean and standard deviation of each dose, or the response data points.

![Popup curve mean SD](https://github.com/auerbachs/BMDExpress-2/blob/master/media/popup-curve-mean-sd.png?raw=true)

You can also change the scale of the axis to linear by unchecking the *Logarithmic Dose Axis* checkbox.

![Popup curve log](https://github.com/auerbachs/BMDExpress-2/blob/master/media/popup-curve-log.png?raw=true)

You can switch between different probes/probe sets inside of the individual curve viewer using the *ID* dropdown, however it is usually faster to close the popup and double-click on a different probe/probe set in the results table.

![Popup curve ID](https://github.com/auerbachs/BMDExpress-2/blob/master/media/popup-curve-id.png?raw=true)

All properties of the curve can be altered in the *Properties Menu*, accessed by right-clicking in the chart area.

![Popup curve properties](https://github.com/auerbachs/BMDExpress-2/blob/master/media/popup-curve-properties.png?raw=true)

Inside the Chart Editor for the plot, there are a variety of parameters that can be changed to alter the appearance of the plot.

- **Title**
    - Show Title
    - Title Text
    - Font
    - Color
- **Plot**
    - Domain & Range Axis
        - Label
        - Font
        - Paint
    - Other
        - Ticks
            - Show tick labels
            - Tick label font
            - Show tick marks
        - Range
            - Auto-adjust range
            - Minimum range value
            - Maximum range value -TickUnit
            - Auto-selection of TickUnit
            - Tickunit Value
    - Appearance
        - Outline Stroke
        - Outline Paint
        - Background Paint
        - Orientation
- **Other**
    - Draw anti-aliased
    - Background paint
    - Series Paint
    - Series Stroke
    - Series Outline Paint
    - Series Outline Stroke

Finally, you export an image of the plot by right clicking on the image and selecting "Export As" and then selecting the image file format.

### Benchmark Dose Visualizations

The default visualizations are:

- **EPA BMDS Model Counts**

    ![EPA BMDS model counts](https://github.com/auerbachs/BMDExpress-2/blob/master/media/bmd-charts/bmds-model-counts.png?raw=true)
- **Best BMD Vs. Best BMDL**

    ![Best BMD Best BMDL](https://github.com/auerbachs/BMDExpress-2/blob/master/media/bmd-charts/best-bmd-best-bmdl.png?raw=true)
- **Best BMD Histogram**

    ![Best BMD Histogram](https://github.com/auerbachs/BMDExpress-2/blob/master/media/bmd-charts/best-bmd-histogram.png?raw=true)

Additional visualizations are available by making a selection in the `Select Graph View` dropdown list.

### Benchmark Dose Analysis Visualization Filters

These parameters are changed via the [filter panel](overview-of-the-main-view.md#filters-panel). You must also make sure that the `Apply Filter` box is checked in the [toggles panel](overview-of-the-main-view.md#toggles-panel) for these filters to be applied. The filters will be applied as soon as they are entered; there is no need to click any *apply* button other than the checkbox.

There is a filter available for every column in the BMD results table. Some particularly useful ones are:

- **Best BMD:** Filter by best BMD
- **Best BMD/BMDL:** Filter by BMD/BMDL ratio
- **Best BMDL:** Filter by best BMDL
- **Best BMDU:** Filter by best BMDU
- **Best BMDU/BMD:** Filter by BMDU/BMD ratio
- **Best BMDU/BMDL:** Filter by BMDU/BMDL ratio
- **Best Fit Log-Likelihood:** Filter by Log-Likelihood
- **Best Fit *P*-Value:** Filter by fit p-value
- **Gene ID:** Filter by gene IDs.
- **Gene Symbols:** Filter by gene symbols.

![Main BMD Results Filters Added](https://github.com/auerbachs/BMDExpress-2/blob/master/media/main-bmd-results-filters-added.png?raw=true)