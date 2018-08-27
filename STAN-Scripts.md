# STAN Modeling Scripts

## conc_resp_v4_do_stan_fit.R

The most updated version of the modeling R script. Requires chemicals .DAT file, STAN files. Outputs pdf and csv files for each cardiotox parameter. Output pdf files contain information regarding model fit, dose response, parameter distribution. CSV files contain modeling data. Directories created for each chemical based on chemical name and output files for that corresponding chemical are automatically placed there. 

## conc_resp_v4_up.stan

STAN script containing model parameters to be incorporated into R when modeling R script is run. Specifically, this file provides a Bayesian fit to input data assuming a positive (upwards) dose-response. Additionally, calculates EC05, EC02.5, and EC01 as well as quants and quant ratios for all ECs

## conc_resp_v4_dn.stan

STAN script containing model parameters to be incorporated into R when modeling R script is run. Specifically, this file provides a Bayesian fit to input data assuming a negative (downwards) dose-response. Additionally, calculates EC05, EC02.5, and EC01 as well as quants and quant ratios for all ECs

## Chemicals.dat

.dat file containing compound name and number for use in conjunction with modeling script. Similarly, Chemicals_1434.dat contains this information but specifically for the standard downer where some values were changed. 

## The following scripts are outdated and should not be used

### conc_resp_v3a_do_stan_fit.R

R script to run modeling. Requires chemicals .DAT file, STAN files. Outputs pdf and csv files for each cardiotox parameter. Output pdf files contain information regarding model fit, dose response, parameter distribution. CSV files contain modeling data

### conc_resp_v3a_up.stan

STAN script containing model parameters to be incorporated into R when modeling R script is run. Specifically, this file provides a Bayesian fit to input data assuming a positive (upwards) dose-response

### conc_resp_v3a_dn.stan

STAN script containing model parameters to be incorporated into R when modeling R script is run. Specifically, this file provides a Bayesian fit to input data assuming a negative (downwards) dose-response
