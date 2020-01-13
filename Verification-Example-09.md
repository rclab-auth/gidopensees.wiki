## Large axial displacements

**Download [Example 9 model (v2.7.0)](https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/examples/Example_09%20(v2.7.0).zip)**

##

***Description***

A three-hinged arch is subjected to a pseudo-static vertical load P (displacement) applied to the central joint in order to test static nonlinear analysis with large axial displacements. 

The resulting vertical support reaction at joint 1 obtained with the FE analysis program GiD+OpenSees is compared with SeismoStruct results. The model lies in the X-Y plane.

***Geometry and Properties***

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig18.png]]

***Material Properties:***

E = 199.938 GPa

***Section Properties:***

A = 0.017 m<sup>2</sup>

I = 4.158e-4 m<sup>4</sup>

***Modeling and Loading***

A rigid link is introduced between the two coincident nodes 2 (master) and 4 (slave), restraining the X, Y and Z degrees of freedom. The base nodes are restrained in X, Y, Z, RX and RY.

The load P is defined as a permanent displacement load, applied at joint 2 in the Y direction with a value of 0.3048 m.

The FE model is presented below:

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig19.png]]

***Analysis Type***

Static analysis (non-variable load).

***Results and Comparison***

The most significant results are compared in the table below:

Output Parameter                  | GiD+OpenSees | SeismoStruct 2016
---------------                   | -------------| -------------
F<sub>y,</sub><sub>1</sub> [kN]   | 15468        | 15556

##

*Fani Derveni, Vassilis K. Papanikolaou*


