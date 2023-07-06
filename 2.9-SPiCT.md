[SPiCT](https://github.com/DTUAqua/spict) is an open-source modelling software entitled '(Stochastic surplus production model in continuous time' (SPiCT). Pedersen and Berg (2017) presented a stochastic surplus production model in continuous time (SPiCT), which incorporates dynamics in both biomass and fisheries and observation error of both catches and biomass indices, and based on the generalized surplus production model, known as the Pella-Tomlinson (1969) generalized surplus production model. The model has a general state-space form that can contain process and observation-error as well as state-space models that assume error-free catches. This model also can consider seasonal patterns in fisheries dynamics and allows setting priors on the parameters. Model equations are well described in Pedersen and Berg (2017) and Cousido‑Rocha et al. (2022). 

Benefits of the continuous-time state-space model formulation include the ability to provide estimates of exploitable biomass and fishing mortality at any point in time from data sampled at arbitrary and possibly irregular intervals (Coelho et al., 2019). It is modified to include stochastic process noise terms. SPiCT models thus requires catch and abundance indices. 



***

**Current Entry** May 2023

**First Entry** May 2023

**First ICCAT Reference** [SCRS/2023/090](https://www.iccat.int/Documents/CVSP/CV080_2023/n_6/CV08006080.pdf)


**Catalogue Committee**

Proposer: ICCAT Shark Species Group	 

Seconder:

Reviewers: the Working Group on Stock Assessment Methods

ICCAT Secretariat: A.Kimoto, M.Ortiz, and N.G.Taylor

***

### SOFTWARE
spict R package `library(spict)` is available: <br>

`library(remotes)` <br>
`install_github("DTUAqua/spict/spict")` <br>
`library(spict)` <br>

[SPiCT](https://github.com/DTUAqua/spict/blob/master/spict/vignettes/spict_handbook.R) contains source codes, documentation, and [tutorial vignette](https://github.com/DTUAqua/spict/raw/master/spict/inst/doc/spict_handbook.pdf)

The package can be also downloaded [here](https://ices-tools-prod.r-universe.dev/spict)

### USER'S GUIDE

[Handbook for the SPiCT](https://github.com/DTUAqua/spict/raw/master/spict/inst/doc/spict_handbook.pdf)

#### Contact details

Martin W. Pedersen, Alexandros Kokkalis, Tobias K. Mildenberger, Casper W. Berg

#### License

The underlying model used in the package is described in a published [paper](http://onlinelibrary.wiley.com/doi/10.1111/faf.12174/full). A preprint of the paper is included in the package in the [inst](https://github.com/DTUAqua/spict/tree/master/spict/inst) folder and can be downloaded [here](https://github.com/DTUAqua/spict/raw/master/spict/inst/spict.pdf). To get citation information write citation(spict) in the command line.

#### Diagnostics

#### History of method and peer review

#### Validation by programmer

#### Tests by others


## References
Pedersen, M.W. and C. W. Berg. 2017. A stochastic surplus production model in continuous time. Fish and Fisheries, 18: 226-243. url:https://onlinelibrary.wiley.com/doi/abs/10.1111/faf.12174, doi:10.1111/faf.12174.

