## Two-dimensional frame with static and dynamic loads

***Description***

A seven-storey, two-dimensional frame is subjected to earthquake loads. After the eigenvalue analysis, a static analysis (with static lateral loads) and a dynamic time-history analysis (with the N-S component of “El Centro”) have been performed. The SeismoStruct results are compared with hand calculations. The FE model lies in the X-Y plane. 

***Geometry and Properties***

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig15.png]]

***Material Properties:***

E=203.3852 GPa


***Section Properties:***

**W14X176**
                                 
A=0.0334 m<sup>2</sup>
                                 
I=8.949e-4 m<sup>4</sup>

**W14X211**
                                 
A=0.04 m<sup>2</sup>
                                 
I=1.111e-3 m<sup>4</sup>

**W14X246**
                                 
A=0.0466 m<sup>2</sup>
                                 
I=1.344e-3 m<sup>4</sup>


**W14X287**
                                 
A=0.0545 m<sup>2</sup>
                            
I=1.627e-3 m<sup>4</sup>


**W24X110**
                                                                   
A=0.021 m<sup>2</sup>
                                   
I=1.386e-3 m<sup>4</sup>


**W24X130**
                                                                 
A=0.0247 m<sup>2</sup>
                                   
I=1.673e-3 m<sup>4</sup>


**W24X160**
                                 
A=0.0304 m<sup>2</sup>
                                    
I=2.131e-3 m<sup>4</sup>


***Modeling and Loading***

Three different models are considered (one for each analysis): 

(i)	    Model A for eigenvalue analysis, 

(ii)	Model B for static analysis and 

(iii)	Model C for dynamic time-history analysis.

A lumped mass of 85.814ton is applied in the X direction at joints 5, 8, 11, 14, 17, 20 and 23. 

A rigid diaphragm is introduced at each floor, in order to constrain the lateral displacements of the columns. 

All the base nodes are fully restrained. 

In model B the static lateral loads are applied as permanent loads in terms of forces in the X direction (F<sub>1</sub> = 11.12 kN, F<sub>2</sub> = 22.24 kN, F<sub>3</sub> = 33.36 kN, F<sub>4</sub> = 44.48 kN, F<sub>5</sub> = 55.6 kN, F<sub>6</sub> = 66.72 kN, F<sub>7</sub>=88.96 kN). 

In model C a time-history curve (El Centro accelerogram) is loaded in the “Time-history Curves” dialog box. (accelerations are in g). The used output sampling time interval is 0.001 seconds and the response is calculated for the first 8 seconds of the record. Then, the dynamic loads are applied as dynamic time-history loads in terms of accelerations in the X direction.
 
A mass proportional damping coefficient of 0.3686 and a stiffness proportional coefficient of 0.005127 are defined in the “Project settings” panel. These coefficients are calculated by assuming 5% damping for the first two modes.

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig16.png]]

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig17a.png]]
**Model A**

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig17b.png]]
**Model B**

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/verification/img/fig17c.png]]
**Model C**

***Analysis Type***

Eigenvalue analysis, static analysis and dynamic time-history analysis (direct integration). 


***Results and Comparison***

The most significant results are compared in the table below: 

**Table 8.A. Comparison between OpenSees+GiD and SeismoStruct results for EXAMPLE 8**
 
**(A: Eigenvalue Analysis)**

Output Parameter                                   | OpenSees+GiD | SeismoStruct 2016
---------------------                              | -------------| -------------
Period T<sub>1</sub> [sec] (1<sup>st</sup> mode)   | 1.2732       | 1.2732
Period T<sub>2</sub> [sec] (2<sup>nd</sup> mode)   | 0.4313       | 0.4313
Period T<sub>3</sub> [sec] (3<sup>rd</sup> mode)   | 0.2420       | 0.2420
Period T<sub>4</sub> [sec] (4<sup>th</sup> mode)   | 0.1602       | 0.1602
Period T<sub>5</sub> [sec] (5<sup>th</sup> mode)   | 0.1190       | 0.1190
Period T<sub>6</sub> [sec] (6<sup>th</sup> mode)   | 0.0951       | 0.0951
Period T<sub>7</sub> [sec] (7<sup>th</sup> mode)   | 0.0795       | 0.0795

**Table 8.B. Comparison between OpenSees+GiD and SeismoStruct results for EXAMPLE 8**
 
**(B: Static Analysis)**

Output Parameter                 | OpenSees+GiD | SeismoStruct 2016
---------------                  | -------------| -------------
U<sub>x,</sub><sub>22</sub> [m]  | 0.0369       | 0.0369
Axial Force N<sub>1</sub> [kN]   | 311.3        | 311.4
Moment M<sub>1</sub> [kNm]       | 262.59       | 262.64

**Table 8.C. Comparison between OpenSees+GiD and SeismoStruct results for EXAMPLE 8**
 
**(C: Static Analysis)**

Output Parameter                 | OpenSees+GiD | SeismoStruct 2016
---------------                  | -------------| -------------
U<sub>x,</sub><sub>22</sub> [m]  | 0.14         | 0.138
Axial Force N<sub>1</sub> [kN]   | 1171.3       | 1160.9
Moment M<sub>1</sub> [kNm]       | 1037         | 1025.5

##
*Fani Derveni, Vassilis K. Papanikolaou*

  
  

