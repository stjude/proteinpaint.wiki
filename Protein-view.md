## Protein view
### `gene=<name>`

Generates view for a gene. Example:
https://proteinpaint.stjude.org/?genome=hg19&gene=ALK&dataset=clinvar 

* Display a gene by given name. Value can be gene symbol or isoform accession, value is case-insensitive
* Requires “genome”
* Optionally, specify built-in datasets using parameter “dataset”:
   * If more than 1, join by comma
   * Dataset must be hosted on the PP server
   * Value is case-insensitive
   * Example to load the “Pediatric” dataset:
      * https://proteinpaint.stjude.org/?genome=hg19&gene=ALK&dataset=pediatric 
   * When using datasets, highlight certain mutations matching with given name
      * Effect: any groups of mutation showing a match with the given name will be shown as expanded. All the rest of groups are folded. 
      * This feature is only intended for point mutation AA change name. The provided name must exactly match with the content in the DB or VCF file
      * Example:
        * https://proteinpaint.stjude.org/?genome=hg19&gene=ALK&dataset=pediatric&hlaachange=G574R,F1174L 
   * All types of custom track parameters can be used as well, as defined in the “block” section below.
