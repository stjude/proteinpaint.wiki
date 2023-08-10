![Scatter plot example](images/scatter.png)


The [scatter plot](https://proteinpaint.stjude.org/?noheader=1&mass={%22dslabel%22:%22PNET%22,%22genome%22:%22hg19%22,%22plots%22:[{%22chartType%22:%22sampleScatter%22,%22name%22:%22Methylome%20TSNE%22,%22colorTW%22:{%22id%22:%22TSNE%20Category%22}}]}), as its name implies, displays a scatter plot where the coordinates are read either from a dataset text file,
usually some tsne plot, or are dynamically chosen from the summary plot (using the dictionary variables). To control features of the plot, to the top left there is a burguer menu, where you can set the plot width and height or the sample size, for example. The color and shape attributes allow you to select a dictionary variable to color or shape samples based on the variable values. You can even use a regression method when using the summary plot, to see relations between the variables.

<img src="images/summary-scatter.png" width="500">


Down to the left there are tools to zoom in/out the plot and move it. You can use these buttons or the mouse to interact with the plot. To zoom with the mouse you need to press the Ctrl key first. The download button allows you to download the plot image. The lasso toggle allows you to select samples and, for example, create a filter or create groups of samples to do analysis. These groups will be also added to the groups tab, where you can create custom variables based on your selection of samples. The filter allows you to apply a global filter and can be edited later from the filter tab. After lassoing you will see a menu with options to edit the samples, add a group and/or use this group to create a filter. If you select to edit the samples a table is displayed where you can remove samples from the selection or rename the group. 

<img src="images/table-samples.png" width="200">

A group can also be created using the search button, that allows you to filter samples by name, color or shape. Once a group is created you can access menu options like 'Survival Analysis' or 'Summarize' to open new plots for the analysis of the samples selected. From these plots you can also edit the samples by clicking on the edit option from the dictionary variable. 

<img src="images/group-menu.png" width="400">

If **Survival Analysis** is selected a survival plot for the group menu would open on top of the scatter plot.

<img src="images/survival-group.png" width="500">

If **Summarize** by age group:

<img src="images/summary-group.png" width="800">


To the right, you can see the legend, displaying the categories found for the dictionary terms, with their corresponding colors or shapes. You can edit the colors, and show or hide categories, interacting with this legend.

<img src="images/legend-options.png" width="800">

When using numeric terms to color the samples, continuous mode can be set on the term, in which case a color gradient is used to color the samples. 

<img src="images/continuous-numeric.png" width="700">

Sample dots can also be scaled using a numeric term, either in ascending or desdending mode. The minimum and maximun size of the dots can be set, either from the legend or from the burguer menu. 

<img src="images/scatter-scale-dots.png" width="700">



