# GDINA R package wiki!




##Workshops

* **NCME training session on April 26, 2017 (Welcome to attend!)**
* Workshop at the Brazil Congress of Item Response Theory November 30-December 1, 2016 ([Link](http://abave.com.br/vconbratri/programa/))
* Pre-conference short course in the Fourth Conference on the Statistical Methods in Psychometrics from August 30 to September 1, 2016 at Columbia University ([Link](https://sites.google.com/site/2016psychometrics/))

##Examples

```{r }
library(GDINA)
N <- 500
Q <- sim30GDINA$simQ
J <- nrow(Q)
gs <- data.frame(guess=rep(0.1,J),slip=rep(0.1,J))

# Simulated DINA model; to simulate G-DINA model
# and other CDMs, change model argument accordingly

sim <- simGDINA(N,Q,gs.parm = gs,model = "DINA")
extract(sim,what = "catprob.parm")
```