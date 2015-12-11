If you finished your work with configuration (https://github.com/Farzaneh1363/OpenFlow-for-OpenWRT-OpenFlow-wireless-network-/wiki) and you have two switches available, then if you want to make an Adhoc network between 2 routers you need to follow these steps. 

## Step 1: Removing package wpad-mini from root...

    root@OpenWrt:~# opkg remove wpad-mini

## Step 2: Update the packages

    root@OpenWrt:~# opkg update
    Downloading
    http://downloads.openwrt.org/barrier_breaker/14.07/ar71xx/generic/packages/base/Packages.gz.
    Updated list of available packages in /var/opkg-lists/barrier_breaker_base.
    Downloading
    http://downloads.openwrt.org/barrier_breaker/14.07/ar71xx/generic/packages/luci/Packages.gz.
    Updated list of available packages in /var/opkg-lists/barrier_breaker_luci.
    Downloading
    http://downloads.openwrt.org/barrier_breaker/14.07/ar71xx/generic/packages/packages/Packages.gz.
    Updated list of available packages in
    /var/opkg-lists/barrier_breaker_packages.
    Downloading
    http://downloads.openwrt.org/barrier_breaker/14.07/ar71xx/generic/packages/routing/Packages.gz.
    Updated list of available packages in
    /var/opkg-lists/barrier_breaker_routing.
    Downloading
    http://downloads.openwrt.org/barrier_breaker/14.07/ar71xx/generic/packages/telephony/Packages.gz.
    Updated list of available packages in
    /var/opkg-lists/barrier_breaker_telephony.
    Downloading
    http://downloads.openwrt.org/barrier_breaker/14.07/ar71xx/generic/packages/management/Packages.gz.
    Updated list of available packages in
    /var/opkg-lists/barrier_breaker_management.
    Downloading
    http://downloads.openwrt.org/barrier_breaker/14.07/ar71xx/generic/packages/oldpackages/Packages.gz.
    Updated list of available packages in
    /var/opkg-lists/barrier_breaker_oldpackages.

## Step 3:Installing wpad

    root@OpenWrt:~# opkg install wpad
    Installing wpad (2014-06-03.1-3) to root...
    Downloading
    http://downloads.openwrt.org/barrier_breaker/14.07/ar71xx/generic/packages/base/wpad_2014-06-03.1-3_ar71xx.ipk.
    Configuring wpad.
    root@OpenWrt:~#

## Step 4: Make a copy of your current wireless configuration, just in case you want to role back

    root@OpenWrt-201:~# cp /etc/config/wireless /etc/config/wireless.orig

    root@OpenWrt-201:~# cat > /etc/config/wireless << EOF

## Step 5: Setup router for ad-hoc mode

    config wifi-device 'radio0'
            option type 'mac80211'
	    option country 'AU'
	    option hwmode '11g'
	    option channel '6'
	    option htmode 'HT20'
	    option txpower '10'
	    option path 'platform/qca955x_wmac'

    config wifi-iface
	    option device 'radio0'
	    option network 'lan'
	    option mode 'adhoc'
	    option ssid 'experimental'

     EOF

    root@OpenWrt-201:~# reboot

##Step 5: Check the info of the setup

    root@OpenWrt-201:~# iw dev wlan0 info
    Interface wlan0
	    ifindex 6
	    wdev 0x2
	    addr c4:6e:1f:fe:c2:8a
	    type IBSS
	    wiphy 0

##Setp 6: Set the IP address for wlan0

    root@OpenWrt-201:~# ifconfig wlan0 172.16.0.201

##Step 7: Scan to find available wireless Network around us

    root@OpenWrt-201:~# iw dev wlan0 scan
    BSS 62:56:9b:a4:a1:e9(on wlan0) -- joined
	    TSF: 234234114 usec (0d, 00:03:54)
	    freq: 2437
	    beacon interval: 100 TUs
	    capability: IBSS (0x0002)
	    signal: -36.00 dBm
	    last seen: 0 ms ago
	    Information elements from Probe Response frame:
	    SSID: experimental
	    Supported rates: 1.0* 2.0 5.5 11.0 6.0 9.0 12.0 18.0
	    DS Parameter set: channel 6
	    IBSS ATIM window: 0 TUs	Extended supported rates: 24.0 36.0 48.0 54.0
	    WMM: information: 01 00
    root@OpenWrt-201:~#

##Step8 : Finally one of the router ping the other one

    root@OpenWrt-201:~# ping 172.16.0.200
    PING 172.16.0.200 (172.16.0.200): 56 data bytes
    64 bytes from 172.16.0.200: seq=30 ttl=64 time=2.768 ms
    64 bytes from 172.16.0.200: seq=31 ttl=64 time=1.174 ms
    64 bytes from 172.16.0.200: seq=32 ttl=64 time=1.172 ms
    64 bytes from 172.16.0.200: seq=33 ttl=64 time=1.181 ms

The Credit of this work goes back to Steve Glass. 


###NOte : 
To connect laptop to the router we need to manipulate the wlan0 of the laptop, but we need the root access. 
This website helped us to login to the root:
http://blogs.niteshapte.com/2014-04-18-how-to-enable-root-login-in-ubuntu-14-04.htm

After rebooting the system we can login to the root and change the configuration of the wireless interface from automatic to manual and set the static IP address for it. Thereafter, laptop and router can see each other. 
