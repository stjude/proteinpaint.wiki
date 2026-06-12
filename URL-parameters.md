# Table of Contents
* [Protein view](#Protein-view)
* [Genome browser](#Genome-browser)
  * [Genomic regions](#Genomic-regions)
  * [Individual track types](#Individual-track-types)
    * [BigWig](#BigWig)
    * [BCF/VCF](#BCFVCF)
    * [Lollipop/CNV/Mds3 track](#LollipopCNVMds3-track)
    * [Splice Junction](#Splice-Junction)
    * [JSON BED](#JSON-BED)
    * [BAM](#BAM)
    * [Allelic imbalance](#Allelic-imbalance)
    * [Hi-C](#Hi-C)
    * [Arc](#Arc)
    * [Linkage Disequilibrium](#Linkage-Disequilibrium)
    * [GenomePaint track (legacy)](#GenomePaint-track-legacy)
    * [Multiple tracks in one URL](#Multiple-tracks-in-one-URL)
  * [Track list and Facet Table](#Track-list-and-Facet-Table)
* [Non-genome browser features](#Non-genome-browser-features)
  * [Disco](#Disco)
  * [MASS dataset](#MASS-dataset)
  * [Mutation Heatmap](#Mutation-Heatmap)
  * [Sample scatterplot](#Sample-scatterplot)
  * [Single cell](#Single-cell)
  * [MA Volcano plot](#MA-Volcano-plot)
  * [GDC](#GDC)
  * [Internal Use](#Internal-Use)



# 

<br>
<br>
<br>



## [Protein view](#table-of-contents)
 `gene=<name>`

Generates view for a gene. Example:
https://proteinpaint.stjude.org/?genome=hg19&gene=kras&mds3=ClinVar 

Display a gene by given name. Value can be gene symbol or isoform accession, value is case-insensitive

Requires “genome” parameter. All types of custom track parameters can be used as well, as defined in the “block” section below.

Supports optional parameters:
* Built-in datasets using parameter “mds3”:
   * If more than 1, join by comma
   * Dataset must be hosted on the PP server
   * Value is case-insensitive
   * Example to load the “Pediatric” dataset:
      * https://proteinpaint.stjude.org/?genome=hg19&gene=kras&mds3=pediatricMds3
* When launching a dataset using the "mds3" key, highlight certain mutations matching with given name
   * Effect: any groups of mutation showing a match with the given name will be shown as expanded. All the rest of groups are folded. 
   * This feature is only intended for point mutation AA change name. The provided name must exactly match with the content in the DB or VCF file
   * Example: https://proteinpaint.stjude.org/?genome=hg19&gene=kras&mds3=pediatricMds3&hlaachange=G12D
* aarange=100,200
   * Specify range of AA residue to zoom in
   * Example: https://proteinpaint.stjude.org/?genome=hg38&gene=ENST00000407796&mds3=GDC&aarange=14,50



<br>
<br>

## [Genome browser](#table-of-contents)

`block=1`

Launches a genome browser. Example:
[https://proteinpaint.stjude.org/?block=on&genome=hg19&position=chr17:7568451-7591984&bigwigurl=UCSC_phyloP,http://hgdownload.soe.ucsc.edu/goldenPath/hg19/phyloP100way/hg19.100way.phyloP100way.bw](https://proteinpaint.stjude.org/?block=on&genome=hg19&position=chr17:7568451-7591984&bigwigurl=UCSC_phyloP,http://hgdownload.soe.ucsc.edu/goldenPath/hg19/phyloP100way/hg19.100way.phyloP100way.bw) 

`genome=<name>`

Required. Provides reference genome name.

<br>
<br>

## [Genomic regions](#table-of-contents)

Optional. Specify genomic regions.

`position=chr:start-stop`

Coordinates are 0-based, example
  * ?block=on&genome=hg19&position=chr1:1234-5678

Optionally, append a second region separated by semicolon. E.g. position=chr1:1234-5678;chr2:123-456
The second region is shown in a secondary panel that is scrolled independently from the first region.

`regions=...`

Value is multiple regions joined by comma. All regions are shown in one view and are scroll together.
  * ?block=on&genome=hg19&regions=chr1:111-222,chr2:333-444

Experimental feature: there is a bug of incorrect genomic ruler rendering when providing multiple regions.

`hlregion=chr:start-stop,...`

Optional. Provide one or more regions to highlight. Each region is in the format of “chr:start-stop”. Do not use commas in start or stop positions. Join multiple regions by comma.
There is a bug that it will highlight regions that are outside of view range.

<br>
<br>

## [Individual track types](#table-of-contents)
Optional. There is no parameter called “tracks”, but many different parameters to provide different types of tracks.

<br>

### [BigWig](#table-of-contents)
`bigwigfile=name,path/to/file.bw`

`bigwigurl=name,<URL>`

To provide “bigWig” tracks. [Learn how to generate a bigWig file](https://genome.ucsc.edu/goldenpath/help/bigWig.html)

  * Provide one or more bigwig tracks, each in the form of “name,path-or-url”, all joined by comma. When using file, the files are hosted in the <TP> directory of the ProteinPaint server
  * Example
    * ?bigwigfile=[name1],[path/to/file1.bw],[name2],[path/to/file2.bw],....
    * ?bigwigurl=[name1],[url1],[name2],[url2]
  * Note that this method won’t allow setting Y scale or other configurations

Example: [https://proteinpaint.stjude.org/?block=on&genome=hg19&bigwigfile=BigWig_Demo,proteinpaint_demo/hg19/bigwig/file.bw](https://proteinpaint.stjude.org/?block=on&genome=hg19&bigwigfile=BigWig_Demo,proteinpaint_demo/hg19/bigwig/file.bw)

<br>
<br>

### [BCF/VCF](#table-of-contents)

`mds3bcffile=name,path/to/file.vcf.gz`


Provide one bgzipped and tabix-indexed BCF tracks. Requires [VCF 4.2 format](https://samtools.github.io/hts-specs/VCFv4.2.pdf). Each in the form of “name,path-or-url”, all joined by commas.


Example: https://proteinpaint.stjude.org/?genome=hg38&gene=kras&mds3bcffile=custom,hg38/clinvar.hg38.bcf.gz

`mds3bcfurl=name,http://host/path/file.gz,http://host/path2/file.gz.csi`

Provide one above-mentioned bcf file that is remotely hosted. The index file URL is optional and only required when it's hosted from a different place.


Example: https://proteinpaint.stjude.org/?genome=hg38&gene=p53&mds3bcfurl=remote,https://proteinpaint.stjude.org/ppdemo/hg38/bcf/test.bcf.gz



### [Lollipop/CNV/Mds3 track](#table-of-contents)

`mds3=<dslabel>`

Launch a track with support for GDC API.
Example: https://proteinpaint.stjude.org/?genome=hg38&gene=ENST00000407796&mds3=GDC 

Genome browser example: https://proteinpaint.stjude.org/?genome=hg38&block=1&position=chr2:208248128-208248783&mds3=GDC 

CNV-only example: https://proteinpaint.stjude.org/?genome=hg38&block=1&position=chr2:208248128-208248783&mds3=GDC&cnvOnly=1

Optional params:
`“token=”` parameter can be used to supply a GDC token to access controlled data. Without it, it will only access open-access data.
filterObj=what
cnvOnly=true


<br>
<br>

### [Splice Junction](#table-of-contents)
`junctionfile=name,<path>`

`junctionurl=name,<URL>`

Provide one or more junction tracks, see [junction file format](https://docs.google.com/document/d/1PFva3Mn-U4VPNW0vHHC-CSnYBeotRnqbhCMQPmyLQG4/edit?usp=sharing). Each in the form of “name,path-or-url”, all joined by commas.

URL format:

    ?junctionfile=[name1],[path/to/file1.gz],[name2],[path/to/file2.gz],....

Note that this method won’t allow configuring the junction type.


`mdsjunctionfile=name,<path>`

“MDS junction” track is the v2.0 of the junction track, work-in-progress. This parameter will provide one or more tracks, the file of which are hosted on the ProteinPaint server.

URL format:

  ?mdsjunctionfile=[name1],[path/to/file1.gz],[name2],[path/to/file2.gz],....

See [`mds=<dslabel>,<querykey>`](https://docs.google.com/document/d/1e0JVdcf1yQDZst3j77Xeoj_hDN72B6XZ1bo_cAd2rss/edit#heading=h.mhf91inqvh4f) for method of launching a cohort junction track defined in an official GenomePaint dataset.


`junctionmatrix=name,<path/to/file.gz>`

Loads a junction-by-sample read count matrix file.
First line of the file is the header, first 5 fields are required as below. Rest of the fields are samples. The track has been tested to work with as many as 10,000 samples.

    #chr \t start \t stop \t strand \t type \t sample1 \t sample2 …

Each row is one junction.
  * Start and stop positions are 0-based.
  * Strand is always “+” for now.
  * Type is either “known” or “novel”.
  * Each sample field is the split read count. Blanks are allowed in place of 0.

The file must be sorted by coordinates, bgzipped, and tabix-index.

Example: [https://proteinpaint.stjude.org/?block=on&genome=hg19&junctionfile=RNA%20splice%20junction,proteinpaint_demo/hg19/junction/file.gz](https://proteinpaint.stjude.org/?block=on&genome=hg19&junctionfile=RNA%20splice%20junction,proteinpaint_demo/hg19/junction/file.gz)

<br>
<br>

### [JSON BED](#table-of-contents)

`bedjfile=name,<path>`

`bedjurl=name,<URL>`

Provide one or more JSON-BED tracks, see [JSON-BED file format](https://drive.google.com/open?id=1GP81rer7YEb0RpIej2XXfx-k7SCAL1Od9At_oczf06A). Each in the form of “name,path-or-url”, all joined by comma.

`bedjfilterbyname=<name>`

Provide the ensembl IDs to filter JSON-BED tracks and/or NCBI IDs to filter RefGene tracks, separated by a space.
URL format:
  * bedjfilterbyname=[id1] [id2]...[idn] OR bedjfilterbyname=[id1]%20[id2]%20...[idn] 

Example: [https://proteinpaint.stjude.org/?block=on&genome=hg19&bedjfile=JSON-BED,proteinpaint_demo/hg19/bedj/gencode.gz](https://proteinpaint.stjude.org/?block=on&genome=hg19&bedjfile=JSON-BED,proteinpaint_demo/hg19/bedj/gencode.gz)

<br>
<br>

### [BAM](#table-of-contents)

`bamfile=name,<path>`

`bamurl=name,<path>`

Provide one or more BAM tracks. Each in the form of “name,path-or-url”, all joined by comma.
URL format:
  * ?bamfile=[name1],[path/to/file1.bam],[name2],[path/to/file2.bam],....

Example: [https://proteinpaint.stjude.org/?genome=hg19&block=1&position=chr4:55589607-55590007&bamfile=Test%20WES%20BAM,proteinpaint_demo/hg19/bam/kit.exon8.del.bam](https://proteinpaint.stjude.org/?genome=hg19&block=1&position=chr4:55589607-55590007&bamfile=Test%20WES%20BAM,proteinpaint_demo/hg19/bam/kit.exon8.del.bam)


<br>
<br>

### [Allelic imbalance](#table-of-contents)

`aicheckfile=name,<path>`

[aicheck file format](https://drive.google.com/open?id=1dZIOoLLbQE-kmZ31Ia_5cud30d9UeRodP4hRCSw3HII)
?aicheckfile=[name1],[path/to/file1.gz],[name2],[path/to/file2.gz],...

Example: [https://proteinpaint.stjude.org/?block=on&genome=hg19&position=chr9:36816442-37058548&aicheckfile=Demo%20sample%20tumor%20allelic%20imbalance,proteinpaint_demo/hg19/aicheck/file.gz](https://proteinpaint.stjude.org/?block=on&genome=hg19&position=chr9:36816442-37058548&aicheckfile=Demo%20sample%20tumor%20allelic%20imbalance,proteinpaint_demo/hg19/aicheck/file.gz)


<br>
<br>

### [Hi-C](#table-of-contents)

`hictkfile=name,enzyme,<path>`

`hictkurl=name,enzyme,<URL>`

[Hi-C tracks to show as pyramid heatmap](https://docs.google.com/document/u/0/d/1MQ0Z_AD5moDmaSx2tcn7DyVKGp49TS63pO0cceGL_Ns/edit)

`hictknorm=STR`

Can be used alongside hictkfile or hictkurl parameters. Value is comma-joined normalization strings e.g. VC, one string for each track.

Example: [https://proteinpaint.stjude.org/?block=1&genome=hg19&position=chr7:13749862-20841903&hictkfile=Test_HiC,MboI,proteinpaint_demo/hg19/hic/hic_demo.hic&&hictknorm=VC](https://proteinpaint.stjude.org/?block=1&genome=hg19&position=chr7:13749862-20841903&hictkfile=Test_HiC,MboI,proteinpaint_demo/hg19/hic/hic_demo.hic&&hictknorm=VC)

<br>
<br>

### [Arc](#table-of-contents)

`arcfile=name,<path/to/file.gz>`

Example: [https://proteinpaint.stjude.org/?genome=hg19&block=1&position=chr11:7839893-9165172&arcfile=Arc%20Track,proteinpaint_demo/hg19/arc/mango.gz](https://proteinpaint.stjude.org/?genome=hg19&block=1&position=chr11:7839893-9165172&arcfile=Arc%20Track,proteinpaint_demo/hg19/arc/mango.gz)

[bed file format](https://docs.google.com/document/d/1MQ0Z_AD5moDmaSx2tcn7DyVKGp49TS63pO0cceGL_Ns/edit#heading=h.8zct8j3cscak)


<br>
<br>

### [Linkage Disequilibrium](#table-of-contents)

`ldfile=name,<path>`


Example: [https://proteinpaint.stjude.org/?block=on&genome=hg38&ldfile=European%20ancestry%20demo,proteinpaint_demo/hg38/LD/Euro_demo_slice.gz](https://proteinpaint.stjude.org/?block=on&genome=hg38&ldfile=European%20ancestry%20demo,proteinpaint_demo/hg38/LD/Euro_demo_slice.gz)


<br>
<br>

### [GenomePaint track (legacy)](#table-of-contents)

`svcnvfpkmurl=name,<url>`

`svcnvfpkmfile=name,<path>`

Submits a [custom GenomePaint track](https://docs.google.com/document/d/1owXUQuqw5hBHFERm0Ria7anKtpyoPBaZY_MCiXXf5wE/edit#heading=h.2sz0rhdexazf), must have the “svcnv” file. FPKM and VCF files are optional.

URL format:
?svcnvfpkmurl=[track_name],svcnv,[URL to svcnv.gz file],fpkm,[URL to fpkm.gz file],vcf,[URL to vcf.gz file]


`mds=<dslabel>,<querykey>`

Launches an official [GenomePaint track](https://docs.google.com/document/d/1owXUQuqw5hBHFERm0Ria7anKtpyoPBaZY_MCiXXf5wE/edit?usp=sharing).
URL format:
?mds=[dataset_label],[query_key]
Example: https://proteinpaint.stjude.org/?block=on&genome=hg19&mds=Pediatric2,svcnv

An optional “sample” parameter could be added to launch Sample View, including the assay tracks available to that sample.
Example: https://proteinpaint.stjude.org/?block=on&genome=hg19&mds=Pediatric2,svcnv&sample=SJWLM019896_D1-PAKUIT

The same method can be used to launch a cohort splice junction track defined in the same dataset.




### [Multiple tracks in one URL](#table-of-contents)
Example:

https://proteinpaint.stjude.org/?block=on&genome=hg19&junctionfile=RNA%20splice%20junction,proteinpaint_demo/hg19/junction/file.gz&bigwigfile=BigWig_Demo,proteinpaint_demo/hg19/bigwig/file.bw

<br>
<br>

## [Track list and Facet Table](#table-of-contents)

`tkjsonfile=<path/to/file.json>`

Loads a set of tracks from a JSON file in the <TP> directory of the ProteinPaint server. The JSON file is an array mixture of [track objects](https://docs.google.com/document/d/1ZnPZKSSajWyNISSLELMozKxrZHQbdxQkkkQFnxw6zTs/edit?usp=sharing) and facet tables. Please see our [documentation on how to create the JSON](https://github.com/stjude/proteinpaint/wiki/Track-list-and-Facet-Table). 

<br>

## [Non-genome browser features](#table-of-contents)
### [Disco](#table-of-contents)
If supported by a dataset, launch the disco via the sample id. 
`disco=1&&sample=[sample_id]`

Example `genome=hg38&dslabel=GDC&disco=1&sample=TCGA-AP-A059-01A`

### [MASS dataset](#table-of-contents)

#### JSON
The entire `mass` JSON object in `runproteinpaint()` can be used to open the mass UI. 

`mass=<stringified JSON>`

_Note: The object may exceed the number of characters allowed in a URL. In that instance, choose a different method._

#### Mass sessions
Mass session files downloaded from the mass UI can be launched using the parameters below. Use `-file` for a file in a local `tp` directory. Use `-url` for files stored in the cloud. 

`mass-session-file=<path/to/file.json>`

`mass-session-url=<http://host/file.json>`

#### Mass session ids
Mass session ids reference files stored on ProteinPaint servers. These URLs are generated when sharing a mass session, either by opening the link directly or copying the link.

_Note: These files are periodically deleted. See the duration on the UI_

`mass-session-id=<sessionID>`

<br>


### [Mutation Heatmap (Study files)](#table-of-contents)

`study=<path/to/file.json>`

Loads a study using the JSON file location.

URL format:
?study=path/to/mystudy.json
Example: [https://proteinpaint.stjude.org/?study=proteinpaint_demo/hg19/heatmap/heatmapDemo.json ](https://proteinpaint.stjude.org/?study=proteinpaint_demo/hg19/heatmap/heatmapDemo.json )


On PP server, the corresponding file is <TP>/path/to/mystudy.json

View this tutorial on [how to organize data into a study](https://drive.google.com/open?id=121SsSYiCb3NCU8jz0bF7UujFSN-1Y20b674dqa30iXE).


<br>

## [Sample scatterplot](#table-of-contents)

### Legacy Scatter plot
`scatterplot=1`

Launches a legacy scatter plot. This will be replaced by the sample scatterplot (below). 

### Sample scatterplot
Requires one of the following keys mdsjson, mdsjsonurl or tsnejson. 
 
`tsnejson=<path/to/file.json>`

Launches a custom samplescatterplot track using analysis data defined in JSON file. The JSON file should contain only data defined as analysisdata: { } in this document. [See JSON file specification.](https://docs.google.com/document/d/1XHi_WqVdarUNbc_ESMEBp2l-zwhnGcIfiBWA5n2omZQ/edit?usp=sharing) 
Example: https://proteinpaint.stjude.org/?scatterplot=1&genome=hg38&tsnejson=proteinpaint_demo/hg38/mdstsne/file.json

<br>

## [Single cell](#table-of-contents)
`singlecell=<path/to/file.json>`

Launches single cell app using meta data and UMAP/tsne data defined in a JSON file. The JSON file may also contain expression data but at minimum “file” pointing to the UMAP data. [See Single Cell Documentation](https://docs.google.com/document/d/1YVxw2aPru6bAlTzUfE9GAQAvzbiBiqJiBR1X-g5ZBLI/edit).

<br>

## [MA Volcano plot](#table-of-contents)
`mavbfile=<path/to/file>`

`mavburl=<path/to/file>`

Provide the path to the text file. Requires the genome URL parameter.
URL format: 
	?genome=[genomeName]&mavbfile=path/to/file.txt


<br>
<br>

## [GDC](#table-of-contents)

`gdcbamslice=1`

Trigger the GDC BAM slicing user interface to view them as [BAM tracks](https://proteinpaint.stjude.org/?genome=hg19&block=1&position=chr4:55589607-55590007&bamfile=Test%20WES%20BAM,proteinpaint_demo/hg19/bam/kit.exon8.del.bam). Example: https://proteinpaint.stjude.org/?gdcbamslice=1

Add additional parameters to fill in fields:

https://proteinpaint.stjude.org/?gdcbamslice=1&gdc_id=20d7550a-2cea-4544-a038-82ce552f49a0&gdc_pos=chr17:7673590-7674212 

https://proteinpaint.stjude.org/?gdcbamslice=1&gdc_id=83da8958-a18d-4843-a451-edbdee4e8c30&gdc_var=chr14.104780213.C.T 

<br>
<br>

## [Internal Use](#table-of-contents)

`appcard=<json file name || partial or complete card name>`

**For internal use: Render a track or app sandbox from the app drawer with the json file name. 

Acceptable URL formats for the JSON BED card: 
<br>
	`?appcard=bedj OR ?appcard=JSON OR ?appcard=JSON BED`

To open a specific example, use `&example=<example name>`

Open the Numeric Filter example in the JSON BED card:
<br>
        `?appcard=bed&example=Numeric Filter`

Examples: 
 * BigWig: https://proteinpaint.stjude.org/?appcard=bigwig
 * JSON BED: https://proteinpaint.stjude.org/?appcard=bedj
 * Splice Junction: https://proteinpaint.stjude.org/?appcard=junction
 * FusionEditor: https://proteinpaint.stjude.org/?appcard=fusioneditor
 * Heatmap: https://proteinpaint.stjude.org/?appcard=study
