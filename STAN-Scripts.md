# STAN Modeling Scripts

## conc_resp_v3a_do_stan_fit.R

R script to run modeling. Requires chemicals .DAT file, STAN files. Outputs pdf and csv files for each cardiotox parameter. Output pdf files contain information regarding model fit, dose response, parameter distribution. CSV files contain modeling data

## conc_resp_v3a_up.stan

STAN script containing model parameters to be incorporated into R when modeling R script is run. Specifically, this file provides a Bayesian fit to input data assuming a positive (upwards) dose-response

## conc_resp_v3a_dn.stan

STAN script containing model parameters to be incorporated into R when modeling R script is run. Specifically, this file provides a Bayesian fit to input data assuming a negative (downwards) dose-response

## Chemicals.dat

.dat file containing compound name and number for use in conjunction with modeling script. Similarly, Chemicals_1434.dat contains this information but specifically for the standard downer where some values were changed. 