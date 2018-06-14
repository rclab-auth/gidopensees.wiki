## Displacement Loading

***Description***

This example tests OpenSees+GiD for settlement and rotation of normal supports and spring supports on a portal frame. Four different models have been created. The models are identical, except for the loading and the support condition at joint 4. 
The results obtained with the FE analysis program OpenSees+GiD at specified joints and in each model are compared with Seismostuct results. The FE models lie in the X-Y plane.


***Geometry and Properties***

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig5.png]]


***Material Properties:***

E = 199.938 GPa  

***Section Properties:***

A = 0.0929 m<sup>2</sup> 
                                  
I = 7.19248e-4 m<sup>4</sup>


***Modeling and Loading***

Node 1 is fully restrained.

Four different models have been considered: 

•	**Model A:** 
imposed displacement in the Y direction at joint 4 (it is applied as permanent load in terms of displacements in the Y direction, d =-0.0127 m) 

•	**Model B:** 
spring with displacement in the Υ direction at joint 4 (the displacement is applied as permanent load in terms of displacements in the Υ direction, d = -0.00508 m) 

•	**Model C:** 
rotation around global Z axis at joint 1 (it is applied as permanent load in terms of rotations in RZ direction, r<sub>z</sub> = 0.01 rad)

•	**Model D:** 
spring with rotation around global Z axis at joint 4 (the rotation is applied as permanent load in terms of rotations in RZ direction, r<sub>z</sub> = 0.01 rad)

In those models in which it is necessary to introduce a spring (translational or rotational), this is modelled by using a link element. This element connects two initially coincident structural nodes and requires the definition of an independent force-displacement response curve for each of its local six degrees-of-freedom (F<sub>1</sub>, F<sub>2</sub>, F<sub>3</sub>, M<sub>1</sub>, M<sub>2</sub>, M<sub>3</sub>). 

In particular, a translational spring is introduced in Model B by using a link element characterized by a stiffness k equal to 1751.18 kN/m  in the Y direction (F<sub>1</sub>) with a linear symmetric response curve (the other five degrees-of-freedom have the stiffness value set to zero). Then a rotational spring, characterized by a rotational stiffness k equal to 9038.336 kN-m/rad about Z axis (M<sub>2</sub>), is introduced in Model D.

The FE models are shown below: 

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig6a.png]]
**Model A**

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig6b.png]]
**Model B**

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig6c.png]]
**Model C**

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig6d.png]]
**Model D**

***Analysis Type***

Static analysis (with geometric nonlinearities disabled) 


***Results and Comparison***

The most significant results are compared in the table below: 

**Table 3. Comparison between OpenSees+GiD and SeismoStruct results for EXAMPLE 3**

Model         | Output Parameter                   | OpenSees+GiD | SeismoStruct 2016
------------- | --------------------               | -------------| ---------------
A             | F<sub>y,</sub><sub>1</sub> [kN]    | 27.95        | 27.99
A             | M<sub>z,</sub><sub>1</sub> [kNm]   | -102.24      | -102.39
B             | F<sub>y,</sub><sub>1</sub> [kN]    | 4.954        | 4.96
B             | M<sub>z,</sub><sub>1</sub> [kNm]   | 294.49       | 294.88
C             | F<sub>y,</sub><sub>1</sub> [kN]    | -80.505      | -80.62
C             | M<sub>z,</sub><sub>1</sub> [kNm]   | 294.49       | 294.88
D             | M<sub>z,</sub><sub>1</sub> [kNm]   | 53.482       | 53.495
D             | R<sub>z,</sub><sub>4</sub> [rad]   | 0.00408      | 0.00408
 
##
*Fani Derveni, Vassilis K. Papanikolaou*
  
  

