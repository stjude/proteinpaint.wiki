### Non-genome browser features
#### MASS dataset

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

#### Sample scatterplot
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

#### Other apps

`gdcbamslice=1`

Trigger the GDC BAM slicing user interface to view them as [BAM tracks](https://proteinpaint.stjude.org/?genome=hg19&block=1&position=chr4:55589607-55590007&bamfile=Test%20WES%20BAM,proteinpaint_demo/hg19/bam/kit.exon8.del.bam). Example: https://proteinpaint.stjude.org/?gdcbamslice=1

Add additional parameters to fill in fields:

https://proteinpaint.stjude.org/?gdcbamslice=1&gdc_id=20d7550a-2cea-4544-a038-82ce552f49a0&gdc_pos=chr17:7673590-7674212 

https://proteinpaint.stjude.org/?gdcbamslice=1&gdc_id=83da8958-a18d-4843-a451-edbdee4e8c30&gdc_var=chr14.104780213.C.T 

#### Internal Use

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