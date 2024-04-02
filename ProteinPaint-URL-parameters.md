## Protein view
### `gene=<name>`

Generates view for a gene. Example:
https://proteinpaint.stjude.org/?genome=hg19&gene=ALK&dataset=clinvar 

* Display a gene by given name. Value can be gene symbol or isoform accession, value is case-insensitive
* Requires “genome”
* Optionally, specify built-in datasets using parameter “dataset”:
   * If more than 1, join by comma
   * Dataset must be hosted on the PP server
   * Value is case-insensitive
   * Example to load the “Pediatric” dataset:
      * https://proteinpaint.stjude.org/?genome=hg19&gene=ALK&dataset=pediatric 
   * When using datasets, highlight certain mutations matching with given name
      * Effect: any groups of mutation showing a match with the given name will be shown as expanded. All the rest of groups are folded. 
      * This feature is only intended for point mutation AA change name. The provided name must exactly match with the content in the DB or VCF file
      * Example:
        * https://proteinpaint.stjude.org/?genome=hg19&gene=ALK&dataset=pediatric&hlaachange=G574R,F1174L 
   * All types of custom track parameters can be used as well, as defined in the “block” section below.


## Genome browser
`block=1`

Launches a genome browser. Example:
[https://proteinpaint.stjude.org/?block=on&genome=hg19&position=chr17:7568451-7591984&bigwigurl=UCSC_phyloP,http://hgdownload.soe.ucsc.edu/goldenPath/hg19/phyloP100way/hg19.100way.phyloP100way.bw](https://proteinpaint.stjude.org/?block=on&genome=hg19&position=chr17:7568451-7591984&bigwigurl=UCSC_phyloP,http://hgdownload.soe.ucsc.edu/goldenPath/hg19/phyloP100way/hg19.100way.phyloP100way.bw) 

`genome=<name>`

Required. Provides reference genome name.

## Genomic regions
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


## Individual track types
Optional. There is no parameter called “tracks”, but many different parameters to provide different types of tracks.

### BigWig
`bigwigfile=name,path/to/file.bw`

`bigwigurl=name,<URL>`

To provide “bigWig” tracks. [Learn how to generate a bigWig file](https://genome.ucsc.edu/goldenpath/help/bigWig.html)

  * Provide one or more bigwig tracks, each in the form of “name,path-or-url”, all joined by comma. When using file, the files are hosted in the <TP> directory of the ProteinPaint server
  * Example
    * ?bigwigfile=[name1],[path/to/file1.bw],[name2],[path/to/file2.bw],....
    * ?bigwigurl=[name1],[url1],[name2],[url2]
  * Note that this method won’t allow setting Y scale or other configurations

### VCF
`vcffile=name,path/to/file.vcf.gz`

`vcfurl=name,<URL>`

Provide one or more bgzipped and tabix-indexed VCF tracks. Requires [VCF 4.2 format](https://samtools.github.io/hts-specs/VCFv4.2.pdf). Each in the form of “name,path-or-url”, all joined by commas.

URL format:

    ?vcffile=[name1],[path/to/file1],...

    ?vcfurl=[name1],[path/to/url1],...

Example: 

### Splice Junction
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

### JSON BED

`bedjfile=name,<path>`

`bedjurl=name,<URL>`

Provide one or more JSON-BED tracks, see [JSON-BED file format](https://drive.google.com/open?id=1GP81rer7YEb0RpIej2XXfx-k7SCAL1Od9At_oczf06A). Each in the form of “name,path-or-url”, all joined by comma.

`bedjfilterbyname=<name>`

Provide the ensembl IDs to filter JSON-BED tracks and/or NCBI IDs to filter RefGene tracks, separated by a space.
URL format:
  * bedjfilterbyname=[id1] [id2]...[idn] OR bedjfilterbyname=[id1]%20[id2]%20...[idn] 

### BAM

`bamfile=name,<path>`

`bamurl=name,<path>`

Provide one or more BAM tracks. Each in the form of “name,path-or-url”, all joined by comma.
URL format:
  * ?bamfile=[name1],[path/to/file1.bam],[name2],[path/to/file2.bam],....


### Allelic imbalance

`aicheckfile=name,<path>`

[aicheck file format](https://drive.google.com/open?id=1dZIOoLLbQE-kmZ31Ia_5cud30d9UeRodP4hRCSw3HII)
?aicheckfile=[name1],[path/to/file1.gz],[name2],[path/to/file2.gz],...


### Hi-C

`hictkfile=name,enzyme,<path>`

`hictkurl=name,enzyme,<URL>`

[Hi-C tracks to show as pyramid heatmap](https://docs.google.com/document/u/0/d/1MQ0Z_AD5moDmaSx2tcn7DyVKGp49TS63pO0cceGL_Ns/edit)

`hictknorm=STR`

Can be used alongside hictkfile or hictkurl parameters. Value is comma-joined normalization strings e.g. VC, one string for each track.

### Arc

`arcfile=name,<path/to/file.gz>`

[bed file format](https://docs.google.com/document/d/1MQ0Z_AD5moDmaSx2tcn7DyVKGp49TS63pO0cceGL_Ns/edit#heading=h.8zct8j3cscak)

### Linkage Disequilibrium

`ldfile=name,<path>`


Example: [https://proteinpaint.stjude.org/?block=on&genome=hg38&ldfile=European%20ancestry%20demo,proteinpaint_demo/hg38/LD/Euro_demo_slice.gz](https://proteinpaint.stjude.org/?block=on&genome=hg38&ldfile=European%20ancestry%20demo,proteinpaint_demo/hg38/LD/Euro_demo_slice.gz)



## GenomePaint track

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
TODO add example here.


`mdsjson=<path/to/file.json>`

`mdsjsonurl=<URL>`

Launches a custom GenomePaint track using configurations defined in a JSON file. [See JSON file specification](https://docs.google.com/document/d/1_eUrRsR9D-6AD5buNe30tmGICU-B3w67nz-XjpjnDyI/edit?usp=sharing).

`mds3=<dslabel>`

Launch a track with support for GDC API.
Example: https://proteinpaint.stjude.org/?genome=hg38&gene=ENST00000407796&mds3=GDC 

Optionally, the `“token=”` parameter can be used to supply a GDC token to access controlled data. Without it, it will only access open-access data.


## Track collections

`tkjsonfile=<path/to/file.json>`

Loads a set of tracks from a JSON file in the <TP> directory of the ProteinPaint server. The JSON file is an array mixture of [track objects](https://docs.google.com/document/d/1ZnPZKSSajWyNISSLELMozKxrZHQbdxQkkkQFnxw6zTs/edit?usp=sharing) and facet tables. Example:


    [
      {
        "type": "bedj",
        "file": "path/to/file.gz",
        "name": "my track"
      },
      { … another track … },
      {
        "isfacet": true,
        … a facet table, see below … 
      }
    ]

### Facet table
A facet table can be encoded in the JSON file as an object.

      {
        "isfacet": true,
        "name": "My facet table",
        "tracks": [
          {
            "type": "bigwig",
            "assay": "WGBS",
            "sample": "Retina Wk 10",
            "file": "retina/hg19/wgbs/Methyl-FW10.bw",
            "name": "Retina Wk 10, WGBS"
          },
          {
            "type": "bigwig",
            "assay": "WGBS",
            "sample": "Retina Wk 14",
            "file": "retina/hg19/wgbs/Methyl-FW14.bw",
            "name": "Retina Wk 14, WGBS"
          },
          … more tracks 
        ]
      }

In which “assay” and “sample” attributes are required for all tracks in a table. Then, unique lists of assay and sample names from the track list are used to build a facet table accessible from the Track button. Click on a cell, or sample and assay header to selectively show/hide tracks.

### Adding a hierarchy to the facet table
Samples may be presented in a two or three level hierarchical structure, shown on the left-hand side of the facet table. 

To create a two level structure, add the “level1” attribute.

    {        
            "assay": "WGBS",
            "type": "bigwig",
            "name": "WGBS RB patient rep1",
            "level1": "RB",
            "sample": "patient rep1",
            "file": "retina/hg19/wgbs/Methyl-RB-D1.bw"
          },
          … more tracks 

This creates a new column on the farthest left hand side grouping samples assigned to the same value. A clickable link is also created, so all tracks in the group may be shown or hidden at once. 

<img width="220" alt="1" src="https://github.com/stjude/proteinpaint/assets/44287439/e94a55c4-71e4-471f-b052-ba180ae87e25">


To create a two level structure, add the “level1” and “level2” attributes. 

          {        
            "assay": "WGBS",
            "type": "bigwig",
            "name": "WGBS RB patient rep1",
            "level1": "RB",
            "level2": "patient",
            "sample": "patient rep1",
            "file": "retina/hg19/wgbs/Methyl-RB-D1.bw"
          },
          … more tracks 


“level1” still appears on the farthest left column and “level2” creates a new column in the middle. Both attributes create clickable links to show or hide all tracks in the specified level, at once.  


<img width="238" alt="2" src="https://github.com/stjude/proteinpaint/assets/44287439/cbb3e55c-6fd5-4ed0-9f69-bfdf0927666c">



[Skip to content](https://github.com/stjude/proteinpaint/wiki/Non-genome-browser-features/_edit#start-of-content)
https://github.com/stjude
/
[proteinpaint](https://github.com/stjude/proteinpaint)

Type / to search

[Code](https://github.com/stjude/proteinpaint)
Issues
42
Pull requests
3
[Actions](https://github.com/stjude/proteinpaint/actions)
Projects
1
[Wiki](https://github.com/stjude/proteinpaint/wiki)
Security
8
[Insights](https://github.com/stjude/proteinpaint/pulse)
Editing Non genome browser features
 
 
Non genome browser features
Write
Preview
    
Edit mode: 
Markdown
## Non-genome browser features
## MASS dataset

`mass=<stringified JSON>`

`mass-session-file=<path/to/file.json>`

`mass-session-url=<http://host/file.json>`

`mass-session-id=<sessionID>`

`study=<path/to/file.json>`

Loads a study using the JSON file location.

URL format:
?study=path/to/mystudy.json


On PP server, the corresponding file is <TP>/path/to/mystudy.json

View this tutorial on [how to organize data into a study](https://drive.google.com/open?id=121SsSYiCb3NCU8jz0bF7UujFSN-1Y20b674dqa30iXE).

## Sample scatterplot
(To be cleaned up)

`scatterplot=1`

Launches a legacy scatter plot, not the sample scatter plot. Requires one of the following keys mdsjson, mdsjsonurl or tsnejson. 
 
`tsnejson=<path/to/file.json>`

Launches a custom samplescatterplot track using analysis data defined in JSON file. The JSON file should contain only data defined as analysisdata: { } in this document. [See JSON file specification.](https://docs.google.com/document/d/1XHi_WqVdarUNbc_ESMEBp2l-zwhnGcIfiBWA5n2omZQ/edit?usp=sharing) 
Example: https://proteinpaint.stjude.org/?scatterplot=1&genome=hg38&tsnejson=proteinpaint_demo/hg38/mdstsne/file.json

`singlecell=<path/to/file.json>`

Launches single cell app using meta data and UMAP/tsne data defined in a JSON file. The JSON file may also contain expression data but at minimum “file” pointing to the UMAP data. [See Single Cell Documentation](https://docs.google.com/document/d/1YVxw2aPru6bAlTzUfE9GAQAvzbiBiqJiBR1X-g5ZBLI/edit).

`mavbfile=<path/to/file>`

`mavburl=<path/to/file>`

Provide the path to the text file. Requires the genome URL parameter.
URL format: 
	?genome=[genomeName]&mavbfile=path/to/file.txt

## Other apps

`gdcbamslice=1`

Trigger the GDC BAM slicing user interface to view them as [BAM tracks](https://proteinpaint.stjude.org/?genome=hg19&block=1&position=chr4:55589607-55590007&bamfile=Test%20WES%20BAM,proteinpaint_demo/hg19/bam/kit.exon8.del.bam). Example: https://proteinpaint.stjude.org/?gdcbamslice=1

Add additional parameters to fill in fields:

https://proteinpaint.stjude.org/?gdcbamslice=1&gdc_id=20d7550a-2cea-4544-a038-82ce552f49a0&gdc_pos=chr17:7673590-7674212 

https://proteinpaint.stjude.org/?gdcbamslice=1&gdc_id=83da8958-a18d-4843-a451-edbdee4e8c30&gdc_var=chr14.104780213.C.T 

## Internal Use

`appcard=<jsonfilename>`

**For internal use: Render a track or app sandbox from the app drawer with the json file name. 

URL format: 
	?appcard=bigwig

Examples: 
 * BigWig: https://proteinpaint.stjude.org/?appcard=bigwig
 * JSON BED: https://proteinpaint.stjude.org/?appcard=bedj
 * Splice Junction: https://proteinpaint.stjude.org/?appcard=junction
 * FusionEditor: https://proteinpaint.stjude.org/?appcard=fusioneditor
 * Heatmap: https://proteinpaint.stjude.org/?appcard=study
No file chosen
Attach files by dragging & dropping, selecting or pasting them.
Edit message
Write a small message here explaining this change. (Optional)
Footer
© 2024 GitHub, Inc.
Footer navigation
[Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
[Privacy](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
[Security](https://github.com/security)
[Status](https://www.githubstatus.com/)
[Docs](https://docs.github.com/)
[Contact](https://support.github.com/?tags=dotcom-footer)
Manage cookies
Do not share my personal information