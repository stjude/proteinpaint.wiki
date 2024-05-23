# Table of Contents

* [Track data formats](#track-data-formats)

* [Juicebox Hi-C](#juicebox-Hi-C)

* [BED-like file](#BED-like-file)

* [Embedded in website](#Embedded-in-website) 

* [runproteinpaint function](#runproteinpaint-function)

* [Parameters](#Parameters)

* [User interface](#User-interface)








***

For examples of the Hi-C track, please visit the [Hi-C card](https://proteinpaint.stjude.org/?appcard=hic) on our homepage.

## [Track data formats](#table-of-contents)
A genomic interaction track can draw data from one of three sources:
1. Juicebox *.hic file, for Hi-C experiments. [Learn about juicebox](https://github.com/theaidenlab/Juicebox)
2. BED file, compressed and indexed
3. Copy-paste text data

## [Juicebox Hi-C](#table-of-contents)
This is a required data format for Hi-C interaction matrix information. The resulting file (*.hic) is a binary file. The file can be hosted using a publicly-accessible URL, or under the <TP> directory of the ProteinPaint server.

## [BED-like file](#table-of-contents)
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

## [Embedded in website](#table-of-contents)
Please see the examples in the [Hi-C card](https://proteinpaint.stjude.org/?appcard=hic). Click on the Code button to see the `runproteinpaint()` call. Please see [the documentation on embedding](https://github.com/stjude/proteinpaint/wiki/Embedding) for more information.

## [From a URL](#table-of-contents)
Please see the [Hi-C URL parameter documentation](https://github.com/stjude/proteinpaint/wiki/URL-parameters#hi-c). All URL parameters are documented on [this wiki page](https://github.com/stjude/proteinpaint/wiki/URL-parameters).

## [runproteinpaint function](#table-of-contents)

The `runproteinpaint()` function in ProteinPaint is used to create different views of genomic data. Here's how you can create the genome (whole genome), chromosome pair (intra or inter-chromosomal), and detailed views (zoomed-in views of chromosome pair):

1. `Genome View`: To create a genome view, you need to specify the genome parameter in the hic object. The genome parameter should be set to the genome version you want to visualize (e.g., 'hg19').


```
runproteinpaint({
  holder: document.getElementById('aaa'),
  parseurl: true,
  noheader: true,
  hic: {
        genome: 'hg19',
        file: "proteinpaint_demo/hg19/hic/hic_demo.hic",
        enzyme:"MboI"
    }
});
```


<img width="1294" alt="Screenshot 2024-05-23 at 7 01 26 AM" src="https://github.com/stjude/proteinpaint/assets/44287439/4cb99e37-ff9d-4278-b24f-01e1311d84b0">





2. `Chromosome pair View`: To create a Chromosome pair view, you need to specify the position1 and position2 parameters in the hic object. These parameters should be set to the chromosome pairs you want to visualize (e.g., 'chr1' and 'chr2'). 

```
    hic: {
        position1: 'chr1',
        position2: 'chr2'
    }
});
```



<img width="743" alt="Screenshot 2024-05-23 at 7 02 10 AM" src="https://github.com/stjude/proteinpaint/assets/44287439/ad886682-298a-4149-83c7-546eeba721b1">



3. `Detailed View`: To create a detailed view, you need to specify the position1 and position2 parameters in the hic object with the start and stop positions of the regions you want to visualize on each chromosome.

```
    hic: {
        position1: "chr8:125470045-130470044",
        position2: "chr4:172643663-177643662"
    }
});
```


<img width="1115" alt="Screenshot 2024-05-23 at 7 02 48 AM" src="https://github.com/stjude/proteinpaint/assets/44287439/e25d1d11-e5f3-4914-8a31-ecf87d213366">



Please replace 'hg19', 'chr1', 'chr2', and the start and stop positions with the actual values for your data. Also, remember to include any other necessary parameters for your specific use case.


### [Parameters](#table-of-contents) 

`parseurl`: This is a boolean value that determines whether ProteinPaint should parse the URL for parameters. If set to true, ProteinPaint will look for parameters in the URL.

`noheader`: This is a boolean value that determines whether ProteinPaint should display a header. If set to true, no header will be displayed.

`hic`: This is an object that contains parameters for the Hi-C data visualization.

`genome`: This is the genome version to be visualized. Common values include 'hg19', 'hg38', etc.

`file`: This is the path to the Hi-C data file. The file path must be under the 'tp' folder. For example, "tp/proteinpaint_demo/hg19/hic/hic_demo.hic". Alternatively, you can provide the Hi-C data via a URL. To do this, replace the file property with a url property, and set its value to the URL of the Hi-C data.


`enzyme`: This is the restriction enzyme used in the Hi-C experiment. Common values include 'MboI', 'HindIII', 'NcoI', 'NlaIII', etc. The available enzymes depend on the data in your Hi-C file.

`position1` and `position2`: These are the regions to be visualized. They should be in the format "chr:start-stop", where "chr" is the chromosome, and "start" and "stop" are the start and stop positions of the region.

The `state argument` in the runproteinpaint() function is an object that allows you to specify the initial state of the ProteinPaint visualization. This includes settings for the `normalization method (nmeth)` and the `matrix type (matrixType)`, among other options.

Here's a brief explanation of these two options:


`nmeth`: This option allows you to specify the normalization method to be used for the Hi-C data. The value should be a string that matches one of the available normalization methods in ProteinPaint. Common values include 'NONE', 'VC', 'VC_SQRT', 'KR', etc. The default value is 'NONE', which means no normalization is applied.

`matrixType`: This option allows you to specify the type of matrix to be used for the Hi-C data. The value should be a string that matches one of the available matrix types in ProteinPaint. Common values include 'observed', 'oe', 'expected', etc. The default value is 'observed'.



## [User interface](#table-of-contents)

### ProteinPaint Hi-C Data Visualization Tutorial
This tutorial will guide you through the process of visualizing Hi-C data using the ProteinPaint tool. We will be using the following URL for this tutorial:

### Step 1: Accessing the Visualization
Open the above URL in your web browser. This will take you directly to a specific Hi-C data visualization on the ProteinPaint tool. The parameters for this visualization are specified in the URL.

### Step 2: Understanding the URL Parameters
The URL contains several parameters that define the visualization:

genome=hg19: This sets the genome version to 'hg19'.
hicfile=files/hg19/nbl-hic/hic_NB69.inter.hic: This sets the path to the Hi-C data file.
enzyme=MboI: This sets the restriction enzyme used in the Hi-C experiment to 'MboI'.

### Step 3: Exploring the User Interface
Once the page is loaded, you will see a whole-genome view of the Hi-C data. This view shows the interaction frequencies between different regions of the genome.

### Step 4: Interacting with the Visualization (Genome view)
You can interact with this visualization by clicking on different parts of it. Clicking on a specific region will zoom in on that region and show a more detailed view of the interaction frequencies. This can be either an inter-chromosomal view (showing interactions between different chromosomes) or an intra-chromosomal view (showing interactions within the same chromosome).


### Step 5: Interacting with the Visualization (Chromosomal view)
When you click on a specific region in the Chromosomal View, the visualization will switch to the Detailed View. This view provides a more detailed look at the interactions within the selected region. In the Detailed View, you can see the specific interactions between different parts of the selected region. You can also use the options in the user interface to adjust the view, normalization method, matrix type, and min and max cut off values.

### Step 6: Interacting with the Visualization (Detailed view)
From the Detailed View, you can switch to the Horizontal View. This view provides a linear, horizontal representation of the genomic region, which can be useful for seeing the distribution of interactions along the length of the region. The resolution of the view can be adjusted and it goes up to Fragments. You can also use the options in the user interface to adjust the view, normalization method, matrix type, min and max cut off and values arc view.

<img width="1271" alt="Screenshot 2024-05-23 at 8 42 24 AM" src="https://github.com/stjude/proteinpaint/assets/44287439/71e91fbf-95d2-4404-90a1-10f6e3abd7ba">

