* `anova.awk` - Generates the anova for statistical analysis
  * $7 is Region 3
  * $6 is Region 2
  * && $7!=0 tells it to exclude zero-fixations
  * firstPassIXS_edited is the measure
* `remove_bad_subs.awk` - Prints out the list of subjects that were not bad
  * Needs to work in conjunction with another file containing a list of bad subs

* Probably best to just ask Dan about analysis