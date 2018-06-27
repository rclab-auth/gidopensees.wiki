## Bending and axial deformations of a rigid frame

***Download [Example 1 model](https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/examples/Example_1%20(v2.5.5).zip) (v2.5.5)***

##

***Description***

A one-storey, one-bay rigid frame is subjected to a uniform vertical load across the horizontal beam. A model with combined bending and axial deformation has been created for this example. The resulting vertical displacement measured at the center of the horizontal member obtained with the analysis program GiD+OpenSees is compared with SeismoStruct results. The model lies in the X-Y plane.

***Geometry and Properties***

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig1.png]]

***Material Properties:***

 E = 206.143 GPa

 G = 79.2858 GPa

***Section Properties:***

A = 0.0058 m<sup>2</sup>

I22 = 4.579e-5 m<sup>4</sup>

I33 = 1.544e-5 m<sup>4</sup>

J = 2.231e-7 m<sup>4</sup>

***Modeling and Loading***

A uniformly distributed load is applied on frame elements 3 and 4 as element permanent forces in the Z direction (F<sub>y</sub> = -17.512 kN/m)

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig2.png]]

***Analysis Type***

Static analysis (with geometric nonlinearities disabled) 

***Results and Comparison***

The most significant results are compared in the table below: 

Output Parameter                | GiD+OpenSees | SeismoStruct 2016
-------------                   | -------------| -------------
U<sub>y,</sub><sub>5</sub> [m]  | -0.069397    | -0.069373

##

*Fani Derveni, Vassilis K. Papanikolaou* 
  

