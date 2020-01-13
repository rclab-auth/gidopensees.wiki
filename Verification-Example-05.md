## Partial fixity end releases

**Download [Example 5 model (v2.7.0)](https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/examples/Example_05%20(v2.7.0).zip)**

##

***Description***

This example describes how to model the partial fixity end releases in GiD+OpenSees. The model consists of a cantilever beam subjected to a uniform load. At the fixed end of the frame element the partial fixity moment (M<sub>z</sub>) and shear (V<sub>y</sub>) springs have been assigned. The vertical tip deflection of the cantilever obtained with the FE analysis program GiD+OpenSees is compared with SeismoStruct calculations. The FE models lie in the X-Y plane. 

***Geometry and Properties***

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig9.png]]

***Material Properties:***

E = 29.783868 GPa

G = 12.409945 GPa
 
***Section Properties:***

A = 0.3048 m<sup>2</sup>

I = 0.01686 m<sup>4</sup>

Note: An element distributed load equal to 16.41  kN/m is applied on the members

***Modeling and Loading***

The partial fixity moment and shear springs are modeled by using a link element, which is characterized by a stiffness value k = 94564 kN/m in F<sub>3</sub> and k = 439263 kN-m/rad in M<sub>2</sub> respectively, both with a linear symmetric response curve. The other degrees-of-freedom are considered infinitely stiff.  

The FE model is shown below: 

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig10.png]]
 
***Analysis Type***

Static analysis (with geometric nonlinearities disabled) 

***Results and Comparison***

The most significant results are compared in the table below: 

Output Parameter                        | GiD+OpenSees | SeismoStruct 2016
------------------                      | -------------| -------------
U<sub>y,</sub><sub>2</sub> [m]          | -0.02029     | -0.02029

##

*Fani Derveni, Vassilis K. Papanikolaou*