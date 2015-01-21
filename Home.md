###Welcome to the Pcon-TNG wiki!

These are my notes on developing a multi chanel programmable controller application which is distributed across a BeagleBone Black and a Parallax C3.  The BeagleBone handles the user interface and the C3 deals with interactng with the physical devices.  

###Development Environment

I want to be able to share data structures and possibly some code between the C3 and the Bone.  Since there are GCC cross compiles available for both platforms that would seen to make C the opivious choice for a language.  The Bone comes with Debian installed and the C3 does not have an OS it is pretty much bare metal.

I am using two developemt machines to cross compile the code for the micro processors.

* Code stored on Github
* Development machine 1 
** macmini
###UPS

![](https://github.com/mam1/Pcon-TNG/blob/dev-serial/hardware_overview/power.jpg)

[image](https://github.com/mam1/Pcon-TNG/blob/dev-serial/hardware_overview/power.jpg width=400px height=400px)

<a href="url"><img src="http://github.com/mam1/Pcon-TNG/blob/dev-serial/hardware_overview/power.jpg" align="left" height="200" width="100" ></a>

<img src="http://github.com/mam1/Pcon-TNG/blob/dev-serial/hardware_overview/power.jpg" align="left" height="200" width="100" /a>

![UPS](https://github.com/mam1/Pcon-TNG/blob/dev-serial/hardware_overview/power.jpg =100x20)

![UPS](hardware_overview/power.jpg?raw=true)