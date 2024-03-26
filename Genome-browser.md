## Genome browser
`block=1`

Launches a genome browser. Example:
https://proteinpaint.stjude.org/?block=on&genome=hg19&position=chr17:7568451-7591984&bigwigurl=UCSC_phyloP,http://hgdownload.soe.ucsc.edu/goldenPath/hg19/phyloP100way/hg19.100way.phyloP100way.bw 

`genome=<name>`

Required. Provides reference genome name.

### Genomic regions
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

### Individual track types
Optional. There is no parameter called “tracks”, but many different parameters to provide different types of tracks.

`bigwigfile=name,path/to/file.bw`

`bigwigurl=name,<URL>`

To provide “bigWig” tracks. Learn how to generate a bigWig file 
Provide one or more bigwig tracks, each in the form of “name,path-or-url”, all joined by comma. When using file, the files are hosted in the <TP> directory of the ProteinPaint server
Example
?bigwigfile=[name1],[path/to/file1.bw],[name2],[path/to/file2.bw],....
?bigwigurl=[name1],[url1],[name2],[url2]
Note that this method won’t allow setting Y scale or other configurations

`vcffile=name,path/to/file.vcf.gz`

`vcfurl=name,<URL>`

Provide one or more bgzipped and tabix-indexed VCF tracks. Requires VCF 4.2 format. Each in the form of “name,path-or-url”, all joined by commas.
URL format:
?vcffile=[name1],[path/to/file1],...
?vcfurl=[name1],[path/to/url1],...
Example: 


junctionfile=name,<path>
junctionurl=name,<URL>
Provide one or more junction tracks, see junction file format. Each in the form of “name,path-or-url”, all joined by commas.
URL format:
?junctionfile=[name1],[path/to/file1.gz],[name2],[path/to/file2.gz],....
Note that this method won’t allow configuring the junction type.

mdsjunctionfile=name,<path>
“MDS junction” track is the v2.0 of the junction track, work-in-progress. This parameter will provide one or more tracks, the file of which are hosted on the ProteinPaint server.
URL format:
?mdsjunctionfile=[name1],[path/to/file1.gz],[name2],[path/to/file2.gz],....

See mds=<dslabel>,<querykey> for method of launching a cohort junction track defined in an official GenomePaint dataset.

junctionmatrix=name,<path/to/file.gz>
Loads a junction-by-sample read count matrix file.
First line of the file is the header, first 5 fields are required as below. Rest of the fields are samples. The track has been tested to work with as many as 10,000 samples.
#chr \t start \t stop \t strand \t type \t sample1 \t sample2 … 


Each row is one junction.
Start and stop positions are 0-based.
Strand is always “+” for now.
Type is either “known” or “novel”.
Each sample field is the split read count. Blanks are allowed in place of 0.

The file must be sorted by coordinates, bgzipped, and tabix-index.

bedjfile=name,<path>
bedjurl=name,<URL>
Provide one or more JSON-BED tracks, see JSON-BED file format. Each in the form of “name,path-or-url”, all joined by comma.
bedjfilterbyname=<name>
Provide the ensembl IDs to filter JSON-BED tracks and/or NCBI IDs to filter RefGene tracks, separated by a space.
URL format:
bedjfilterbyname=[id1] [id2]...[idn] OR bedjfilterbyname=[id1]%20[id2]%20...[idn] 
bamfile=name,<path>
bamurl=name,<path>
Provide one or more BAM tracks. Each in the form of “name,path-or-url”, all joined by comma.
URL format:
?bamfile=[name1],[path/to/file1.bam],[name2],[path/to/file2.bam],....
bampilefile=name,<path>
bampile file format
?bampilefile=[name1],[path/to/file1.gz],[name2],[path/to/file2.gz],...

aicheckfile=name,<path>
aicheck file format
?aicheckfile=[name1],[path/to/file1.gz],[name2],[path/to/file2.gz],...

hictkfile=name,enzyme,<path>
hictkurl=name,enzyme,<URL>
Hi-C tracks to show as pyramid heatmap
hictknorm=STR
Can be used alongside hictkfile or hictkurl parameters. Value is comma-joined normalization strings e.g. VC, one string for each track.

arcfile=name,<path/to/file.gz>
bed file format

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-1ddca5e8-7fff-5e59-7503-3b8d3d68413c"><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">GenomePaint track</span></h2><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#85200c;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">svcnvfpkmurl=name,&lt;url&gt;</span></h3><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#85200c;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">svcnvfpkmfile=name,&lt;path&gt;</span></h3><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Submits a </span><a href="https://docs.google.com/document/d/1owXUQuqw5hBHFERm0Ria7anKtpyoPBaZY_MCiXXf5wE/edit#heading=h.2sz0rhdexazf" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">custom GenomePaint track</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">, must have the &ldquo;svcnv&rdquo; file. FPKM and VCF files are optional.</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">URL format:</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">?svcnvfpkmurl=[track_name],svcnv,[URL to svcnv.gz file],fpkm,[URL to fpkm.gz file],vcf,[URL to vcf.gz file]</span></p><br /><br /><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#85200c;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">mds=&lt;dslabel&gt;,&lt;querykey&gt;</span></h3><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Launches an official </span><a href="https://docs.google.com/document/d/1owXUQuqw5hBHFERm0Ria7anKtpyoPBaZY_MCiXXf5wE/edit?usp=sharing" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">GenomePaint track</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">.</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">URL format:</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">?mds=[dataset_label],[query_key]</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Example: </span><a href="https://proteinpaint.stjude.org/?block=on&amp;genome=hg19&amp;mds=Pediatric2,svcnv" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">https://proteinpaint.stjude.org/?block=on&amp;genome=hg19&amp;mds=Pediatric2,svcnv</span></a></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">An optional &ldquo;sample&rdquo; parameter could be added to launch Sample View, including the assay tracks available to that sample.</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Example: </span><a href="https://proteinpaint.stjude.org/?block=on&amp;genome=hg19&amp;mds=Pediatric2,svcnv&amp;sample=SJWLM019896_D1-PAKUIT" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">https://proteinpaint.stjude.org/?block=on&amp;genome=hg19&amp;mds=Pediatric2,svcnv&amp;sample=SJWLM019896_D1-PAKUIT</span></a></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The same method can be used to launch a cohort splice junction track defined in the same dataset.</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">TODO add example here.</span></p><br /><br /><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#85200c;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">mdsjson=&lt;path/to/file.json&gt;</span></h3><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#85200c;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">mdsjsonurl=&lt;URL&gt;</span></h3><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Launches a custom GenomePaint track using configurations defined in a JSON file. </span><a href="https://docs.google.com/document/d/1_eUrRsR9D-6AD5buNe30tmGICU-B3w67nz-XjpjnDyI/edit?usp=sharing" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">See JSON file specification</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">.</span></p><br /><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#85200c;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">mds3=&lt;dslabel&gt;</span></h3><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Launch a track with support for GDC API.</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Example: </span><a href="https://proteinpaint.stjude.org/?genome=hg38&amp;gene=ENST00000407796&amp;mds3=GDC" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">https://proteinpaint.stjude.org/?genome=hg38&amp;gene=ENST00000407796&amp;mds3=GDC</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Optionally, the &ldquo;token=&rdquo; parameter can be used to supply a GDC token to access controlled data. Without it, it will only access open-access data.</span></p><br /><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Track collections</span></h2><h3 dir="ltr" style="line-height:1.38;margin-top:16pt;margin-bottom:4pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#85200c;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">tkjsonfile=&lt;path/to/file.json&gt;</span></h3><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Loads a set of tracks from a JSON file in the &lt;TP&gt; directory of the ProteinPaint server. The JSON file is an array mixture of </span><a href="https://docs.google.com/document/d/1ZnPZKSSajWyNISSLELMozKxrZHQbdxQkkkQFnxw6zTs/edit?usp=sharing" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">track objects</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> and facet tables. Example:</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
[  {    "type": "bedj",    "file": "path/to/file.gz",    "name": "my track"  },  { … another track … },  {    "isfacet": true,    … a facet table, see below …   }]
--


</div><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&ldquo;level1&rdquo; still appears on the farthest left column and &ldquo;level2&rdquo; creates a new column in the middle. Both attributes create clickable links to show or hide all tracks in the specified level, at once. </span></p></b><br class="Apple-interchange-newline">GenomePaint track
svcnvfpkmurl=name,<url>
svcnvfpkmfile=name,<path>
Submits a [custom GenomePaint track](https://docs.google.com/document/d/1owXUQuqw5hBHFERm0Ria7anKtpyoPBaZY_MCiXXf5wE/edit#heading=h.2sz0rhdexazf), must have the “svcnv” file. FPKM and VCF files are optional.

URL format:
?svcnvfpkmurl=[track_name],svcnv,[URL to svcnv.gz file],fpkm,[URL to fpkm.gz file],vcf,[URL to vcf.gz file]


mds=<dslabel>,<querykey>
Launches an official [GenomePaint track](https://docs.google.com/document/d/1owXUQuqw5hBHFERm0Ria7anKtpyoPBaZY_MCiXXf5wE/edit?usp=sharing).
URL format:
?mds=[dataset_label],[query_key]
Example: https://proteinpaint.stjude.org/?block=on&genome=hg19&mds=Pediatric2,svcnv

An optional “sample” parameter could be added to launch Sample View, including the assay tracks available to that sample.
Example: https://proteinpaint.stjude.org/?block=on&genome=hg19&mds=Pediatric2,svcnv&sample=SJWLM019896_D1-PAKUIT

The same method can be used to launch a cohort splice junction track defined in the same dataset.
TODO add example here.


mdsjson=<path/to/file.json>
mdsjsonurl=<URL>
Launches a custom GenomePaint track using configurations defined in a JSON file. [See JSON file specification](https://docs.google.com/document/d/1_eUrRsR9D-6AD5buNe30tmGICU-B3w67nz-XjpjnDyI/edit?usp=sharing).

mds3=<dslabel>
Launch a track with support for GDC API.
Example: https://proteinpaint.stjude.org/?genome=hg38&gene=ENST00000407796&mds3=GDC 

Optionally, the “token=” parameter can be used to supply a GDC token to access controlled data. Without it, it will only access open-access data.

Track collections
tkjsonfile=<path/to/file.json>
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


Facet table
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

Adding a hierarchy to the facet table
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
