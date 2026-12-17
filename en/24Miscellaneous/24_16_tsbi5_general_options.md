<link rel="stylesheet" href="../style.css">

# tsbi5 general options

<div id="gray_background">

**Note**: Standard values should <span id="red_text">**only**</span> be changed with great care! When the "OK" button is pressed, the actual values are changed and will be used in the simulations until they are changed again.</div>

<br>
Reset

*   By pressing the Reset-button, data on the actual tab returns to those standard values that are coded into the program.

<figure id="center_img">
<img src="./assets/stdvalues1.gif" alt="The tab General under tsbi5 options.">
<figcaption>The tab General under tsbi5 options.</figcaption>
</figure>

<br>
Initial Construction Properties:

*   *Temp*: The temperature of the layers in the constructions at the start of the simulation.

*   *Moisture*: The moisture content of the layers in the constructions at the start of the simulation.  

<br>
Stabilization before simulation

*   *Max Iterations*: Indicates the maximum number of iterations/days to carry out in advance of the real (saved results) simulation. The simulation starts when the stabilization criteria for the temperature or the maximum number of initial iterations has been reached.

<br>
Time Step Results

*   *Save Time Step Results*: When the box is ticked, the results for every time step are saved in the file *&lt;model&gt;_steps.txt* in the same folder as the model. The ordinary result log with hourly values is not changed.

*   *Parameter List*: Selects which parameters are included in the file. The list contains the parameter lists of the model and, at the top, *(All results)*. With *(All results)*, or if none of the parameters of the list are in the result log, all parameters of the result log are included. The groups in the result log are selected under *Save in Log* on the [*Options* tab](../13tsbi5_thermal_simulation/13_02_tsbi5_options.md).

The file *&lt;model&gt;_steps.txt* is a tab-separated text file with one row per time step:

*   The first columns are *Year*, *Month*, *Day*, *Hour* and *Step* (the number of the time step within the hour). They are followed by one column per parameter, with the name, object and unit of the parameter in the header.

*   The decimal separator is a point, and the values are in the same units as on the [*Tables* tab](../13tsbi5_thermal_simulation/13_09_tsbi5_Tables.md).

*   Parameters that are only calculated at the end of the hour have an empty field.

*   For parameters that are means or sums over the hour in the result log, the mean of the time steps of the hour equals the hourly value. For instantaneous values, the value in the last time step of the hour equals the hourly value.

<br>
Diffuse Solar Radiation Transmittance

*   The *Fraction* field was removed from the tab in version 8.26.11.25. The distribution of diffuse solar radiation through internal windows depends only on the model.