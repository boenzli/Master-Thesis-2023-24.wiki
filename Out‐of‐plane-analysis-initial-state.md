## Out-of-plane analysis initial state
The assessment of the out-of-plane (OOP) behaviour of four specific OOP mechanisms in the initial, undamaged state of the building was performed using JupyterNotebooks which can be found in the folder called ["OOPCalculations_initial"](https://github.com/boenzli/Master-Thesis-2023-24/tree/main/OOPCalculations_inital). To run the code, the whole folder needs to be downloaded, then the notebooks can be opened and executed using for example the Anaconda navigator.

Four mechanisms have been analysed:
* F-mechanism of the west facade including a thrust coming from the inside vault
* F-mechanism of the east facade including a thrust coming from the inside vault
* G-mechanism of the west facade with a trapezoidal shape
* G-mechanism of the east facade with a trapezoidal shape

The corresponding Jupyter Notebooks are:
* F-mechanism west facade: "OOPFailure_F_withThrust_PHWest.ipynb"
* F-mechanism east facade: "OOPFailure_F2_withThrust_PHEast.ipynb"
* G-mechanism west facade: "OOPFailure_G_trapezoidal_PHWest.ipynb"
* G-mechanism east facade: "OOPFailure_G_trapezoidal_PHEast.ipynb"

### F-mechanisms
The F-mechanism is illustrated in the following figures. It is a wall falling out of plane about three rotational axes: the base axis, the top axis and the centre axis assumed to be where the vault is supported. The mechanisms of the east and the west facades differ mainly in the point of application of the thrust. In the west mechanism, the vault is supported at the same height where the wall changes thickness, whereas the east vault is supported at a lower level, breaking the wall with the higher thickness.
![Mec_F_2](https://github.com/boenzli/Master-Thesis-2023-24/assets/115364874/7fb79a54-8e56-46e7-90f4-6b962f75a7fb)
![Mec_F_3](https://github.com/boenzli/Master-Thesis-2023-24/assets/115364874/9ae4ca4a-97aa-4975-b04a-6759f3687d25)
![Mec_4_2](https://github.com/boenzli/Master-Thesis-2023-24/assets/115364874/92b521f7-51b2-4e95-b2ba-d81bc7685e79)
![Mec_4_3](https://github.com/boenzli/Master-Thesis-2023-24/assets/115364874/9fc535c1-318f-42b4-a6ac-b6cfb45d9849)

### G-mechanisms
The F-mechanism is illustrated in the following figures. It is a wall falling out of plane in three blocks about three rotational axes: two diagonal axes and a base horizontal axis of the centre block. The two sides mainly differ in the loads applied to the top of the wall. Since the slab supported by the east wall has a bigger span, the load is higher.
![Mec_G_4](https://github.com/boenzli/Master-Thesis-2023-24/assets/115364874/1438fd5d-b92f-44c2-a021-97ff584b9a7a)
![Mec_G_5](https://github.com/boenzli/Master-Thesis-2023-24/assets/115364874/33f23366-863e-4bf5-8403-22eb2355861d)
