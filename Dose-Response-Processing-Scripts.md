# Dose_Response_Functions.R
R file containing functions used in the dose response processing. 

# Dose_Response_vitro_vivo_*.R
Scripts that outputs a plot with the in vitro and in vivo dose response for an individual chemical. There is a different script depending on the directionality of the data (pos_v2 and neg) and if there is two models used to model the data in vivo that need to be accounted for (two_model). The red line on the plot reflects the in vitro population data median, while the blue line is the in vivo data. The dotted red line represents the 95% confidence interval of the population data. The dotted black lines represent the 95% confidence interval that accounts for the entire population by simulating 100 individuals. Any in vitro data to the left of the vertical grey line represents data that is purely modeled, there is no dose response data for any dose past this level. 

# Observed_vs_Predicted_Response_All_Chems_CO_v2.R
Script that outputs a plot of the observed values (x-axis) as compared to the model predicted values (y-axis). This size and the coloration of each point is reflective of a specific individual and a specific chemical. The solid grey line represents the "y=x" line while the dotted lines are reflective of a 0.5X change. 

# Observed_vs_Predicted_CMax_v2 (rescaled).R
Script that outputs an observed vs predicted plot for the CMax in vitro and in vivo as well as the y=x line and 0.5X error. Each point represents a chemical. The points also all feature error bars to take into account all individuals tested for that compound. 

# Observed_vs_Predicted_EC10.R
Script that outputs an observed vs predicted plot for the EC10,EC05,and EC01 in vitro and in vivo as well as the y=x line and 0.5X error. Each point represents a chemical. The points also all feature error bars to take into account all individuals tested for that compound. 

# dose_response_invitro_fold_fraction
Script that plots the in vitro data against the model predictions. Each blue point represents an individual's response at a given dose. The red line on the plot reflects the in vitro population data median and the dotted red line represents the 95% confidence interval of the population data. The dotted black lines represent the 95% confidence interval that accounts for the entire population by simulating 100 individuals. 


