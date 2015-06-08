###Not active - see read me for project notes

These are my notes on developing a multi channel programmable controller application which is distributed across a BeagleBone Black and a Parallax C3.  The BeagleBone handles the user interface and the C3 deals with interacting with the physical devices.  Initial versions of this application run on a single C3.  It works, however, the complexity of the command processor is pushing the limits of the C3.  Moving the command processor to the BeagleBone allows the user interface to be more user friendly.

###Development Environment

I want to be able to share data structures and possibly some code between the C3 and the Bone.  Since there are GCC cross compiles available for both platforms that would seem to make C the obvious choice for a language.  The C3 does not have an OS, it is pretty much bare metal. The Bone comes with Debian (Wheezy) installed.

I work on this project from two locations.  At one site I have a MacMini running Linux Mint 17.1 and at the other I have have an iMac running OS X 10.10.1.  There is a clone of this directory on both machines.  The Bone is connected to my network.  I can access it from either site using ssh.  I use rsync to move the binaries from the development machines to the Bone.  The C3 is physically connected (USB) to the Linux machine.  Currently I need to be on the Linux machine to load the C3.  I need to figure out how to load the C3 from the Bone.  The Pcon-BBB directory holds the Bone code and Pcon-C3 holds the C3 code.  My Makefiles check the OS and do the appropriate things, allowing me to build from either site.

#####OS X
#####C3
I tried to build propgcc.  I put a little effort into it before I gave up and downloaded the OS X version of SimpleIDE which installed the propgcc binaries. SimpleIDE worked with no tweaking.  SimpleIDE is somewhere between Eclipse and Sublime Text in functionality. It is aimed a specific platform which does not make it work well for my application.  I have used Eclipse for J2EE development.  Once you get it configured, it is very powerful, but it seemed to be to heavy for this project.  I decided to go with Sublime Text, which meant I needed to learn a little about make files.
######BBB
When cross compiling for the Bone on OS X I am using a tool chain i got from http://will-tm.com/cross-compiling-mac-os-x-mavericks.  The only thing I needed to do was to create a case sensitive partition before copying the files from the .dmg file. 
#####Linux
######C3
Even after installing the "correct" version of textifno I had no luck building propgcc, although it did get much further after I downgraded textinfo.  I installed the Linux version of SimpleIDE to get the binaries and to give me a tool to work with the C3 while I tried to figure out make file.
######BBB
I tried installing installing a cross compile tool chain using the Mint software manager and experienced a lot of problems.  After spending a lot of time dealing with missing files I gave up and installed the xxxx tool chain and it worked on the first try.

###Hardware

###Hardware architecture
  
![hardware layout](state_diagrams/hardware.jpg?raw=true)

####i2c connection between the C3 and DS3231 real time clock module 
A DS3231 real time clock module is connected to the C3's i2c bus (pins 28,29) to provide a time reference. The DS3231 module, headers and terminals for the external connections are mounted on an additional board connected to the C3. 

####Serial connection between the C3 and BeagleBone 
The C3 is running fdserial on pins 0 & 1. They are connected through 1k resistors to UART1 on the BBB.  

######BBB ------------------ C3
Tx P9_24  ----------> Rx 1

Rx P9_26  <---------- Tx 0

####Serial connection between C3 and DIOB
######C3 ------------------ DIOB (serial)
pin 4 ..................... DATA_RLY

pin 5 ..................... SCLK_IN

pin 5 ..................... SCLK_RLY

pin 6 ..................... LOAD_IN

pin 7 ..................... LAT_RLY



###UPS

![UPS](https://github.com/mam1/Pcon-TNG/blob/dev-serial/hardware_overview/power.jpg)