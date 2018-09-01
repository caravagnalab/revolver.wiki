
<p align="center">
<a href="https://imgbb.com/"><img src="https://image.ibb.co/m2LenJ/logo.png" alt="logo" border="0" width="20%" height="20%"></a>
</p>

REVOLVER is a tool for [Transfer Learning](https://en.wikipedia.org/wiki/Transfer_learning) (TL)  in Cancer Evolution. 

TL is  a relatively new declination of Machine Learning in which we share information across learning tasks and domains to increase our performance. TL  is an umbrella term for several paradigms; in REVOLVER what we do is actually [Multi-task Learning](https://en.wikipedia.org/wiki/Multi-task_learning).

REVOLVER correlates the task of selecting _n_ **trees** from  _n_ patients for which  sequencing data from one or more  samples is available. The method, its mathematical ground and the pseudocode of the algorithm are described in the main paper. 

* G. Caravagna, Y. Giarratano, D. Ramazzoti, I. Tomlinson, T.A. Graham, G. Sanguinetti, A. Sottoriva. Detecting repeated cancer evolution in human tumours from multi-region sequencing data. Nature Methods 15, 707–714 (2018).

If you are interested in general introduction to TL, you might start from a classic: 
* Pan SJ & Yang Q (2010). _A survey on transfer learning_. IEEE Trans Know Data Eng, 22(10), 1345–1359.

***
**Current version:** released ~June 2018, codename _"Haggis and tatties"_

**Author:** [Giulio Caravagna](https://sites.google.com/site/giuliocaravagna/) [[@gcaravagna](https://twitter.com/gcaravagna)], _Institute of Cancer Research, UK_.

_For any query about the tool, contact [giulio.caravagna@icr.ac.uk](mailto:giulio.caravagna@icr.ac.uk); for requests of support open an issue here on Github_
***

## Installation


```R
# Required external packages available on CRAN
install.packages(
   c("cluster", "crayon", "dendextend", "dynamicTreeCut", 
     "doParallel", "foreach", "igraph", "parallel"),   
   dependencies = TRUE)

# Required external packages available on GitHub, plus REVOLVER
install.packages("devtools")
devtools::install_github("caravagn/pio")
devtools::install_github("caravagn/revolver")
```
***

