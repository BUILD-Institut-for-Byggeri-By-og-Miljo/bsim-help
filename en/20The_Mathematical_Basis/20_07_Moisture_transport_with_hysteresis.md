<link rel="stylesheet" href="../style.css">

# Moisture Transport with Hysteresis

<div style="text-align:center">

Carsten Rode  <br>
Institute for Buildings and Energy (BYGDTU)  <br>
Technical University of Denmark <br>
<a href="https://construct.dtu.dk/">BYG DTU</a><br> 
July 2001 
</div>

In the sorption diagram the differential change of moisture content per change of relative humidity is the specific moisture capacity:

 $$ \xi = \frac{\partial u}{\partial \varphi} \tag{1} $$

The state function shows some hysteresis between moistening (absorption) and drying (desorption). Empirical formulas are used to describe the moisture capacities on the scanning curves between moistening and drying.

For instance, in the sorption diagram, when the two most recent values of the moisture content show an increase, i.e. a wetting scanning curve is followed, the following expression is used to weigh ξ between the values from the desorption curve and the absorption curve. u is the current moisture content, while u<sub>a</sub> and u<sub>d</sub> are the moisture contents on the absorption and desorption curve, respectively, corresponding to the current relative humidity.

$$   
\xi_{\text{hys}} = \frac{0.1(u - u_a)^2 \, \xi_d + (u - u_d)^2 \, \xi_a}{(u_d - u_a)^2} \tag{2}  
$$

In the opposite situation, when the two most recent values of the moisture content show a decrease, i.e. a drying scanning curve is followed,

 

$$ \xi_{\text{hys}} = \frac{(u - u_a)^2 \, \xi_d + 0.1 \, (u - u_d)^2 \, \xi_a}{(u_d - u_a)^2} \tag{3} $$

 

Thus, in the calculations, it is necessary to keep track of the moisture content in the two most recent time steps, so it is possible to determine whether the material is getting drier or wetter.

*u* is the most recently determined moisture content, and u<sub>a</sub> and u<sub>d</sub> are the moisture contents according to the most recently known relative humidity and the absorption and desorption curves, respectively.

**Surface nodes (BSim 8.26.12.17 and later)**

The surface nodes have no volume and therefore no mass balance. Their moisture content is found by local equilibrium: it follows the sorption curves at the surface relative humidity, on the surface's own scanning curve with the same &xi;<sub>hys</sub> as the inner nodes, and it is kept between the absorption and desorption curves. Without hysteresis it is the absorption curve at the surface relative humidity. The value is output only, since the surface nodes have no moisture capacity.

