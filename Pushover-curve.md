## Pushover curve
According to the methodology proposed by EN 1998-1-1 and EN1998-3 a pushover curve is required to calculate the limit displacements of the building in each direction of solicitation. To do so, a simplified approach is applied as shown in the book "Evaluation parasismique des constructions existantes" by Lestuzzi and Badoux ([Link to the book](https://www.epflpress.org/produit/611/9782880749903/evaluation-parasismique-des-constructions-existantes)). In this approach, the pushover curve is calculated assuming rigid slabs that distribute the horizontal load between the piers and neglecting any P-$\delta$ effect. Furthermore, in this specific case, all eccentricity of the force to the centre of stiffness is neglected and a linear distribution of the drift on the total height of the piers is assumed, even in the plastic state.
The calculations can be found in the folder with the name ["PushoverCurve"](https://github.com/boenzli/Master-Thesis-2023-24/tree/main/PushoverCurve).

### Methodology
First, the resistance to horizontal forces of each pier needs to be defined. For flexural failure, this can be calculated as:

![Flexure_resist](https://github.com/boenzli/Master-Thesis-2023-24/assets/115364874/aae7c6c7-4370-4574-9545-02f05ab0fbe4)

and for shear failure, the resistance is of:

![Shear_resist](https://github.com/boenzli/Master-Thesis-2023-24/assets/115364874/13937f69-aade-4a54-b4ab-9f670e8646a9)

with:
![Shear_resist_2](https://github.com/boenzli/Master-Thesis-2023-24/assets/115364874/689d77d6-5418-4937-9eb4-ba5b1ba1458c)

The different variables are explained in the report that can also be found on this repository.
Then the drift at yielding is calculated as:

![Yield_drift](https://github.com/boenzli/Master-Thesis-2023-24/assets/115364874/4cfbf006-97fe-412b-88d5-04c1e57876e9) 

and for the classification it can be determined as:

![Drifts](https://github.com/boenzli/Master-Thesis-2023-24/assets/115364874/efb73a04-5d14-4a62-b839-dbbe61ee8b46)

Then the pushover curve for each pier can be added up to get the curve of all the walls in each direction.



