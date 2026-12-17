The isoform starburst plot (a starburst plot as in [Noushmehr et al. 2010](https://doi.org/10.1016/j.ccr.2010.03.017), drawn per transcript instead of per gene) compares two sample groups on two axes at once: how methylation changed at each transcript, and how that transcript's expression changed. It shows two panels side by side, one for each transcript's **core promoter** and one for its **transcript body**, because the two relate to transcription in opposite ways.

The plot is available for datasets with both per-CpG DNA methylation and transcript-level expression counts.

## How this Plot Works
Each point is one transcript, not one gene: a gene with several transcripts appears as several points, and a gene with an alternative promoter can sit in a different place for each of its start sites.

- **x axis, Δβ:** the mean change in methylation over the transcript's region, second group minus first group, on the 0-1 beta scale. Positive means hypermethylated in the second group.
- **y axis, log2 fold-change:** the transcript's expression change from a differential expression run on the same samples, second group over first group.

The two regions of a transcript:

| Region | Definition |
| --- | --- |
| Core promoter | the transcript's own TSS, from 2 kb upstream to 500 bp downstream |
| Transcript body | the transcript's span, less 2 kb at each end |

A region needs at least 5 CpGs with values to get a Δβ; a transcript without one is left out of that panel. So the two panels usually hold different numbers of transcripts.

**Samples.** Both axes come from the same samples: each group is cut to the samples that have both methylation and expression data. Beside a DMR scan that used confounding variables, samples with no value for one of them are left out too, as the scan left them out.

**Expression test.** The differential expression run is the one that the isoform volcano makes for the same groups: Wilcoxon by default, or the dataset's preferred method for transcripts. When neither group has more than 8 samples, edgeR runs instead. Transcripts with low counts are filtered out before testing, as in the volcano.

**Colors.** A transcript is colored when it passes both cutoffs, |Δβ| above the Δβ cutoff and expression q-value below the q-value cutoff:

- **Same direction**: methylation and expression moved the same way (hypermethylated and up, or hypomethylated and down).
- **Opposite direction**: they moved opposite ways (hypermethylated and down, or hypomethylated and up). Promoter methylation that silences a gene shows here.
- **Below cutoffs** (gray): everything else.

The count of colored transcripts in each quadrant is shown at its corner.

**Statistics above each panel:**
- the number of transcripts in the panel, and Spearman's ρ between Δβ and log2 fold-change over all of them;
- the **same-direction odds ratio** with its 95% confidence interval, from the four quadrant counts: (hyper-up × hypo-down) / (hyper-down × hypo-up). Above 1 means colored transcripts lean toward the same direction, below 1 toward the opposite direction. When a quadrant is empty, 0.5 is added to every count.

The first run for a pair of groups can take up to a minute. The methylation side is cached for the groups, so changing a cutoff, the test method or the count filters, or reopening the plot, is quick.

## How to Launch
There are three ways in:

1. **From the groups menu.** Create two groups in the Groups tab, open the differential analysis menu and choose DNA methylation. Under the counts of samples with methylation data, click `Isoform Starburst Plot`. The note under the button gives the number of samples with both methylation and expression, and the most transcripts that each panel can hold. Fewer are plotted, since transcripts with low counts and regions with fewer than 5 CpGs drop out. The button is disabled, with the reason as its tooltip, when the expression run cannot run on these samples, for example over its sample limit.
2. **From a differential methylation volcano.** Click the volcano's action button `Isoform starburst plot`. It opens as a plot of its own, for the same groups.
3. **Beside a DMR scan.** On a volcano of the `DMR scan` element class, the same button shows the plot beside the volcano, with its plot areas lined up with the volcano's. Click it again to hide it. Here it follows the volcano's `Exclude sex chromosomes` setting.

## Settings
Click the burger icon (☰) at the top left of the plot to open its settings:

- **|Δβ| cutoff** (default 0.05): the methylation change a transcript needs to be colored.
- **DE q-value cutoff** (default 0.05): the expression q-value a transcript needs to be colored.
- **Highlight genes:** type a gene symbol or a transcript id. A gene rings and names all of its transcripts; a transcript id rings only that transcript. Each highlighted gene or transcript is listed with a × to remove it.

Changing a cutoff redraws the plot from the cached data; it does not rerun the analysis.

## Clicking a Point
Hover over a point to see its transcript, gene and values. Click it for a menu:

- **Methylation track of the gene**, opened in the genome browser with the same two groups. Beside a DMR scan, the track marks the scan's DMRs.
- **Isoform expression: violin** or **box plot**, the transcript's expression in the two groups.

## Downloads
Click the download icon under the burger icon:

- **PDF Portrait / PDF Landscape:** both panels in one PDF.
- **SVG:** both panels in one SVG.
- **Multiple SVG:** each panel as an SVG of its own.
- **PDF, core promoter / PDF, transcript body:** one panel as a PDF of its own.

Each panel has its own axes and color legend, so either one stands alone in a figure.
