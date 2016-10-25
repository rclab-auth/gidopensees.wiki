#**Getting started with GiD+OpenSees Interface**

You can follow these simple steps to start working with GiD+OpenSees Interface :

###Installation

- Download [OpenSees](http://opensees.berkeley.edu/OpenSees/user/download.php) and the associated [tcl/tk](http://downloads.activestate.com/ActiveTcl/releases/) framework. Install tcl framework and copy **OpenSees.exe** in any folder (recommended : C:\OpenSees).

- Download [GiD](http://www.gidhome.com/download/) and install. Run and select Evaluation version (max 1010 nodes).

- Download latest [GiD+OpenSees Interface](https://github.com/rclab-auth/gidopensees/releases) and install. During installation select the folder where OpenSees.exe was previously installed.

###Use

- In GiD, select **Data &rarr; Problem type &rarr; OpenSees**. The side toolbar appears and you're up and ready to go ! Please note that  if you have already loaded a model built in a previous GiD+OpenSees Interface version, it should be first **transformed** to the new version.

- Using the toolbar functions, you can build your model in GiD as usual and then assign materials, sections, restraints, constraints, loads etc. using the respective toolbar functions.

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/img/Toolbar.png]]

- Select the analysis type and parameters, and execute analysis !

- Go to postprocessing window and see analysis results (displacement, vectors, contours) and create animations as well !
<p align="center">
###GiD+OpenSees Interface looks best with GiD Black Theme

[[https://github.com/rclab-auth/gidopensees/blob/master/wiki/img/GiDTheme.png]] 
</p><br>