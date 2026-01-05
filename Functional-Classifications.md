Functional Classifications
==========================

Introduction
------------

[Video demonstrating how to perform Functional Classification Analysis](https://www.youtube.com/watch?v=bsBQftLUWZs&index=10&list=PLX2Rd5DjtiTeR84Z4wRSUmKYMoAbilZEc&t=0s)

Benchmark dose (BMD) values are used as input for defined category analysis. Probeset identifiers are merged based on their NCBI Entrez Gene identifiers. When two or more probesets are associated with a single gene, the BMDs are averaged to obtain a single value corresponding to the Entrez ID. The Entrez IDs are then matched to various functional classifications. Included by default in BMDExpress 3 are:

- Individual Gene Analysis
- [Gene Ontology](http://www.geneontology.org/)
    - Universal
    - Biological processes
    - Molecular functions
    - Cellular component
- Signaling Pathway
    - [Reactome](http://www.reactome.org/)
    - [BioPlanet](https://tripod.nih.gov/bioplanet/)
- Defined category
    - User defined genes sets (e.g., signatures or proprietary pathway sets)

Summary values representing the central tendencies and associated variability of the BMDs and benchmark dose lower and upper confidence limits (BMDL and BMDU) for the genes in each category are calculated. In the case of "Individual Gene Analysis", single genes are the category, providing averages over multiple probesets for a given gene.

Choose the desired BMD result set(s) in the Data Selection Area, and select either:

- `Tools > Individual Gene Analysis`
- `Tools > Gene Ontology Analysis`
- `Tools > Signaling Pathway Analysis`
- `Tools > Defined Category Analysis`

![Select FC](media/select-fc.png)

### Functional Classification Categories

- **Individual Gene:** Uses the annotation associated with platform that was applied when the expression data loaded into the program

- **Gene Ontology:** Select the class of GO category for the analysis.

![Popup FC GO options](media/popup-fc-go-options.png)

- **Signaling Pathways:** Select the signaling pathway (Reactome or BioPlanet) categories for the analysis.

![Popup FC signaling](media/popup-fc-signaling.png)

- **Defined Category Analysis:** The defined category analysis provides the option to perform a functional classification with special categories defined by the user. These can be proprietary databases of signaling pathways, disease annotations, or any other grouping of genes and associated annotations. Select `Tools > Defined Category Analyses`.

![Popup FC defined category](media/popup-fc-defined-category.png)

   - Defined category analyses require two tab-delimited input files from the user:

       - **Probe Map File**: *(Must include at least two columns)*
            - Probe set or probe identifiers
            - Component identifiers (usually gene identifiers)
            - Example [Probe Map File](media/files/Probe-Map-File_Human_S1500_Probe-to-Entrez-Gene.txt)
       - **Category Map File**: *(Must include at least three columns)*
             - Category identifier: Unique Identifier of a pathway.
             - Category name: Descriptive name of a pathway.
             - Category component: Individual gene, only one per row.
             - Example [Category Map File](media/files/Category-Map-File_MsigDB-Hallmark-Gene-Sets.txt)

### Functional Classification Setup

![Popup FC GO](media/popup-fc-go.png)

**Note:** The setup screen for a Gene Ontology Analysis is shown here, but Individual Gene, Signaling Pathway and Defined Category Analysis use the same options below. The only difference is selecting which categories to use.

<details>
  <summary>Click to see Functional Classification setup options.</summary>

     - **Load Toxicokinetic Parameters:** If your data is from an in vitro test system and you would like to convert the in vitro BMD values to *in vivo* oral equivalent doses, or if you would like to perform forward toxicokinetic modeling to estimate internal dose, then tick "Load Toxicokinetic Parameters". The "Toxicokinetic Modeling" tab will then become active.
     - **Remove promiscuous probes:** When selected probes that map to more than one gene are removed from the functional classification analysis
     - **Remove BMD &gt; Highest Dose for Category Descriptive Statistics:** Remove probesets/features where the BMD is greater than the highest dose. Removing these probesets/features removes BMDS that are based on extrapolation beyond the measured dose range.
     - **Remove BMD with p-Value &lt; Cutoff:** Remove probesets/features where the best model’s goodness-of-fit *p*-value &lt; the defined cutoff. A likelihood ratio test is used to test whether the dose-related changes in mean response are significantly different from the fitted model values. If the p-value is low, there is a significant difference and therefore the model does not adequately describe the data. On the other hand, a high p value (> 0.1) indicates that the model appears to be adequate to describe the data.
     - **Remove genes with BMD/BMDL:** Filter based on the degree of uncertainty in the lower bound of the BMD estimate.
     - **Remove genes with BMDU/BMD:** Filter based on the degree of uncertainty in the upper bound of the BMD estimate .
     - **Remove genes with BMDU/BMDL:** Filter based on the overall degree of uncertainty in the BMD estimate.
     - **Remove genes with BMD values N fold below the lowest positive dose:** Filter out unrealistically small BMDs.
     - **Remove genes with maximum fold change:** Allows for filtering of probes based on fold change if the prefilter was run at a lower threshold. The value that is filtered on can be found in the column labeled  data table in the Benchmark Dose Analysis Section entitled "Max Fold Change Absolute Value". NOTE: If a prefilter was applied previously in the analysis workflow which removed probes, the probes can not be restored by using a lower threshold at this step.
     - **Remove genes with Prefilter p-value:** Allows for filtering of probes based on the prefilter p-value if the prefilter was run at a lower threshold. The value that is filtered on can be found in the column labeled  data table in the Benchmark Dose Analysis Section entitled "Prefilter P-value". NOTE: If a prefilter was applied previously in the analysis workflow which removed probes, the probes can not be restored by using a lower threshold at this step.
     - **Remove genes with Prefilter Adjusted p-value:** Allows for filtering of probes based on the adjusted prefilter p-value if the prefilter was run at a lower threshold. The value that is filtered on can be found in the column labeled  data table in the Benchmark Dose Analysis Section entitled "Prefilter Adjusted P-value". NOTE: If a prefilter was applied previously in the analysis workflow which removed probes, the probes can not be restored by using a lower threshold at this step.
     - **Eliminate Gene Set Redundancy:** Identifies gene sets in the Functional Classification that are identically populated with genes from the experiment. This is common with GO terms and large pathway gene sets.  If the gene sets are GO terms that are curated in the software and mapped to the platform (via the annotations) then this function first identifies which of the gene sets is more populated based on the "Percentage" populated. If the gene sets are still not differentiated then the gene set with the highest GO level (most specific) is selected. If there is still no differentiation between the gene sets then remaining identically populated gene sets are reported. In the case of Signaling Pathway Analysis and Defined Category Analysis only "Percentage" populated is considered and if differentiation is not possible then remaining identically the populated gene sets are reported.
    - **Minimum Recommended Settings:** It is recommended that the user employ "Remove BMD with p-Value &lt; Cutoff: **0.1**" and "Remove genes with BMDU/BMDL >: **40**" when running a Functional Classification. Depending on how the Prefilter step was performed the user may want to apply additional filtering for fold change and/or prefilter p-value to remove probes/genes not demonstrating significant change and/or effect size. 

- **Feature (Probeset/Probe) to Gene Conversion**

    - **Multiple features mapping to the same gene:**  Functional classification analyses are inherently gene-based while microarrays or other gene expression technology are based on probesets or probes (aka, features). In most cases there is only one probe or probe set per gene. In some cases, due to alternative splicing or annotation differences multiple features (probes/probesets) representing the same gene are incorporated into a gene expression platform.  When this occurs the software determines the average of the BMD, BMDL and BMDU values of the multiple features and assigns those values to the gene (identical to averaging for Individual Gene Analysis).

    - **Identify Conflicting features:**  Due to either biological or technical reasons, it is possible that the expression levels of the different probesets or probes that map to the same gene conflict. To identify genes with potentially conflicting probesets or probes, the user must check the _*Identify Conflicting Probesets*_ box and input a minimum correlation cutoff. Correlation coefficients are calculated between all probe sets or probes associated with a specific gene across the different doses.

    - **Correlation cutoff for conflicting features:** Genes with probe sets or probes not matching the minimum correlation cutoff are identified in the output.

</details>
<br />

### Toxicokinetic Analysis
BMDExpress provides a toxicokinetic workflow based on a pure java implementation of EPA's [HTTK R-package v1.8](https://cran.r-project.org/web/packages/httk/index.html) without the need for the user to perform additional work.

Switch on TK calculation by ticking "Load Toxicokinetic Parameters".
### *In Vitro In Vivo* Extrapolation (IVIVE)/Reverse TK

[Video demonstrating how to perform IVIVE analysis](https://youtu.be/0TrTMHz0OOY)

The IVIVE feature provides a conversion of the user’s in vitro concentration data (or what can be thought of as blood levels at steady state, Css) to an oral daily dose equivalent (or what can be thought of as an external dose). The oral daily dose equivalent allows for the direct comparison of in vitro experimental data to in vivo exposures (i.e. external dose levels) of interest (e.g., estimated or allowable intake levels). Specifically, BMDExpress provides an IVIVE workflow based on a pure java implementation of EPA's [HTTK R-package v1.8](https://cran.r-project.org/web/packages/httk/index.html) directly and without the need for the user to perform additional work.


BMDExpress IVIVE models the 3 compartment steady-state model from HTTK v1.8, and calculates the [oral equivalent](https://www.rdocumentation.org/packages/httk/versions/1.8/topics/calc_mc_oral_equiv) for the summary fields of the category analysis results. Oral equivalent refers to the oral dose in humans that would produce the BMD(x) result.

The [HTTK R-package contains many options](https://www.jstatsoft.org/article/view/v079i04) to estimate equivalent doses. Within BMDExpress, the IVIVE oral equivalent doses are calculated using [calc_mc_oral_equiv](https://www.rdocumentation.org/packages/httk/versions/1.8/topics/calc_mc_oral_equiv) and the 3 compartment steady-state model. This model estimates the constant administered oral equivalent dose per day that would lead to steady state concentration (Css) in blood equivalent to benchmark dose estimated for a pathway or gene from the in vitro data. Important general HTTK model assumptions include: 100% bioavailability, and chemical leaves the body either by passive glomerular filtration or metabolism (changed into a metabolite). Default values for input parameters are used, with the exception of those provided by the user:

<details>
  <summary>Click to see input parameters.</summary>

- **MW:** molecular weight (g/mol)
- **LogP:** lipophilicity
- **pK<sub>a</sub> Donor:** pH(s) at which hydrogen acceptor sites (if any) are at equilibrium
- **pK<sub>a</sub> Acceptor:** pH(s) at which hydrogne donor sites (if any) are at equilibrium
- **CL<sub>int</sub>:** instrinsic metabolic clearance (µL/min/10^6 hepatocytes)
- **FU<sub>p</sub>:** fraction of chemical free (i.e., unbound) in the presence of plasma
- **Dose Units:** in vitro concentration units (µM, nM, pM)
- **Output units:** desired output units (mg/kg/day or mmol/kg/day) 
- **Quantile:** desired concentration quantile to sample (between 0-1). Note that 95th concentration quantile is the same population as the 5th dose quantile. For more protective estimates, this parameter is by default to the 0.95 quantile
- **Species:** species desired for the oral equivalent estimation (human, rat, rabbit, dog, mouse)
</details>  <br />

BMDExpress carries with it an embedded database of chemical identifiers, with properties (MW, LogP, pK<sub>a</sub> Donor, pK<sub>a</sub> Acceptor, CL<sub>int</sub>, FU<sub>p</sub>). It is derived from the default table provided by the [HTTK package](https://www.rdocumentation.org/packages/httk/versions/1.8), [Sipes et al. 2017](http://footnote), and [ICE 2.0 OPERA](http://reference).

To perform an IVIVE analysis, first confirm that IVIVE analysis is appropriate; that the data is from an *in vitro* experiment. On the Toxicokinetic Modeling tab, select TK analysis Type, "IVIVE/Reverse TK", and type a chemical name and/or CAS# into the search box. If the database contains a match, the remainder of the form will be filled with database values. with that chemicals properties and auto populate input fields that will then be passed to the calc_mc_oral_equiv  function and used to calculate the in-vivo oral equivalent.  

![Popup FC ivive search](media/popup-fc-ivive-search.png)

![Popup FC ivive](media/popup-fc-ivive-options.png)

### Forward Toxicokinetics

[Video demonstrating how to perform Forward TK analysis](https://youtu.be)

The Forward TK (FTK) feature provides the ability to estimate the blood level (internal dose) of an externally dose of a chemical (e.g. a BMD value based on and external dose measured in units of mg/kg/day). The forward toxicokinetic calculations for maximum concentration (Cmax) use the exact solution of the equations of the one-compartment model that is used in the ‘httk’ R package (Pearce et al. 2017). The solution assumes that doses are each of the same amount and are administered as a gavage dose at fixed intervals. Parameters required for the calculation are 1) effective dose (D), 2) number of times the dose is administered (n), 3) interval between times of administration of doses (S, units h), 4) volume of distribution (Vd), 5) rate of absorption from the gut (kg, units h-1), 6) rate of elimination from the body compartment (ke, units h-1), and 7) time at end of experiment (tfinal, h, measured from the time of the first dose). The effective dose may be different from the actual administered dose because of adjustment for bioavailability.

[A more detailed explanation of the FTK method. ](media/files/ForwardTK.pdf)

<details>
  <summary>Click to show required parameters.</summary>
  - effective dose (D)
  - number of times the dose is administered (n)
  - interval between times of administration of doses (S, units h)
  - volume of distribution (Vd)- rate of absorption from the gut (kg, units h-1)
  - rate of elimination from the body compartment (ke, units h-1)
  - time at end of experiment (tfinal, h, measured from the time of the first dose).
</details>
<br />

To perform a forward toxicokinetic analysis, first confirm that FTK analysis is appropriate; that the data is from an *in vivo* experiment. Then, tick the box labeled "Load Toxicokinetic Parameters". The "Toxicokinetic Modeling" tab will then become enabled. On the Toxicokinetic Modeling tab, select TK analysis type, "Forward TK", and type a chemical name and/or CAS# into the search box. If the database contains a match, the remainder of the form will be filled with values database included with BMDExpress. with that chemicals properties and auto populate input fields that will then be passed to the one compartment model and used to calculate the estimated internal dose cMax.    

![Popup FC forwardtk search](media/popup-fc-forwardtk-search.png)

![Popup FC forwardtk search](media/popup-fc-forwardtk-options.png)

**Order of precedence for retrieving a chemical’s properties from the embedded DB:**  
For a given chemical and a given property we first look for the property value in the default HTTK package’s table.  If the property is not there, we look for the property value in the Sipes et al. 2017 table, and finally if the property value is not in the Sipes paper, we retrieve it from ICE 2.0 OPERA predictions table.

The user has the option to override any or all parameters via manual entry into the text fields. If a chemical is not present in the database, values must be entered manually.

For FTK BMDExpress employs a one compartment model, which assumes constant oral infusion and 100% absorbtion, and calculates the oral equivalent for the [summary fields of the category analysis results](#ivive-3-compartment-model-output).

### Functional Classification Results

[Video describing functional classification results](https://www.youtube.com/watch?v=2SJaGNVzQ-8&list=PLX2Rd5DjtiTeR84Z4wRSUmKYMoAbilZEc&index=11)

The tabular output from functional classification analysis consists of an identifier together with selected descriptors and summary values for each of the categories.

<details>
  <summary>Click to view list of functional classification results.</summary>
BMD Express 3's **Functional Classification** tool is a powerful results interpretation feature. It moves beyond individual gene analysis to examine dose-response relationships at a higher level, focusing on **gene sets** rather than single genes. The core idea is to see if a group of genes that share a common function (e.g., a biological process, a signaling pathway) shows a collective response to a chemical exposure. This is called **enrichment analysis**.

The tool first partitions all responsive genes into predefined classes. It then runs a **Fisher's Exact Test** to see if a particular class is **significantly enriched** with responsive genes. Finally, it provides summary statistics for the BMD values of all the genes within that enriched class, giving you a comprehensive picture of the toxicity at a functional level. 

***

### 1. GO, Pathway, and Gene Classification

These three classification types are all very similar in their output parameters, but they differ in the gene sets they analyze.

- **GO (Gene Ontology)**: The Gene Ontology is a widely used classification system for gene products. It organizes genes into a hierarchical structure based on their **Molecular Function**, **Biological Process**, and **Cellular Component**. Analyzing BMDs by GO term helps you understand if a specific biological process, like "oxidative stress" or "apoptosis," is sensitive to the chemical.
- **Pathway**: This option groups genes into known biological pathways, such as those from the **KEGG** or **Reactome** databases. This is useful for identifying if a particular signaling cascade, metabolic pathway, or disease-related pathway is being affected by the exposure.
- **Gene**: This is a unique classification where each individual gene is its own "class." It's essentially a way to run the BMD analysis for individual genes within the functional classification framework. The outputs will be similar to the main BMD analysis, but presented in a summary format.

***

### 2. Common Outputs (Shared Across All Classification Types)

- **GO/Pathway/Gene Set/Gene ID and Name**: These are the identifiers and names of the functional class being analyzed (e.g., a specific GO term or a KEGG pathway name).
- **GO Level**: This output is specific to **GO** analysis and indicates the hierarchical level of the GO term. Lower levels are more specific, while higher levels are broader.
- **All Genes (Expression Data)** and **All Genes (Platform)**: These values represent the total number of genes in the original expression dataset and on the microarray platform. They provide context for the size of the gene universe.
- **Input Genes**: The total number of genes that passed the prefilter step and were used for the BMD analysis.
- **Genes with BMD <= Highest Dose** and **Genes with BMD/BMDL <= X**: These are user-defined filters used to select only the most relevant genes. The first filters for genes with a BMD within the tested dose range, and the second filters for genes with a high-precision BMD.
- **Genes That Passed All Filters**: The number of genes in the current class that met all the filtering criteria.
- **Fisher's A, B, C, D Parameters**: These are the four numbers from the **Fisher's Exact Test contingency table**. They are crucial for understanding the enrichment of the gene set.
    - **A**: The number of genes in the class that passed the filters.
    - **B**: The number of genes not in the class that passed the filters.
    - **C**: The number of genes in the class that did not pass the filters.
    - **D**: The number of genes not in the class that did not pass the filters.
- **Fisher's Exact Left, Right, Two Tail P-Value**: These are the results of the Fisher's Exact Test. The **two-tail p-value** is the most common and indicates if the class is significantly enriched with responsive genes. A low p-value (e.g., < 0.05) suggests a significant enrichment.
- **Percentage**: The percentage of genes in the class that passed the filters.
- **Entrez Gene IDs, Gene Symbols, Probe IDs**: Lists of the identifiers for all the genes included in the current functional class.
- **Genes with Conflicting Probesets**: The number of genes where multiple probesets on the microarray gave conflicting results (e.g., one was up-regulated and another was down-regulated).
- **BMD/BMDL/BMDU Mean, Median, Minimum, Standard Deviation, wMean, wSD**: These are the summary statistics for the BMD, BMDL, and BMDU values of all the genes within the functional class. The mean and median provide a central tendency, while the standard deviation gives a measure of spread. The **wMean** (weighted mean) and **wSD** (weighted standard deviation) are weighted by the quality of the model fit. These values provide a single, representative point of departure for the entire functional group. The **minimum** values are often of interest for identifying the most sensitive genes within a class. In the case of individual gene analysis the BMD/BMDL/BMDU values (i.e., Mean, Median, Minimum) represent an average of the probes that pass all filtering criteria and correspond to a gene. If a probe is does not meet filtering criteria it is not considered in determination of the BMD/BMDL/BMDU values (i.e., Mean, Median, Minimum).
- **Percentile Index, BMD/BMDL/BMDU at 5th and 10th Percentile**: These values identify the BMDs at the 5th and 10th percentiles for all genes in the analysis, or for genes within a specific class. They represent the BMDs of the most sensitive genes and are often used as a more conservative point of departure for risk assessment. In the case of individual gene analysis the values in these columns represent an average of the probes that pass all filtering criteria and correspond to a gene. In the case of individual gene analysis the BMD/BMDL/BMDU at 5th and 10th Percentile represent an average of the probes that pass all filtering criteria and correspond to a gene.
- **BMD/BMDL/BMDU List**: A list of all the individual BMD values for the genes in the functional class.
- **Probes with Adverse Direction Up/Down, Genes with Adverse Direction Up/Down**: The number of probes and genes that are either up- or down-regulated. This helps you understand the overall direction of the biological effect.
- **Genes Up/Down Lists and Probes Lists**: Lists of the identifiers for genes and probes that are either up- or down-regulated.
- **Genes Up/Down BMD/BMDL/BMDU Mean, Median, SD**: Summary statistics for BMD, BMDL, and BMDU values, broken down by the direction of regulation. This allows you to see if up-regulated genes are, on average, more or less sensitive than down-regulated genes.
- **BMD/BMDL/BMDU list (up/down)**: Lists of the individual BMD values, broken down by direction.
- **Genes with Adverse Conflict Count, Genes Conflict List**: The number of genes with a conflicting direction of regulation (e.g., some probes are up, others are down).
- **Model Counts**: A tally of how many times each type of BMD model (e.g., Hill, Power) was the best-fitting model for the genes in this class.
- **Mean, Median, Min, Max, Standard Deviation Fold Change**: Summary statistics for the fold change values of the genes in the class.
- **Confidence Intervals for BMD/BMDL/BMDU**: These values provide a confidence range for the mean BMD, BMDL, and BMDU values for the entire gene set, offering a measure of uncertainty for the group-level summary.
- **Overall Direction, Percent Genes With Overall Direction Up/Down/Conflict**: These metrics provide a high-level summary of the most prevalent direction of regulation within the class.
- **Genes with BMD RSquared >= X**: The number of genes in the class whose best-fitting model had an R-squared value above a user-defined threshold. This is a quality control filter.
- **Min/Median/Max/Mean Model Fold Change**: Summary statistics for the modeled fold change values at the BMD.
- **Min/Median/Max/Mean Z-Score**: Summary statistics for the Z-scores, indicating the standardized magnitude of response for the group.
</details>  <br />
 
<details>
  <summary>Click to view IVIVE results.</summary>

- **Oral Equivalent BMD Mean:** Oral equivalent dose corresponding to the mean benchmark dose (BMD) for the genes in the category.
- **Oral Equivalent BMDL Mean:** Oral equivalent dose corresponding to the mean benchmark dose lower confidence limit (BMDL) for the genes in the category.
- **Oral Equivalent BMDU Mean:** Oral equivalent dose corresponding to the mean benchmark dose upper confidence limit (BMDU) for the genes in the category. 
- **Oral Equivalent BMD Median:** Oral equivalent dose corresponding to the median benchmark dose (BMD) for the genes in the category. 
- **Oral Equivalent BMDL Median:** Oral equivalent dose corresponding to the median benchmark dose lower confidence limit (BMDL) for the genes in the category.
- **Oral Equivalent BMDU Median:** Oral equivalent dose corresponding to the median benchmark dose upper confidence limit (BMDU) for the genes in the category. 
- **Oral Equivalent BMD Minimum:** Oral equivalent dose corresponding to the minimum benchmark dose (BMD) for the genes in the category. 
- **Oral Equivalent BMDL Minimum:** Oral equivalent dose corresponding to the minimum benchmark dose lower confidence limit (BMDL) for the genes in the category. 
- **Oral Equivalent BMDU Minimum:** Oral equivalent dose corresponding to the minimum benchmark dose upper confidence limit (BMDU) for the genes in the category. 
- **Oral Equivalent BMD Fifth Percentile:** Oral equivalent dose corresponding to the benchmark dose (BMD) at the 5th percentile for all genes in the GO category (including genes with no significant dose response). Note that the quantile chosen for the IVIVE calculation is in addition to the fifth percentile used for the BMD calculation.
- **Oral Equivalent BMDL Fifth Percentile:** Oral equivalent dose corresponding to the minimum benchmark dose lower confidence limit (BMDL) at the 5th percentile for all genes in the GO category (including genes with no significant dose response). Note that the quantile chosen for the IVIVE calculation is in addition to the fifth percentile used for the BMD calculation.
- **Oral Equivalent BMDU Fifth Percentile:** Oral equivalent dose corresponding to the minimum benchmark dose upper confidence limit (BMDL) at the 5th percentile for all genes in the GO category (including genes with no significant dose response). Note that the quantile chosen for the IVIVE calculation is in addition to the fifth percentile used for the BMD calculation.
- **Oral Equivalent BMD Tenth Percentile:** Oral equivalent dose corresponding to the benchmark dose (BMD) at the 10th percentile for all genes in the GO category (including genes with no significant dose response). Note that the quantile chosen for the IVIVE calculation is in addition to the tenth percentile used for the BMD calculation.
- **Oral Equivalent BMDL Tenth Percentile:** Oral equivalent dose corresponding to the minimum benchmark dose lower confidence limit (BMDL) at the 10th percentile for all genes in the GO category (including genes with no significant dose response). Note that the quantile chosen for the IVIVE calculation is in addition to the tenth percentile used for the BMD calculation.
- **Oral Equivalent BMDU Tenth Percentile:** Oral equivalent dose corresponding to the minimum benchmark dose upper confidence limit (BMDL) at the 10th percentile for all genes in the GO category (including genes with no significant dose response). Note that the quantile chosen for the IVIVE calculation is in addition to the tenth percentile used for the BMD calculation.
</details> <br />

<details>
  <summary>Click to view Forward TK results.</summary>

- **Forward PK BMD Mean Dose:** 
- **Forward PK BMDL Mean Dose:** 
- **Forward PK BMDU Mean Dose:** 
- **Forward PK BMD Median Dose:** 
- **Forward PK BMDL Median Dose:** 
- **Forward PK BMDU Median Dose:** 
- **Forward PK BMD Minimum Dose:** 
- **Forward PK BMDL Minimum Dose:** 
- **Forward PK BMDU Minimum Dose:** 
- **Forward PK BMD Fifth Percentile Dose:**
- **Forward PK BMDL Fifth Percentile Dose:** 
- **Forward PK BMDU Fifth Percentile Dose:** 
- **Forward PK BMD Tenth Percentile Dose:** 
- **Forward PK BMDL Tenth Percentile Dose:** 
- **Forward PK BMDU Tenth Percentile Dose:** 
</details> <br />  


### Functional Classification Visualizations  
<br />
<details>
  <summary>Click to view default visualizations</summary>

- **BMD Median Accumulation Plot:** A data point represents the number of gene sets (or probes in the BMD Analysis results view) that have BMD &lt;= the corresponding value on the horizontal axis. Note: Sudden y-axis jumps in the accumulation plot are indicative of multiple gene sets having the same median or mean BMD, BMDL or BMDU. Mouse over the spot at the bottom of the sudden increase to see the gene sets with the same BMD values.

    ![BMD Median accumulation plot](media/fc-charts/bmd-median-accumulation-plot.png)

- **BMD Median Vs. BMDL Median:**

    ![BMD Median vs BMDL median](media/fc-charts/bmd-median-vs-bmdl-median.png)

Additional visualizations are available by clicking on `Select Chart View` dropdown list:

- **Range Plot**

    ![Box and Whisker plot](media/fc-charts/box-and-whisker.png)

- **Bubble Chart:** BMD Median Vs. Negative Log of Fisher’s Two-Tailed p-value. The bubble size represents percentage of genes in a gene set that pass all filters.

    ![BMD Median vs log fishers two tail plot](media/fc-charts/bmd-median-vs--log-fishers-two-tail.png)

- **BMD and BMDL Bar Charts**

    ![BMD BMDL bar charts](media/fc-charts/bmd-bmdl-bar-charts.png)
    - BMD Median
    - BMDL Median
    - BMDU Median
    - BMD Mean
    - BMDL Mean
    - BMDU Mean

- **Accumulation Charts**

    ![Accumulation charts](media/fc-charts/accumulation-charts.png)
    - BMD, BMDL, BMDU | Mean and Median

- **Best Models Pie Chart**

    ![Best models pie chart](media/fc-charts/best-models-pie-chart.png)
    - BMDS Model Counts (unique)

- **Mean Histograms**

    ![Mean histograms](media/fc-charts/mean-histograms.png)
    - BMD Mean Histogram
    - BMDL Mean Histogram
    - BMDU Mean Histogram
    - BMD 5th Percentile Histogram
    - BMD 10th Percentile Histogram

- **Median Histograms**

    ![Median histograms](media/fc-charts/median-histograms.png)
    - BMD Median Histogram
    - BMDL Median Histogram
    - BMDU Median Histogram

- **BMD vs BMDL Scatter Plots**

    ![BMD BMDL Scatter Plots](media/fc-charts/bmd-bmdl-scatter-plots.png)
    - BMD Median Vs. BMDL Median
    - BMD Mean Vs. BMDL Mean
    - BMDU Mean Vs. BMD Mean

</details> <br />

### Functional Classification Filters

These parameters are changed via the [filter panel](overview-of-the-main-view.md#filters-panel). You must also make sure that the `Apply Filter` box is checked in the [toggles panel](overview-of-the-main-view.md#toggles-panel) for these filters to be applied. The filters will be applied as soon as they are entered; there is no need to click any *apply* button other than the checkbox. The filters correspond to the columns in the Functional Classification data table that is selected and filtering corresponds to values in these columns when values are entered into the boxes. Some of the commons ones that are used include Percentage (percentage that a gene set is populated by genes that pass all filters), Genes that pass all filters (number of genes that pass all filters in gene set) and Fisher Exact Two Tail (measure of statistical enrichment of the gene set).


