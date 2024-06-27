# Using custom tracks in ProteinPaint

* Tracks are defined as JSON objects.
* Submit tracks by launching a genome browser, see below:
* All text values are case-sensitive.

### Table of contents
* Use these color names
* Example
* Gallery
* Attributes applicable to all track types
* Track: bigWig for numerical data
* Track: a pair of bigWig for data from forward and reverse strands
* Track: JSON-BED
* Track: genomic profile combined with gene expression value (PGV)
* Track: splice junction
* Track: VCF
* Track: bampile
* Track: aicheck
* Track: GenomePaint
* Track: mdsjsonfile (custom GenomePaint dataset)
* Track: ASE, single-sample
* Track: Hi-C

### Use these color names
Common names such as red, green: https://en.wikipedia.org/wiki/Web_colors 
#FF0000
rgb(255,0,0)
rgba(255,0,0,.5)

### Example
Go to https://proteinpaint.stjude.org/ , launch hg19 genome browser and paste in following JSON text to add two tracks:

    [
    {"type":"bigwig","file":"hg19/hg19.100way.phastCons.bw","name":"UCSC phastCons 100ways","dotplotfactor":20,"height":100},
    {"type":"bedj","file":"anno/refGene.hg19.gz","name":"RefSeq genes","translatecoding":1,"color":"#417D4C","stackheight":20}
    ]

View or debug JSON with https://jsonlint.com/ 

The JSON track objects can be used with [embedding API](https://docs.google.com/document/d/1KNx4pVCKd4wgoHI4pjknBRTLrzYp6AL_D-j6MjcQSvQ/edit#).


### Gallery
https://proteinpaint.stjude.org/


### Attributes applicable to all track types 
Example:
    {
        "name":"name of the track",
        "type":<typecode>,
        “url”:”http://domain/file.gz”,
        “indexURL”:”http://domain/path/file.gz.tbi”,
        "file":"path/to/file.gz", // use this when not using URL
        “toppad”:5,
        “bottompad”:5
    }

* "name": STR
  * A string as track name
* "type": `<type>`
  * Typecode of the track. Allowed values are:
    * bigwig
    * bigwigstranded
    * bedj
    * profilegenevalue
    * junction
    * vcf
    * bampile
* "file": STR
* "url": STR
* "indexURL": STR
  * Either “file” or “url” should be provided, but not both. When using “file”, provide the relative path to the track file starting from <TP> directory as is configured on the ProteinPaint server.
  * When using URL for tabix-indexed files, by default it requires the index file to share URL with the .gz file. When it’s not sharing the URL, the attribute “indexURL” must be used to provide the URL of the index file.
* "toppad": INT
  * Number of pixels as the padding space on the top, default: 5
* "bottompad": INT
  * Number of pixels as the padding space at the bottom, default: 5
* "hidden": 1
  * If set, the track will be hidden by default and can be found in the track menu (by clicking the “Tracks” button)




