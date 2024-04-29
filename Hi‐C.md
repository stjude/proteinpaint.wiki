Page under development

For examples of the Hi-C track, please visit the [Hi-C card](https://proteinpaint.stjude.org/?appcard=hic) on our homepage.

# Track data formats
A genomic interaction track can draw data from one of three sources:
1. Juicebox *.hic file, for Hi-C experiments. [Learn about juicebox](https://github.com/theaidenlab/Juicebox)
2. BED file, compressed and indexed
3. Copy-paste text data

## Juicebox Hi-C
This is a required data format for Hi-C interaction matrix information. The resulting file (*.hic) is a binary file. The file can be hosted using a publicly-accessible URL, or under the <TP> directory of the ProteinPaint server.

## BED-like file
Example: 
```
chr1    713192  714392  chr1    1091970 1094482 1
chr1    713192  714392  chr1    1141602 1143157 1
chr1    792622  794350  chr1    803459  806745  1
chr1    792622  794350  chr1    808880  812725  1
chr1    792622  794350  chr1    872223  875765  4
chr1    792622  794350  chr1    988940  990936  1
```

Columns:
1. Chromosome of 1st region
2. Start coordinate of 1st region
3. Stop coordinate of 1st region
4. Chromosome of 2nd region
5. Start coordinate of 2nd region
6. Stop coordinate of 2nd region
7. Numerical value

Notes:
* Separate columns by tabs
* Coordinate positions are 0-based
* Each A-B interaction must be represented by two lines:
  * First line: chrA startA stopA chrB startB stopB value
  * Second line: chrB startB stopB chrA startA stopA value

To prepare a text file into track file, run following:
```
$ sort -k1,1 -k2,2n file > sortedfile
$ bgzip sortedfile
$ tabix -p bed sortedfile.gz
```

This generates two files, “sortedfile.gz” and “sortedfile.gz.tbi”.

To host this track, put both files under the same directory on a web server and obtain URL to the .gz file. Alternatively, put both files under the <TP> directory of the ProteinPaint server and obtain path to the .gz file.

## Text data, copy & paste
Example: 
```
chr5	98725000	98750000	chr5	99675000	99700000	0,255,255	12.0
chr5	20725000	20750000	chr5	34100000	34125000	0,255,255	13.0
chr5	21525000	21550000	chr5	29425000	29450000	0,255,255	17.0
chr5	177375000	177400000	chr5	178925000	178950000	0,255,255	18.0
```

Columns:
1. Chromosome of 1st region
2. Start coordinate of 1st region
3. Stop coordinate of 1st region
4. Chromosome of 2nd region
5. Start coordinate of 2nd region
6. Stop coordinate of 2nd region
7. This field is not used
8. Numerical value

Notes:
* Separate columns by either tabs or spaces; multiple consecutive tabs or spaces are considered to be one separator
* Each interaction is represented by one line, no duplication
* Interactions can be intra- or inter-chromosomal.
* Genomic positions are 1-based. Start and stop can be the same position.

# Running the Hi-C track
## From user interface
* Navigate to the [ProteinPaint homepage](https://proteinpaint.stjude.org/)
* Select the appropriate genome assembly from the drop down in the header. Click on the genome browser button to the right. 
* Click “Tracks” > “Add custom track” > “Interaction”
* Select your data type from the radio buttons. Then fill in required information to add the track and display

## Embedded in website
Please see the examples in the [Hi-C card](https://proteinpaint.stjude.org/?appcard=hic). Click on the Code button to see the `runproteinpaint()` call. Please see [the documentation on embedding](https://github.com/stjude/proteinpaint/wiki/Embedding) for more information.

## From a URL
Please see the [Hi-C URL parameter documentation](https://github.com/stjude/proteinpaint/wiki/URL-parameters#hi-c). All URL parameters are documented on [this wiki page](https://github.com/stjude/proteinpaint/wiki/URL-parameters).



