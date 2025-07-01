**_This page contains draft content. Thank you for your patience as we make updates._**

The information in this wiki is intended for experienced bioinformaticians and developers. Please note that the ProteinPaint team **does not provide support or guidance** for creating ETLs or formatting data source files unless a formal collaboration or contract is in place.

For details about licensing, please refer to the [ProteinPaint licensing information](https://www.stjude.org/research/why-st-jude/shared-resources/technology-licensing/technologies/proteinpaint-web-application-for-visualizing-genomic-data-sj-15-0021.html) from the St. Jude Office of Technology Licensing.  

## Technical Requirements
Before attempting, one must: 
1. Possess a basic understanding of docker containers
2. Create and maintain ETLs specific to their usage

## Instructions

### Step 1: Pin Docker image
Pull a pinned docker image version. _Note:_ Pulling our latest published image may break your usage. 

### Step 2: Download reference files
Download the reference and support files to run the container. Please see the instructions [here](https://github.com/stjude/proteinpaint/wiki/Installation-Option-A:-Pull-a-Prebuilt-Image-(Recommended)#step-3)

### Step 3: Create Dataset File
Create a dataset js file. As a reference, see our [test dataset configuration file](https://github.com/stjude/proteinpaint/blob/master/server/dataset/termdb.test.ts).

### Step 4: Set up `serverconfig.json`
Create a `serverconfig.json`, similar to [container/ci/serverconfig.json](https://github.com/stjude/proteinpaint/blob/master/container/ci/serverconfig.json), including an entry for the custom dataset.  

### Step 5: Run container
Use `./run.sh ppfull:latest` (or a pinned image version from our github repo) in the container directory. 