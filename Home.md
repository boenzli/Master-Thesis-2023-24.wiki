## Evaluation and retrofit of the St. Lawrence Parish House in Petrinja that was damaged during the 2020 earthquakes in Croatia
### Master Thesis 2023/2024
Author: Aline F Bönzli

Supervisors: Prof. Dr. Katrin Beyer and Dr. Igor Tomic

Welcome to the GitHub repository of my Master's Thesis about the seismic evaluation and retrofit of the Parish House of St. Lawrence Church in Petrinja, Croatia. This historic building has been heavily damaged during the 2020 earthquakes of Petrinja. Now, the goal is to assess the building and compare the modelled behaviour to the real one during the earthquake and to design the retrofitting measures to reinforce the structure against future earthquakes.

This GitHub is my space to store all code-based material produced and used during the assessment of the structure. To assess the structure, the following methods have been used:
* [Out-of-plane assessment](https://github.com/boenzli/Master-Thesis-2023-24/wiki/Out%E2%80%90of%E2%80%90plane-analysis-initial-state#out-of-plane-analysis-initial-state) in the initial, undamaged state of the building, using Jupyter Notebooks whose algorithm calculates the pushover curve of a given mechanism and applies an N2 method to verify the resistance of the structure.
* [Pushover curve](https://github.com/boenzli/Master-Thesis-2023-24/wiki/Pushover-curve) for the in-plane behaviour of the structure that was used to determine the limit displacement of the roof nodes of the model. (soon available)
* Non-linear response history analysis using an equivalent frame model that features the macro elements proposed in Vanin F, Penna A, Beyer K (2019) "A three-dimensional macro-element for modelling of the in-plane and out-of-plane response of masonry walls". The used software is an open source called OpenSees that is run through a Matlab algorithm that also performs the post-processing of the analysis results. More information about the functioning of the software can be found on the corresponding [GitHub repository](https://github.com/eesd-epfl/OpenSees/wiki).(soon available)
