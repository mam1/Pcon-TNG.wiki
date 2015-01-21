###Welcome to the Pcon-TNG wiki!

These are my notes on developing a multi channel programmable controller application which is distributed across a BeagleBone Black and a Parallax C3.  The BeagleBone handles the user interface and the C3 deals with interacting with the physical devices.  

###Development Environment

I want to be able to share data structures and possibly some code between the C3 and the Bone.  Since there are GCC cross compiles available for both platforms that would seem to make C the obvious choice for a language.  The C3 does not have an OS, it is pretty much bare metal. The Bone comes with Debian (Wheezy) installed.

I work on this project from two locations.  At one site I have a MacMini running Linux Mint 17.1 and at the other I have have an iMac running OS X 10.10.1.  I can access the Bone, from either site, using SSH.  The C3 is physically connected (USB) to the Linux machine.  

The Pcon-BBB directory holds the Bone code and Pcon-C3 holds the C3 code.  The Pcon-BBB directory contains a Makefile that checks the OS and does the appropriate things, allowing to build and test from either site. I can compile the C3 code from either site, but I can only load on the Linux machine because I do not know how to load the C3 using the network.

#####OS X
When cross compiling for the Bone on OS X I am using "arm-willtm-linux-gnueabi.dmg".  The only thing I needed to do was to create a case sensitive partition before copying the files from the mounted the .dmg file. 

#####Linux

I am using rsync to move the copies of the development directories to the Bone.  

* Code stored on Github
* Development machine 1 
** Mac mini

###Hardware


###UPS

![UPS](https://github.com/mam1/Pcon-TNG/blob/dev-serial/hardware_overview/power.jpg)