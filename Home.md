# Proteinpaint 

ProteinPaint it's a public web service at https://proteinpaint.stjude.org/. It was initially designed to visualize cancer coding mutations ([Nature Genetics 2016](https://www.nature.com/articles/ng.3466)), and later expanded to support more genomic data types from cancer ([Cancer Cell 2021](https://www.sciencedirect.com/science/article/pii/S1535610820306590)). At the core it is a genome browser to run different tracks on, and visualize diverse types of molecular and omics data at a genomic locus. Lately we're also focusing on population science, implementing data dictionaries, sample filtering, and biostatistics analysis, in the [Clinical data browser]( https://proteinpaint.stjude.org/survivorship/clinical-data-browser.html). We also developed the [ProteinPaint BAM track](https://academic.oup.com/bioinformatics/article/39/5/btad300/7152275?login=true)
 for read alignment visualization and variant genotyping.

## Customer References
[Installation](https://docs.google.com/document/d/1tkEHG_vYtT-OifPV-tlPeWQUMsEd3aWAKf5ExOT8G34/edit): installation documentation for customers 

[Build](https://github.com/stjude/proteinpaint/blob/master/container/README.md): how to obtain or build Proteinpaint as a Docker image
- [Option A: Pull a Prebuilt Image (Recommended)](https://github.com/stjude/proteinpaint/wiki/Installation-Option-A:-Pull-a-Prebuilt-Image-(Recommended))
- [Option B: Use NPM](https://github.com/stjude/proteinpaint/wiki/Installation-Option-B:-Use-NPM)
- [Option C: Build from Source](https://github.com/stjude/proteinpaint/wiki/Installation-Option-C:-Build-from-Source)

## ProteinPaint URL parameters

Many ProteinPaint features can be triggered or customized via URL parameters, resulting in a view that can be bookmarked or shared. URL parameters consist of “key=value” pairs. The keys are listed below, and are case-insensitive. File paths begin from but not include the TP directory on the ProteinPaint server.



- [Protein view](Protein-view)
- Genome Browser
- Non-genome browser features


## Plots

- [Scatter Plot](Scatter-plot)
- [Summary Plot](Summary-plot)
- [Matrix](Matrix)
- [Survival Plot](Survival-plot)
- [Violin Plot](Violin-plot)


## Posters

- [Survivorship portal poster for KIDS2023](images/sjlife-gav-kids23.pdf)

