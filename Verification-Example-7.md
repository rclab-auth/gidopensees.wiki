## Eigenvalue analysis of a 3D frame with rigid floor diaphragm

**Download [Example 7 model (v2.5.5)](https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/examples/Example_7%20(v2.5.5).zip)**

##

***Description***

A two-storey, two- bay, three-dimensional frame structure is analyzed for its four natural periods. The structure is doubly symmetric in plan, except that the center of mass at each storey level is eccentric, as shown in the figure below. The entire storey mass is applied at these joints in the X and Y directions only.
 
The GiD+OpenSees  results are compared with Seismostruct results. The FE model lies in the X-Y-Z space.

***Geometry and Properties***

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig13.png]]

***Material Properties:***

E = 16.757256 GPa (column) 

E = 23.938937 GPa (beam) 

***Column Properties:***

A = 0.3716 m<sup>2</sup>

I22 = I33 = 0.010789 m<sup>4</sup> 

***Beam Properties:***

A = 0.4645 m<sup>2</sup> 

I22 = 0.02253 m<sup>4</sup> 

I33 = 0.01381 m<sup>4</sup>

***Modeling and Loading***

A lumped mass is applied to joints 28 and 29 with a value of 90.64111 ton in the X and Y directions. Two rigid diaphragm constraints are introduced (one at each floor level). All the base nodes are fully restrained. 

The FE model is presented below:

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig14.png]]

***Analysis Type***

Eigenvalue analysis 

***Results and Comparison***

The most significant results are compared in the table below: 

Output Parameter                                   | GiD+OpenSees | SeismoStruct 2016
---------------------                              | -------------| -------------
Period T<sub>1</sub> [sec] (1<sup>st</sup> mode)   | 0.2495       | 0.2271
Period T<sub>2</sub> [sec] (2<sup>nd</sup> mode)   | 0.2337       | 0.2156
Period T<sub>3</sub> [sec] (3<sup>rd</sup> mode)   | 0.0759       | 0.0733
Period T<sub>4</sub> [sec] (4<sup>th</sup> mode)   | 0.0741       | 0.0720

##

*Fani Derveni, Vassilis K. Papanikolaou*