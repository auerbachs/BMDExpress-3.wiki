Introduction
============

[Download BMDExpress 3 Software](https://github.com/auerbachs/BMDExpress-3/releases)

[New Features in BMDExpress 3](https://youtu.be/0TrTMHz0OOY)

BMDExpress is a desktop application for Windows, Mac or Linux ([See IMPORTANT warning](Benchmark-Dose-Analysis#important)) that enables analysis of dose-response data produced in differential gene expression experiments. It provides stepwise workflows that combine benchmark dose (BMD) calculations with functional classification analysis based on the combined probesets for individual genes, Gene Ontology ([GO](http://www.geneontology.org/)), Signaling Pathways ([Reactome](http://reactome.org/), [BioPlanet](https://tripod.nih.gov/bioplanet/)), or custom categories provided by the user. The end results are estimates of doses at which cellular processes are altered, based on an increase or decrease in response in expression levels compared to untreated controls. These estimates depend on fitting curves through the user's dose-response data. BMDExpress utilizes both parametric and non-parametric curve fitting methods. Model averaging is the new standard for analysis, and is introduced in version 3, but individual model curve fit "Best" BMD analysis is still available. EPA's parametric models are now implemented through native shared libraries, executed within the BMD Express application, rather than spawned individual processes. Finally, integrated IVIVE allows the user to convert benchmark concentration values from _in vitro_ studies into estimated external doses (i.e., oral equivalent doses).  

Parametric: US EPA BMDS software

[BMDS website](https://www.epa.gov/bmds)

[BMDS User Manual](https://www.epa.gov/bmds/benchmark-dose-software-bmds-32-user-guide-readme)

Non-parametric: Sciome GCurveP

[GCurveP website](https://www.sciome.com/GCurveP/GCurvep.html)

Examples:

[Example BMDExpress 2 expression data files](files/example%20data%20files.zip)

**Note:** Compressed zip file that contains 3 expression data files. User will need to unzip before using.

[Example BMDExpress 2 project file (.bm2)](files/Example%20Data%20version%202.2.zip)

**Note:** Compressed zip file that contains the .bm2 file used in the [tutorial videos](https://www.youtube.com/playlist?list=PLX2Rd5DjtiTeR84Z4wRSUmKYMoAbilZEc). User will need to unzip the file before loading into BMDExpress 2.

Basic Workflow
--------------

[Quickstart Video](https://www.youtube.com/watch?v=yWWG0bojLdc&index=1&list=PLX2Rd5DjtiTeR84Z4wRSUmKYMoAbilZEc)

![BMDExpress-2 workflow image](media/workflow.png)

[Before working with data, verify that necessary gene annotations are present, and up to date.](how-to-use-the-application.md#update-annotation-file) Annotations for the various genomic platforms are stored and maintained on the BMD Express 3 GitHub site. Before importing data, annotations must be present locally.

[Gene expression data is first imported into BMDExpress.](how-to-use-the-application.md#import-dose-response-data) The data must be correctly formatted as tab-delimited `.txt` files.

[Gene expression dose-response data is then (optionally) processed](statistical-and-fold-change-prefiltering.md) using one of several choices of statistical model, together with a fold change filter to identify probes/probe sets that demonstrate dose-response behavior in accordance with user-specified thresholds. Filtering the probe sets for such a threshold in dose-response behavior is not required, but will reduce noise in the data and the computation time required in the subsequent steps in the analysis. Alternatively, data sets can be prefiltered outside of BMDExpress (i.e., genes removed according to user-defined critera), and a subset of the data loaded and modeled.

[Dose response data is then fit using one of three modeling methods](benchmark-dose-analysis.md):

- ToxicR Model Averaging (introduced in version 3)
- Sciome GCurveP (non-parametric)
- EPA BMDS (deprecated)

ToxicR is an R package that utilizes the core functionality of the Benchmark Dose Software from US EPA (BMDS 3.2), together with BMDExpress 3, developed by the NIEHS (National Toxicology Program; NTP). It provides [model averaging through a Bayesean approach](files/MA.pdf).

ToxicR, and GCurveP each produce a single output, [based on the choice of input parameters](benchmark-dose-analysis.md#benchmark-dose-data-options-(non-parametric)).

In the case of BMDS modeling, the model that best describes the data without having too much complexity is selected for subsequent procedures. [The user can apply two approaches for paremetric model selection](benchmark-dose-analysis.md#benchmark-dose-data-options-(parametric)) including 1) a nested likelihood ratio test for the linear and polynomial models followed by an Akaike information criterion (AIC) that compares the best nested model to the exponential model, Hill model and the power model; or 2) a completely AIC-based selection process to compare all models.

After modeling is complete (best model in the case of BMDS), [probe/probeset identifiers are mapped onto unique genes](functional-classifications.md) based on [NCBI Entrez Gene identifiers](https://www.ncbi.nlm.nih.gov/gene). Entrez Gene IDs are subsequently matched to corresponding [Gene Ontology](http://www.geneontology.org/), Signaling Pathway (e.g., [Reactome](http://www.reactome.org/)), or user defined categories. Summary values representing the central tendencies and associated variability of the BMD, benchmark dose lower confidence limits (BMDL) and benchmark dose upper confidence limits (BMDU) for all the genes in each category are then computed.

Batchwise processing of multiple data sets is available at every step of the workflow. This is accomplished by standard multi-select keyboard/mouse click combinations specific to the host operating system.

[Results can then be exported](overview-of-the-main-view.md#exporting-analyses) as .csv files for additional analysis outside the scope of BMD Express.

Project files from BMDExpress 3 are saved in `.bm2` format or alternatively in `.json` format (much larger than `.bm2`). However, `.bmd` project files from the original BMDExpress can be imported in to the software and transformed into the `.bm2` format. **Note:** `.bmd` files loaded into BMDExpress retain all annotations and results contained in the original file, hence, it will appear that there is missing data in the results files and probe annotations may not match updated annotations that would be applied if the expression data was re-analyzed in BMDExpress 3.

BMDExpress 3 can analyze any continuous dose-response data. An example video on how to perform analysis on nongenomic data in BMDExpress 3 can be found [here](https://youtu.be/AhZHLbkLAuA).

Finally, [IVIVE](functional-classifications#IVIVE) is an adjunct functionality provided with BMDExpress 3 as a convience for additional post-processing of *in vitro* transcriptomic data.

Tutorial Videos
---------------

A [playlist of video tutorials](https://www.youtube.com/playlist?list=PLX2Rd5DjtiTeR84Z4wRSUmKYMoAbilZEc) created by Scott Auerbach is available. Videos will also be linked in each section for their relevant functions.

MacOS BMDExpress Fix
----------------
During the BMDS analysis, the EPA BMDS command line executables require gfortran libraries to be installed on your Mac.  If these libraries are not installed on your Mac, then there will be a bunch of -9999 values in the results table that were returned by the EPA BMDS command line executables.  The EPA BMDS executables were compiled under the assumption that the gfortran libraries are located in the folder: /usr/local/gfortran/lib

In case you have do not have the gfortran libraries installed, we offer a workaround solution outlined below. A [video tutorial](https://youtu.be/8byIeXbStl4) on how to install the gfortran libraries is also available.

1. Open Terminal
2. Create the directory that will contain the gfortran libs: `sudo mkdir -p /usr/local/gfortran/lib`
3. Download the gfortran libraries: [Click here to download MacOS gfortran libraries](files/mac_gfortran_deps.zip)
4. Inside the Terminal, change directory to Downloads: `cd Downloads`
5. Unzip the downloaded file: `unzip mac_gfortran_deps.zip`
6. Copy libgfortran.3.dylib to gfortran lib directory: `sudo cp libgfortran.3.dylib /usr/local/gfortran/lib/`
7. Copy libquadmath.0.dylib to gfortran lib directory: `sudo cp libquadmath.0.dylib /usr/local/gfortran/lib/`

Disclaimer:
It is your responsibility to perform these actions in compliance with the security protocols of your organization.  As with any file downloaded from the internet, you are highly encouraged to perform a virus scan on these files after you download them to ensure they have not been tampered with during the data transfer process. 


