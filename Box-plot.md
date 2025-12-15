Similar to the violin plot, the box plot (aka whisker plot) displays the distribution of at least one continuous variable. The box plot appears as a tab in the summary plot chart type. Users may either plot one or two continuous variables.  

## How this Plot Works
The whiskers are calculated as Q1 - (1.5 * IQR) and Q3 - (1.5 * IQR), respectively. 

If there are less than five samples in the bin or category, the data is displayed as outliers with no box plot. 

## How to Launch
From the 'Charts' tab of the portal UI, click on the button labeled `Data Variables`. Choose a term from the pop-up menu to launch the plot. The bar chart will appear first. From the burger menu in the upper left corner, add an overlay term next to `Overlay`, and click on the `Boxplot` tab. Note, one of the terms select must be a continuous variable to display the box plot. 

## Interactive Features

### _Controls_
Users may access the controls by clicking on the burger menu to the upper left hand side of the plot. 

#### Overlay
Like the other summary plots, users may select a variable to overlay the box plot. The overlay term maybe a continuous term or non-continuous variable if the first variable is a continuous variable. 

#### Order by
Users may choose to order the box plots by the default settings (e.g. number of samples or groups, alphabetical order, etc.) or by median values. 

#### Scale
Choose between showing the values on a linear or log scale. 

#### Orientation
Like the other summary plots, the box plot may display either horizontally or rotate into a vertical position. 
 
#### Length
Users may increase the length (i.e. width when horizontal or height when vertical) of the overall box plot in pixels. 

#### Plot height and padding
Both the plot height and padding are in pixels. Changing either one changes the individual box plots. The padding refers to the space between the box plots. 

#### Display
The default display draws the box plot(s) in the predefined term color on a white background. For users with other visual needs, there are two other options available: 
* 'Filled' displays the box plots with black lines and the box in the predefined term color. 
* 'Dark mode' adds a black background, changes all text to white, and slightly brightens the predefined color for a higher contrast. This is particularly useful when the default plot colors are very light. 

Users may change the color by clicking on the box plot label. See more below. 

#### Show association table
When an overlay term is applied, by default the results of a wilcoxon test are shown to the left of the plot. Unchecking the box hides the table.

### _Label menu_
Users may interact with the data or individual box plot by clicking on the box plot label. In that menu, options may be available to add a group shown in the Groups tab, a filter shown in the Filter tab, hide the box plot, list the samples, or use the color picker to change the color. 

