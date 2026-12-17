<link rel="stylesheet" href="../style.css">

# tsbi5 - Parameters


The *Parameters* tab contains lists of the [parameters that have been saved on an hourly basis during the simulation](13_11_Parameters_in_the_result_log.md) for subsequent analysis.




<div id="gray_background">
Values saved in the result log represent snapshots of the calculated conditions at the end of the last time step in each hour unless anything else is given for the individual parameter.
</div>

<br>

<figure id="center_img">
<img src="./assets/tsbi5Parametres.GIF" alt="The Parameters tab contains a list of saved parameters that can be displayed on an hourly basis.">
<figcaption>The Parameters tab contains a list of saved parameters that can be displayed on an hourly basis.</figcaption>
</figure>


The drop-down list box at the top left of the tab is used to select different groups of parameters, which are displayed in the list immediately below. Here the individual parameters can be checked in the box next to them. This will bring the selected parameters up in the list on the right. Parameter lists can be saved under a name. The drop-down list box at the top right of the tab contains the existing parameter lists, and a new list can be created by clicking the *New* button.

There is no limitation on the number of parameters in a parameter list - however it is recommended that the number is kept low as the graphs will be difficult to read with too many parameters. The parameter list is saved when one changes to another tab in *tsbi5*. If one changes directly to *SimView* or *XSun*, the parameter list is not saved.

The button *Open New Model* gives the opportunity of selecting results from other models to be shown in the same table or graphic representation. The foreign models **must** be located in the same folder as the current model. It is possible to distinguish between the different model parameters by the preceding *model_name@* at each parameter (see the parameter list at the left in the figure above).



<div id="gray_background">
<em>In some cases BSim shows the error message "The selected file must be located in the folder 'x:\xxxxxxxxxxx' like the current log". BSim thinks that the two result files are located in different folders and can thus <u>not</u> be compared. The phenomenon occurs on some types of local networks. It is possible to work around the problem by ensuring that all folders in the actual path are named with no more than 8 characters and contain no spaces or special characters.
If the model name is too long, it is not possible to compare results from different models at the Tables tab.</em>
</div>


Result files from simulations with [SimPV](../16SimPV/16_01_SimPV.md) can be analyzed using the normal result analysis functions. These result files are named as *model name#pv*. Results occur as two parameters (*qPvGross* and *qPvNet*) at all constructions with solar cells. There <u>must</u> thus be a check-mark next to *Constructions* at the [*Options*](13_02_tsbi5_options.md) tab to be able to see these parameters.

If a simulation over several years has been performed, results from each year will occur as individual result files. These result files are named after the model followed by a "#yy", where yy are the last two digits of the year. *tsbi5* automatically shows the first year in a series of years. Additional years must be opened as individual result files.

Parameters from other models will be removed automatically when leaving the tab, if parameters from the model do not occur in a parameter list.

The existing parameter list can easily be modified by double-clicking an entry in the list (window at the right of tsbi5). This changes focus to the actual parameter in the global parameter list (window to the left in tsbi5) and the tick-mark can be removed manually.

If results from *Construction* are chosen to be saved on the [*Options* tab](13_02_tsbi5_options.md), a group with these data will occur in the results log. The results contain calculated temperatures from the surfaces and in all nodes in the constructions. This means that the parameters T1, T2, T3 etc. indicate the node temperature counting from face 1 of a construction. The surface temperatures are denoted SurfTmp1 and SurfTmp2 for surface 1 (normally inside) and surface 2 (normally outside). Data for the relative humidity in the constructions will <u>only</u> occur if a database with moisture information on the building materials has been used. The heat and moisture flux through the surfaces are given as *HeatFlux1*/*HeatFlux2* and *MoistureFlux1*/*MoistureFlux2*, see [Parameters in the result log](13_11_Parameters_in_the_result_log.md).

Below the parameter list three buttons are located: *New, Delete and Copy*. The buttons are used for creating a new, empty parameter list, deleting the current list and making a copy of the current list.

See also:

*   [Tab Options](13_02_tsbi5_options.md)
*   [Tab Moisture](../24Miscellaneous/24_60_tsbi5_moisture.md)
*   [Tab Simulation](13_04_tsbi5_simulation.md)
*   [Tab HeatBalance](13_07_tsbi5_HeatBalance.md)
*   [Tab Tables](13_09_tsbi5_Tables.md)

