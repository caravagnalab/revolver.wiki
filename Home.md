
<p align="center">
<a href="https://imgbb.com/"><img src="https://image.ibb.co/m2LenJ/logo.png" alt="logo" border="0" width="20%" height="20%"></a>
</p>

REVOLVER is a tool for [Transfer Learning](https://en.wikipedia.org/wiki/Transfer_learning) (TL)  in Cancer Evolution. 

TL is  a relatively new declination of Machine Learning in which we share information across learning tasks and domains to increase our performance. TL  is an umbrella term for several paradigms; in REVOLVER what we do is actually [Multi-task Learning](https://en.wikipedia.org/wiki/Multi-task_learning).

REVOLVER correlates the task of selecting _n_ **trees** from  _n_ patients for which  sequencing data from one or more  samples is available. The method, its mathematical ground and the pseudocode of the algorithm are described in the main paper. 

* G. Caravagna, Y. Giarratano, D. Ramazzoti, I. Tomlinson, T.A. Graham, G. Sanguinetti, A. Sottoriva. Detecting repeated cancer evolution from multi-region tumor sequencing data. Nature Methods 15, 707–714 (2018).

I am trying to provide fast response to general queries about the tool and the analysis, as well as bug fixing. If you have a question please look at the [open](https://github.com/caravagn/revolver/issues) and [closed](https://github.com/caravagn/revolver/issues?q=is%3Aissue+is%3Aclosed) issues to see if your question has been already addressed.

***
**Current main version:** released ~June 2018, codename _"Haggis and tatties"_ 
**Last modification:** see [RAEDME] (https://github.com/caravagn/revolver/edit/master/README.md) 


**Author:** [Giulio Caravagna](https://sites.google.com/site/giuliocaravagna/) [[@gcaravagna](https://twitter.com/gcaravagna)], _Institute of Cancer Research, UK_.

_For any query about the tool, contact [giulio.caravagna@icr.ac.uk](mailto:giulio.caravagna@icr.ac.uk); for requests of support open an issue here on Github_
***

## Installation


```R

# Required external packages available on CRAN: 
# "cluster", "crayon", "dendextend", "dynamicTreeCut", 
# "doParallel", "foreach", "igraph", "parallel"

# Required external packages available on GitHub: "caravagn/pio"

devtools::install_github("caravagn/revolver")
```
***

