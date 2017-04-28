[SAM (State-space assessment model)](https://www.stockassessment.org/login.php) 
***

**Current Entry** 
Version: 0.1.0 (Date: 2017-02-20)

**First Entry**	
Version: 0.1.0 (Date: 2017-02-20)

**First ICCAT Reference** 

**Catalogue Committee**

Proposer: George Tserpes	

Seconder: Abdelouahed Ben Mhamed 

Reviewers:

ICCAT Secretariat: Laurence Kell (ICCAT Secrerariat, Spain)

### PACKAGE

[Download ](l)  
[Author's Web site]()

### USER'S GUIDE

The []() 

### EXAMPLES & TUTORIALS

### SOURCE CODE

### UNIT TESTS

***

### DETAILS

#### Contact details
Anders Nielsen \\
DTU-Aqua\\
an@aqua.dtu.dk

#### Licence

#### Installation needs and operating system
All sources available on github. Runs on all common platforms (Linux, Mac, windows)

#### Description of programs
#### Language
R, C++, via the R-package TMB. 

#### Compiler needs/stand alone
Depends on the TMB R-package, but all tools are free and open source. 

#### Description
To fit the state-space assessment model to data and make it easy to produce common outputs from the model.

The basic state-space assessment model (SAM) is described in Nielsen \& Berg (2014). The model has been continuously developed and adapted for different stocks (e.g.~to include tagging data and biomass indices). The current implementation (https://github.com/fishfollower/SAM) is now an R-package based on Template Model Builder (TMB) (Kristensen et al. 2016).

#### Data requirements

#### Program outputs


#### Diagnostics


#### History of method and peer review

#### Validation by programmer

#### Tests by others
#### Required input

The model use catches at age $C_{a,y}$ and age-specific indices scientific surveys $(I^{(s)}_{a,y})$. In addition to the observations on catches and surveys a set of biological parameters are needed, which  are: Mean weight in stock $W^{(s)}_{a,y}$, mean weight in catch $W^{(c)}_{a,y}$, proportion mature $P_{a,y}$, and an estimate of natural mortality $M_{a,y}$.      

#### Program outputs

The SAM package produce tables and figures of all standard assessment output (N, F, SSB, TSB, agerage F, and forecasts). 

#### Diagnostics

The residual calculation procedure in state-space assessment models can be difficult, but is extremely important when evaluating the assumed covariance structure. The standard practice of calculating the residuals (as `observed' minus `predicted' divided by an estimate of the standard deviation) is strictly only valid for models with purely independent observations. It is not valid for state-space models, where an underlying unobserved process is introducing a correlation structure in the (marginal) distribution of the observations. It is also not valid if the observations are directly assumed to be correlated (e.g. multivariate normal, or multinomial for age compositions). The problem is that the resulting residuals will not become independent. 

To get independent residuals the so-called `one-observation-ahead' residuals are computed. The residual for the $n$'th observation is computed by using the first $n-1$ observations to predict the $n$'th. Details can be found in Thygesen et. al. (2017).   

Also standard diagnosis like leave-fleet-out and retrospective runs are produced.  

#### Other features

Many convenient features for additional plotting, Jitter analysis (for validating convergence), and build-in simulation from model function. 

#### History of method peer review

The SAM model has been validated by the ICES method working group. It is used as primary assessment model for more than 25 ICES stocks, and as such validated by each expert working group. The model participated and was simulation tested by the big model comparison initiative in Boston in 2012. The paper about the model is peer reviewed.   

#### Steps taken by programmer for validation

Simulation studies are built into the model, so routinely used to validate. The Laplace approximation is validated by parallel implementations as Unscented Kalman Filter and via MCMC.  

#### Tests conducted by others

Validation by comparing to other standard models (XSA, ADAPT, SCAA) done in ICES expert groups and in method groups. 

# NOTES 

## ICCAT

## AUTHOR
Anders Nielsen

### Contact details
DTU-Aqua
an@aqua.dtu.dk



## References
Albertsen, C.M., A. Nielsen, U.H. Thygesen 2016. Choosing the observational likelihood in state-space stock assessment models. Canadian Journal of Fisheries and Aquatic Sciences.

Berg, C.W., A. Nielsen 2016. Accounting for correlated observations in an age-based state-space stock assessment model. ICES Journal of Marine Science: Journal du Conseil 73 (7), 1788-1797

Berg C. W., A. Nielsen, K. Kristensen 2014. Evaluation of alternative age-based methods for estimating relative abundance from survey data in relation to assessment models. Fisheries Research , 151: 91-99.

Kristensen, K, A. Nielsen, C.W. Berg, H.J. Skaug, B. Bell. 2016. TMB: Automatic differentiation and laplace approximation. Journal of Statistical Software 70 (5), 1-21

Nielsen, A. and C.W. Berg 2014. Estimation of time-varying selectivity in stock assessments using state-space models. Fisheries Research 158, 96-101

Thygesen, U.H., C.M. Albertsen, C.W. Berg, K. Kristensen, and A. Nielsen 2017. Validation of state space models fitted as mixed effects models. (Accepted. EES). 



