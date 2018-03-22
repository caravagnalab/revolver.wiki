To implement REVOLVER we used different types of S3 objects. These brief descriptions might help you if you want to modify, improve or debug our current implementation.

* class `rev_phylo`: every tree (phylogenetic tree or mutation tree) belongs to this class. Every such object stores the tree structure, a copy of the data specific to this patient (this might not have been a perfect design choice, if you have really large input dataframes), the information transfer and the score of the tree. An object of this class has the following methods:
  - ``print.rev_phylo``: prints to console the tree in a [70s layout](https://github.com/caravagn/revolver/wiki/4.-Screenshots), plus other information (annotation, score etc.);
  - ``summary.rev_phylo``: it first uses ``print.rev_cohort``, and then reports also some statistics computed by ``stat_phylo``;
  - ``plot.rev_phylo``: it [plots the tree](https://github.com/caravagn/revolver/wiki/3.-Plots), optionally with some stats.





* class `rev_cohort`: it represents an "empty" cohort, that is created from a dataframe in REVOLVER's [input format](https://github.com/caravagn/revolver/wiki/2.-Input-Format). An object of this class has the following methods:
  - ``print.rev_cohort``: prints to console the name of the cohort, and some basic reports (number of patients, drivers etc.);
  - ``summary.rev_cohort``: just like ``print.rev_cohort``;
  - p

* class `rev_cohort`: it represents an "empty" cohort, that is created from a dataframe in REVOLVER's [input format](https://github.com/caravagn/revolver/wiki/2.-Input-Format);
