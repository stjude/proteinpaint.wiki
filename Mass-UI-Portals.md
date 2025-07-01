**_This page contains draft content. Thank you for your patience as we make updates._**

The MASS UI is primarily designed to visualize cohort-based genomic and clinical data. Samples are annotated by dictionary and other term types. A MASS UI user may easily render these annotation data into interactive charts and plots, and dynamically filter, group, and partition cohort data to detect, analyze, and evaluate relevant patterns.


## How the Mass UI Works
The mass UI is available from curated datasets and a flexible dataset configuration file. The configuration file defines the structure and content of the portal, including the About section, available plots, and predefined visualizations. It enables dynamic control over the interface without requiring any custom code. Users navigate globally via the top navigation bar (detailed below), while engaging interactively with each plot on a granular level. Although the configuration governs the overall behavior of the portal, each plot remains individually configurable, enabling tailored user experiences within a unified framework.


## How to Launch
The mass UI is designed to launch from embedded websites via `runproteinpaint()`, uploading mass session files, or using URL parameters.


### Websites
Like all ProteinPaint tools, the mass UI can be [embedded](https://github.com/stjude/proteinpaint/wiki/Embedding) into websites. Most portals created from the mass UI are embedded into either the [St. Jude Cloud Visualization Community](https://viz.stjude.cloud/), external sites, or bespoke webpages. 

These are the publicly available portals:
* [St.Jude Survivorship Portal](https://viz.stjude.cloud/cancer-survivorship/visualization/st-jude-survivorship-portal~18)

### Mass Sessions
The mass sessions save the `mass` JSON object in `runproteinpaint()`. There are two ways to use mass sessions. Beforehand, open the default dataset portal and create the desired visualizations and customized filters and groups. Both methods are available from the `Sessions` button in the toolbar and clicking the `Save` menu option. Provide a name in the input bar and choose the appropriate option below. 
* _Browser_: The mass session is saved locally on the client 
* _File_: The mass session is downloaded as a .txt file

<!-- TODO: 
describe downloading and launching mass session files from url parameters 
shared sessions on the client
Include info about duration -->

### URLs
There are two ways to launch the mass UI from a URL: using a url parameters or opening a shared mass session. 


#### From a URL Parameter
Please refer to the instructions in our [URL parameter wiki page](https://github.com/stjude/proteinpaint/wiki/URL-parameters#mass-dataset) for more information.


#### From a Shared URL
Mass sessions can be shared by clicking the Sessions button in the toolbar (see description below). Each shared session generates a unique URL containing a mass-session-id parameter, as documented [here](https://github.com/stjude/proteinpaint/wiki/URL-parameters#mass-session-ids). The session remains accessible for a limited duration, which is displayed in the toolbar. By default, mass sessions are retained for 30 days.


## Navigation Tabs
_In development_
<!-- TODO: 
- about
- charts
- groups
- filter
- which ones are optional?
Mention custom tab names -->


## Plots
The dataset configuration defines the available plots, which appear as buttons in the Charts tab. For details about each plot, see the ‘Plots’ section in the sidebar to the right.


## Global Interactive Features
_In development_
<!-- TODO: 
- search
- undo/redo 
- Sessions button -->


## Technical Description
Please refer to the [mass UI README](https://github.com/stjude/proteinpaint/blob/master/client/mass/README.md) for a technical description. 