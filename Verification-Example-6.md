## Bathe and Wilson eigenvalue problem

**Download [Example 6 model (v2.5.5)](https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/examples/Example_6%20(v2.5.5).zip)**

##

***Description***

A ten bay, nine storey, two dimensional frame structure solved in Bathe and Wilson (1972) is analyzed for the first three eigenvalues. The material and section properties, and the mass per unit length used for all members, as shown below, are consistent with those used in the above-mentioned reference.

The results obtained with the FE analysis program GiD+OpenSees are compared with Seismostruct results. The FE model is in the X-Y plane.

***Geometry and Properties***

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig11.png]]

***Material Properties:***

E = 20.6832410 GPa 
 
***Section Properties:***

A = 0.279 m<sup>2</sup>

I = 0.008631 m<sup>4</sup> 

***Modeling and Loading***

The frame objects are modelled through elastic frame elements with specified Mass/Length^3 = 514.81 ton/m3.

All the base nodes are fully restrained. 

The FE model is presented below:

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig12.png]]

***Analysis Type***

Eigenvalue analysis 

***Results and Comparison***

The most significant results are compared in the table below: 

Output Parameter                                   | GiD+OpenSees | SeismoStruct 2016
-------------------                                | -------------| -------------
Period T<sub>1</sub> [sec] (1<sup>st</sup> mode)   | 8.181248     | 8.183192
Period T<sub>2</sub> [sec] (2<sup>nd</sup> mode)   | 2.667342     | 2.672618
Period T<sub>3</sub> [sec] (3<sup>rd</sup> mode)   | 1.534690     | 1.541584

##

*Fani Derveni, Vassilis K. Papanikolaou*

