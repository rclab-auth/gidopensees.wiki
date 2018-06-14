## Large bending displacements

***Description***

A fixed base cantilever column is subjected to a concentrated moment M applied at the top of the element in order to test static nonlinear analysis with large bending displacements. The moment M is increased until the rotation at the top of the column is equal to π  radians (180 degrees).

Three different models have been built for this example. The models are identical except for the column discretization, which is subdivided into 4, 16 and 64 elements respectively.

The resulting vertical and horizontal displacements of the top of the column and the moment required to have the desired deflected shape obtained with the FE analysis program OpenSees+GiD are compared with SeismoStruct results. The model is in the X-Y plane.


***Geometry and Properties***

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig20.png]]

***Material Properties:***

E = 199.938 GPa

***Section Properties:***

A = 2.471e-3 m<sup>2</sup>

I22 = 4.703e-6 m<sup>4</sup>

I33= 1.607e-6 m<sup>4</sup>

J= 6.285e-8 m<sup>4</sup>


***Modeling and Loading***

Three different models with different frame discretization are considered: 

•	**Model A:** 4 elements 

•	**Model B:** 16 elements 

•	**Model C:** 64 elements

Moment M is defined as an incremental load in terms of rotations at joint 2 in RY direction with a value of 3.14 (π). 

The base node is fully restrained. 

The FE model is presented below:

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig21a.png]]
**Model A (4 elements)**

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig21b.png]]
**Model B (16 elements)**

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig21c.png]]
**Model C (64 elements)**


***Analysis Type***

Static pushover analysis.


***Results and Comparison***

The most significant results are compared in the table below: 

**Table 10. Comparison between OpenSees+GiD and SeismoStruct results for EXAMPLE 10**

Model         | Output Parameter              | OpenSees+GiD | SeismoStruct 2016
------------- | ---------------               | -------------| ---------------
A (4 el.)     | U<sub>x,</sub><sub>2</sub> [m]| 1.659        | 1.659
A (4 el.)     | U<sub>y,</sub><sub>2</sub> [m]| -2.54        | -2.54
A (4 el.)     | Moment [kNm]                  | 1236         | 1163
B (16 el.)    | U<sub>x,</sub><sub>2</sub> [m]| 1.659        | 1.659
B (16 el.)    | U<sub>y,</sub><sub>2</sub> [m]| -2.54        | -2.54
B (16 el.)    | Moment [kNm]                  | 1236         | 1163
C (64 el.)    | U<sub>x,</sub><sub>2</sub> [m]| 1.62         | 1.659
C (64 el.)    | U<sub>y,</sub><sub>2</sub> [m]| -2.54        | -2.54
C (64 el.)    | Moment [kNm]                  | 1236         | 1163

##
*Fani Derveni, Vassilis K. Papanikolaou*
  
  

