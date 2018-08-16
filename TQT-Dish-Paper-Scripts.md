# Note
See README-QTIVIVE for information on how to properly run scripts. Scripts must be run before Markdown files can be run

# Scripts
MakeInVitrodataprediction.R ; 
MakeInVitrodatapredictionSmall.R ; 
MakeInVivoInVitrodata-ExperimentalFreeFrac.R ; 
MakeInVivoInVitrodata-ExperimentalFreeFrac.samples.R ; 
MakeInVivoInVitrodata-LiteratureFreeFrac.R ; 
MakeInVivoPred-ExperimentalFreeFrac ; 
MakeInVivoPred-LiteratureFreeFrac ; 
PlotInVivo-ExperimentalFreeFrac ; 
PlotInVivo-LiteratureFreeFrac ; 
ProbGEQ10ms

# Markdown Files
## In vitro Dose-Response Results_v4_ExperimentalFreeFrac
Outputs in vitro prediction plots, in vivo, in vitro comparison plots, % change at CMax plots, EC plots, calculates error estimates, compares sensitivity across donors. These plots utilize the experimentally determined Free Fraction of each chemical. 

## In vitro Dose-Response Results_v4_LiteratureFreeFrac
This markdown file outputs the same plots as the ExperimentalFreeFrac RMD (above) with the main difference being its utilization of literature Free Fraction values as opposed to experimentally determined ones.

## In Vitro Obs Pred_V2
Outputs concentration response plots for each individual for each chemical in 6X5 grid as well as Observed vs Predicted scatter plots for each chemical in a 4X4 grid. In these scatter plots, each individual is color coded. 

## PlotTraces
Plots calcium flux traces

# Support Files
Cell.lines.csv ; IVIVEChems.csv ; QTposnegparameters-Experimental.csv, QTposnegparameters-Literature.csv, InVivoPred.neg.csv, InvivoPred.pos.csv