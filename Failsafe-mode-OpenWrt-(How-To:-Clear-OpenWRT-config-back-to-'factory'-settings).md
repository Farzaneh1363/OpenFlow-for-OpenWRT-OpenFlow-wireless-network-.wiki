https://support.rbtechvt.com/knowledgebase/article/View/61/0/how-to-clear-openwrt-config-back-to-factory-settings

How-To: Clear OpenWRT config back to 'factory' settings
Posted by Rubin Bennett on 13 February 2012 05:11 PM

It's rare, but it does happen occasionally... the config on an OpenWRT flashed devices gets well and hosed, and the easiest thing to do is simply nuke the thing and start all over again.  How?  Here's how:
Triggering via Hardware Button (Standard OpenWrt method)
 
Stage 0: Router preparation

    Power off the router
    Unplug the WAN port (in case that WAN IP address and LAN IP address are same (address collision happened), if you do not plug out wan port, you cannot enter failsafe mode)

Stage 1: Computer IP settings

    Set your computer's IP to 192.168.1.2, subnet 255.255.255.0. The router will be reached at 192.168.1.1 when failsafe mode is running.

Stage 2: Detect when failsafe mode can be triggered

    To detect when failsafe mode can be triggered, there are two options: look for a bootup LED blink pattern, or look for a special broadcast packet from the router

Stage 2 option 1: Trigger failsafe mode when the SYS LED begins to blink

On some routers (e.g. TP-LINK models), OpenWrt will start to blink a LED (e.g. the "SYS" LED) on the front of the router when it is in its early boot cycle. The blink rate is about twice a second. Looking for a blink pattern is much more convenient to use instead of having to use a packet sniffer.

    Power on the router
    As soon as this blink pattern is seen, press the hardware button the front of the router
    The SYS LED will change to faster blink pattern, indicating the router is now in failsafe mode

On some TP-Link routers, the button is on the back of the unit (often labeled "WPS/Reset"). The switch may have a physical button, or may be behind a hole in the case and require a paper clip or similar tool to operate.

At least one TP-Link router seems to respond better to repeatedly clicking the button before the SYS LED starts to blink, until the SYS LED lights with the rapid-flash pattern.

(The above is a cut and paste from http://wiki.openwrt.org/doc/howto/generic.failsafe per their Creative Commons 3.0/ attribution license terms)

In short, if you can telnet/ SSH to it, do so as a privileged user, and do:

    mount_root
    mtd -r erase rootfs_data
    reboot -f

That's it :)