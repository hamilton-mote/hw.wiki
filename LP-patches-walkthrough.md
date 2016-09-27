This will walk through the empirical measurements done to evaluate the low power patches we (@immesys & @hyungsin) are submitting.

## Hardware

Development was done using a stripped down Hamilton mote with no sensors. This looks like this:

![](https://raw.githubusercontent.com/immesys/baseliner/master/misc/powerprofiler.png) 

The chip in question is very similar to the SAMR21**G** on the xpro board that RIOT supports, but it has a reduced pinout. For the most part this is inconsequential except that it does not have pins for an XOSC32, which does influence some of the code.