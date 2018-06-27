## General loading

**Download [Example 2 model (v2.5.5)](https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/examples/Example_2%20(v2.5.5).zip)**

##

***Description***

A three-element frame is subjected to five load cases with various types of load (distributed and concentrated). Five different models have been created, one for each load case.
The resulting displacements at specified joints obtained with the FE analysis program GiD+OpenSees are compared with SeismoStruct results. The FE models lie in the X-Y plane.

***Geometry and Properties***

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig3.png]]

***Material Properties:***

E = 24.81989 GPa 

***Section Properties:***

A = 0.0929 m<sup>2</sup> 
                                  
I = 7.1925e-4 m<sup>4</sup>

***Modeling and Loading***

•	**Load Case 1 :**
Global uniform distributed load on frame element 3, plus concentrated load on joint 4 (the uniform distributed load is inserted as element permanent load in the Y direction (F<sub>y</sub>= -26.27 kN/m), the concentrated load is applied as permanent load in terms of forces in the Y direction (F<sub>y</sub> = -44.48 kN)

•	**Load Case 2 :**
 Global joint force and joint moment at joint 2 (force and moment are applied as permanent loads, in terms of forces (F<sub>y</sub> = -76.51 kN) and moments (M<sub>z</sub> = 73.75 kNm) in the Y and RZ directions respectively)

•	**Load Case 3 :** 
Concentrated load on frame element 2 (it has been decomposed in a vertical and a horizontal component, so they are applied as permanent loads in terms of forces in the X and Y directions respectively, F<sub>x</sub> = 40.032 kN and F<sub>z</sub> = -53.376 kN)

•	**Load Case 4 :** Distributed gravity load (global Y axis) 23.249 kN/m on frame element 2, applied as distributed load on the element local x and y axes, F<sub>x</sub> = -23.349·cosφ = -14.009 kN/m and F<sub>y</sub> = -23.349·sinφ =-18.679 kN/m, respectively. Element angle φ = arctan(1.83/2.44) = 36.9°

•	**Load Case 5 :** 
Distributed horizontal load 29.186 kN/m on frame element 1 (global X axis), applied on the element local y axis. Distributed horizontal load -29.186 kN/m applied on frame element 2 local y axis. 

The FE models are shown below:

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig4a.png]]
**Load Case 1**

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig4b.png]]
**Load Case 2**

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig4c.png]]
**Load Case 3**

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig4d.png]]
**Load Case 4**

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig4e.png]]
**Load Case 5**

***Analysis Type***

Static analysis (with geometric nonlinearities disabled) 

***Results and Comparison***

The most significant results are compared in the table below: 

Load Case         | Output Parameter                 | GiD+OpenSees | SeismoStruct 2016
-------------     | -------------------              | -------------| ---------------
Case 1            | U<sub>y,</sub><sub>3</sub> [m]   | 0.001518     | 0.001599
Case 2            | U<sub>y,</sub><sub>3</sub> [m]   | 0.001517     | 0.001599
Case 3            | U<sub>x,</sub><sub>2</sub> [m]   | 0.000189     | 0.000171
Case 4            | U<sub>y,</sub><sub>3</sub> [m]   | -0.007686    | -0.007526
Case 5            | U<sub>x,</sub><sub>2</sub> [m]   | 0.008005     | 0.0079375

##

*Fani Derveni, Vassilis K. Papanikolaou*
