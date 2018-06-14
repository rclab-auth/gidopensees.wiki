###**Example 4–Moment/Forces Releases**###

***Description***

This example describes how to model the end releases in OpenSees+GiD. Three identical models have been created: they only differ each another for the types of end releases (i.e. Model A has a shear release, Model B an axial release and Model C a moment release). The results obtained with the FE analysis program OpenSees+GiD at specified joints are compared with SeismoStruct. The FE models lie in the X-Y plane.


***Geometry and Properties***

![](https://i.imgur.com/f70ucVn.png)

***Material Properties:***

E=24.81988964 GPa  

***Section Properties:***

A=0.0929 m<sup>2</sup>

I=0.0007192 m<sup>4</sup>

***Modeling and Loading***

The members have a rectangular solid section (rss) that employs the elastic material type.
 
Three different models have been considered:

•	**Model A:** Shear release 

•	**Model B:** Axial release 

•	**Model C:** Moment release

The end releases defined in models, are modelled by using a link element.  

Node 1 is fully restrained, whereas node 4 is restrained in Y, Z, RX and RY. 

The FE models are shown below: 

![](https://i.imgur.com/5LlwpSA.png)
**Model A**

![](https://i.imgur.com/ToVLbKF.png)
**Model B**

![](https://i.imgur.com/kO6daPI.png)
**Model C**
 

***Analysis Type***

Static analysis (with geometric nonlinearities disabled) 


***Results and Comparison***

The most significant results are compared in the table below: 

**Table 4. Comparison between OpenSees+GiD and SeismoStruct results for EXAMPLE 4**

Model         | Output Parameter                        | OpenSees+GiD | SeismoStruct 2016
------------- | --------------------                    | -------------| ---------------
A             | F<sub>y,</sub><sub>1</sub> [kN]         | 0            | 0
A             | M<sub>z,</sub><sub>1</sub> [kNm]        | -67.7875     | -67.7875
B             | F<sub>y,</sub><sub>1</sub> [kN]         | 0            | 0
B             | M<sub>z,</sub><sub>1</sub> [kNm]        | -67.7875     | -67.7875
C             | F<sub>y,</sub><sub>1</sub> [kN]         | 22.24        | 22.24
C             | M<sub>z,</sub><sub>1</sub> [kNm]        | 0            | 0


##
*Fani Derveni, Vassilis K. Papanikolaou*

  
  

