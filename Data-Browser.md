The [Data Browser UI](https://proteinpaint.stjude.org/?appcard=databrowser) is designed to validate data architecture and values for custom cohorts.

# File Formats
The data browser UI accepts user inputs for a data dictionary. The app auto detects either a phenotree or terms table format. 

Data requirements for both formats: 
1. All term_ids must be _unique_.
2. Terms must not appear in different levels of the same parent branch. For example in the phenotree format, term C and term D in this branch

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-129fdb53-7fff-62e4-88ac-4dcf2a0407d6"><div dir="ltr" style="margin-left:87.75pt;" align="left">
Level_1 | Level_2 | Level_3 | Level_4
-- | -- | -- | --
term A | term B | term C | term D

</div></b>
must not appear at different levels in this branch: 

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-b968b2e9-7fff-21af-1b20-27c17b11fa76"><div dir="ltr" style="margin-left:87.75pt;" align="left">
Level_1 | Level_2 | Level_3 | Level_4
-- | -- | -- | --
term A | term C | term D | -

</div></b>

## Phenotree file format
A tab-delimited file with a header line. Each line is a variable. Following are allowed column headers. The header line is case-insensitive.

### Column: Variable
Required. Variable identifiers. Must be unique.

### Column: Type
Required. Define the variable type. Must be one of: integer, float, categorical, survival, condition.

### Column: Level_[##]
Optional. Creates the hierarchy (i.e. tree branches). Order left to right, from highest to lowest, no extraneous columns in between, and with 
the naming convention: Level_[##]. 

### Column: Categories
Optional. Value is stringified JSON object. Specify category labels, show/hide, etc. options for individual terms as a set of key-value pairs in the JSON object. Example: `{"1":{"label":"Yes"}, "0":{"label":"No"}}`

Applies to both categorical and numerical terms. For numerical term, it defines uncomputable categories.

### Column: Unit
Optional. Specify the unit for numeric variables. Only applies to numeric terms.  

Options: 
* Label: STR. Required. Value will be displayed as the label in the charts
* uncomputable: true/false. Optional. True removes from term from chart displays

### Column: Additional attributes
Optional. Value is stringified JSON object. Any properties will be appended to the term object.



Below is a copied example of a phenotree file.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-c82ca25c-7fff-f502-3ba1-02ff806b856f"><div dir="ltr" style="margin-left:-17.25pt;" align="left">
Level_1 | Level_2 | Level_3 | Level_4 | Variable | type | Categories | Unit
-- | -- | -- | -- | -- | -- | -- | --
Genomic Profiling Status | Whole Genome Sequencing | - | - | wgs_sequenced | categorical | {"1":{"label":"Yes"}} | 
Genomic Profiling Status | SNP Array 6.0 | - | - | snp6_genotyped | categorical | {"1":{"label":"Yes"}, "0":{"label":"No"}} | 
Cancer- related Variables | Treatment | Alkylating Agents, mg/m2 | Cyclophosphamide | cyclophosphamide_5 | float | {"0":{"label":"not exposed;"}, "-8888":{"label":"exposed, dose unknown"}, "-9999":{"label":"unknown"} } | 
Cancer- related Variables | Treatment | Alkylating Agents, mg/m2 | Cumulative Alkylating Agents | aaclassic_5 | float | {"0":{"label":"not exposed;"}, "-8888":{"label":"exposed, dose unknown"}, "-9999":{"label":"unknown exposure"} } | 
Genomic Profiling Status | Age (years) at SNP Array 6.0 sample collection | - | - | snp6_sample_age | integer | {"-994":{"label":"N/A:CCSS"}} | years

</div></b>

Only use blanks or ‘-’ for non applicable level columns. No blanks or ‘-’ between levels. 

Don’t:

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-28fb7cc3-7fff-9e0b-0059-5d4867c2fac3"><div dir="ltr" style="margin-left:87.75pt;" align="left">
Level_1 | Level_2 | Level_3
-- | -- | --
term A | term B | --
 -- | -- | term C

</div></b>

The dashes in the second row will throw an error. 

Do:
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-1b99fa51-7fff-3c67-69be-1b45ef4ff2b8"><div dir="ltr" style="margin-left:87.75pt;" align="left">
Level_1 | Level_2 | Level_3
-- | -- | --
term A | term B | -
term A | term B | term C

</div></b>
Both Level_1 and Level_2 columns are complete.

## Terms table
Tab delimited file with the following columns:

### term_id: STR
Required.

### parent_id: STR
Required. Immediate parent ID

### name: STR 
Required. Label for the term

### type: STR
Required.
* non-graphible: applies to parent terms without values
* categorical: string or uncomputable values
* integer 
* float 

### values:  STR
Optional. value labels or the term separated by a semicolon. E.g. 1=Yes; 2=No

Below is an example of a tab delimited data dictionary.

<meta charset="utf-8"><div dir="ltr" style="margin-left:87.75pt;" align="left"><pre><code>
term_id	parent_id	name	type	values
gps	root	Genomic Profiling Status	non graphable	
wgs_sequenced	gps	Whole Genome Sequencing	categorical	1=Yes;
snp6_genotyped	gps	Affymetrix Genome-Wide Human SNP Array 6.0	categorical	1=Yes; 0=No; -994=N/A: CCSS
wgs_curated	gps	Whole Genome Sequencing Curated Variant Calls	categorical	1=Yes; -9999=Pending review
</code></pre></div></b>

Data requirements: 

The parent_id for grandparents at the start of the branch is root. For example, the parent ids for this branch: root, term_1, term_2, and term_3.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-216d91e5-7fff-2fe9-45e1-9e6c24a03137"><div dir="ltr" style="margin-left:87.75pt;" align="left">
term_id | parent_id | name
-- | -- | --
term_1 | root | Term 1
term_2 | term_1 | Term 2
term_3 | term_2 | Term 3
term_4 | term_3 | Term 4

</div></b>

# User Interface

The user interface is available from [the Data Browser card](https://proteinpaint.stjude.org/?appcard=databrowser) on our homepage.
Submitting the dictionary file for a custom cohort displays a new UI with a suite of tools to explore the data. First the dictionary will appear. 

The terms appear in a collapsible list, shown in the example below. The terms with white background are not linked to any data but show terms underneath by clicking on the ‘+’. Think of these terms as headers and subheaders for the collapsible list. 

Terms shown as clickable blue pills are intended to link to data. The example below depicts a collapsible list with blue pills and white, non data linked terms.

<img width="337" alt="Screenshot 2024-06-04 at 10 50 26 AM" src="https://github.com/stjude/proteinpaint/assets/20135430/44c3e612-ee1d-4ac5-970e-120c2e57803a">

**Clicking on a blue pill will show an error. 
