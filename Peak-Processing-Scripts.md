# Peak_Processing_V3_New.R

Script that utilizes calcium flux input files (.seq1), a plate design (platedesign1.dat), and a list of chemicals used (chemicals.dat) to calculate cardiotoxic parameter data (Peak Amplitude, BPM, decay-rise ratio, etc.) for each 100sec of the calcium flux data. Also identifies presence of a notch in data (indicating sufficient QT prolongation, perturbation of decay-rise ratio). Outputs csv file.

# Peak_Processing_Traces_Indiv.R

Script that outputs the calcium flux trace for each well of input from calcium flux data. Files are in the form of .pngs are are outputted on an individual basis

# Peak_Processing_Traces_Subset.R
Script that outputs the calcium flux trace for each well of input from calcium flux data. Subset command inputted in allows for only wells fitting specific criteria to be outputted.  Files are in the form of .pngs are are outputted on an individual basis

# Support Files
ChiuPeakProcessingAlgorithm.R, ChiuPeakProcessingUtilitiesNew.R, and tcpl_fit_functions.R are files containing functions required by the master peak processing script to run. chemicals.dat and PlateDesign1.dat also need to correspond to the experiment parameters used in the inputted seq1 file(s).



