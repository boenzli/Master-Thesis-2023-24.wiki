 ## Dynamic analysis initial state
The dynamic analysis is a non-linear response history analysis featuring the macro element as proposed in Vanin F, Penna A, Beyer K (2019) "A three-dimensional macro-element for modelling of the in-plane and out-of-plane response of masonry walls"([Link to paper](https://onlinelibrary.wiley.com/doi/full/10.1002/eqe.3277#:~:text=The%20proposed%20three%2Dnode%2C%20three,a%20coupled%20shear%2Fflexural%20response.)). The used software is an open source called OpenSees that is run through a Matlab algorithm that also performs the post-processing of the analysis results. More information about the functioning of the software can be found on the [GitHub repository](https://github.com/eesd-epfl/OpenSees/wiki) EESD lab at EPFL. There are also instructions about installing the software and the necessary packages on the computer.

The code and the necessary files can be found in the folder ["OpenSeesModel_initial_state"](https://github.com/boenzli/Master-Thesis-2023-24/tree/main/OpenSeesModel_initial_state) and the most important content is explained here:
* **Folder "inputFiles"**: This is where the model is defined. To change from uni-directional to bi-directional acceleration, the dynamic_template file needs to be changed.
* **Folder "Tremuri_import_and_plot_functions"**: This is a set of functions written by Dr. Igor Tomic to pre and post-process the analysis.
* **"damping"** is a function calculating the Rayleigh damping coefficients (written by Dr. Igor Tomic).
* **"MAIN_1_importModel"**: This is a Matlab script written by Dr. Igor Tomic to visualize the model based on its Tremuri file and write the files necessary for the 3D representation of the model. (This does not need to be executed.)
* **"MAIN_2_writeAnalyses"**: This is the Matlab script written by Dr. Igor Tomic to create the equivalent OpenSees model files from the Tremuri files. These files need to be treated manually further to get the complete model (how the model is established is explained [here](https://github.com/boenzli/Master-Thesis-2023-24/wiki/Modelling-assumptions)). Therefore, this code **should not be executed** as it would change the files in the folder "inputFiles".
* **"MAIN_3_Analysis_and_Postprocessing"**: This script runs the model and saves the results in a format that can then be retrieved to plot the graphs. The analysis for one ground motion should take around 30 minutes. The scrip also contains instructions on what to change for different analyses.
* **"MAIN_4_Plotting"**: This script plots the results of an analysis and stores them in the corresponding folder. Instructions within the script explain how to manipulate it to apply it to different results.
* **"MAIN_5_ModelProperties"**: Defines subgroups of elements and nodes and stores them in "modelParameters" to use in the plotting script.
* **"modelTremuri" & "modelOpensees"**: These files contain information necessary for the 3D representation of the building and the results.
* **"montenegro_ew" & "montenegro_ns"**: These are the ground acceleration records of the Montenegro 1979 earthquake recorded at the Albatros station. They are used as the input ground motion for the dynamic analysis. The original data can be found [here](https://esm-db.eu/#/homehttps://esm-db.eu/#/station/EU/ULA).
* **"parish_house_3"**: This is the Tremuri model.
* **"Parish_house_3_batch"**: This is the batch file that points to the necessary Tcl files for the analysis.


**Important note**: Once all the code is downloaded and the software is installed, the links within the code and the inputFiles need to be changed to point to the right files on your directory.



