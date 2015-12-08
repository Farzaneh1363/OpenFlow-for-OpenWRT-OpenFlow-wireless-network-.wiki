Welcome to the OpenFlow for OpenWRT (OpenFlow wireless network)- wiki!
----------------------------------------------------------------------
OpenFlow for OpenWRT

Compiling custom firmware for wireless router with OpenWRT (Barrier Breaker from trunk) and OpenFlow 

Environment: Ubuntu 14.04 with 2.0 TB HD and 7.7 GiB RAM Intel® Core™ i7-2600K CPU @ 3.40GHz × 8  
Hardware: TP-LINK TL-WR1043ND v2.1

In this post I want to show how we can test Wireless Openflow using TP-LINK TL-WR1043ND v2.1. First of all we need to install OS (or firmware) which can run OpenFlow on our device (TP-LINK TL-WR1043ND v2.1). So we need to generate this OS in advance on our PC and then install it on our device. 

These steps are taken from[1] with some changes in some steps.

We will follow the following steps to generate the firmware(OS) on our PC:
-------------------------------------------------------------------------
1. Install prerequisite packages:
---------------------------------
    sudo apt-get update

    sudo apt-get install autoconf binutils bison build-essential ccache flex gawk gettext git libncurses5-dev libssl-dev ncurses-term quilt sharutils subversion texinfo xsltproc zlib1g-dev 

2. Prepare directory and download OpenWRT source
------------------------------------------------
    mkdir ~/openwrt

    cd ~/openwrt

    svn co svn://svn.openwrt.org/openwrt/trunk/

3. Update and install feeds
---------------------------
    cd ~/openwrt/trunk

    ./scripts/feeds update -a

    ./scripts/feeds install -a

4. Configure the build and verify prerequisites
------------------------------------------------
    cd ~/openwrt/trunk

    make menuconfig

select 'Target System': Atheros AR71xxx/Ar9xxx

select 'Target Profile': TP-LINK TL-WR1043ND

    make prereq

make (if only OpenWRT trunk version is desired. Following steps can be finished to include Openflow package, but running make at this point won't hurt and first compilation takes long time, but second time it will be faster)

5. Prepare directory, download openflow source for openwrt and link to OpenWRT for compilation
----------------------------------------------------------------------------------------------
    cd ~/openwrt

--------For OpenFlow 1.0--------

    git clone git://gitosis.stanford.edu/openflow-openwrt

    cd openflow-openwrt

    git checkout -b openflow-1.0/tplink origin/openflow-1.0/tplink

    cd ~/openwrt/trunk/package/

    ln -s ~/openwrt/openflow-openwrt/openflow-1.0/

    cd ~/openwrt/trunk/

    ln -s ~/openwrt/openflow-openwrt/openflow-1.0/files

----------------------------------------
--------For OpenFlow 1.3--------

    git clone https://github.com/CPqD/openflow-openwrt.git

    cd ~/openwrt/trunk/package/

    ln -s ~/openwrt/openflow-openwrt/openflow-1.3/

    cd ~/openwrt/trunk/

    ln -s ~/openwrt/openflow-openwrt/openflow-1.3/files


----------------------------------------

6. Configure the build with openflow
-----------------------------------
    cd ~/openwrt/trunk

    make menuconfig

select <*> 'openflow' package under 'Network'

select<*>'tc' package under 'Network'

select<*>'kmod-tun' under 'Kernel Modules -> network support'

IF TC PACKAGE NOT FOUND UNDER NETWORK in MENUCONFIG:

- select<*>'kmod-sched-core' and 'kmod-sched' under 'Kernel Modules -> network support'

- 'kmod-sched-core' is prerequisite for TC.

save and exit

7. Make the final build
-----------------------
    cd ~/openwrt/trunk

    make V=s (Here, V=s is optional and will be useful to debug in case of any error)

8. Download and upload the image to router
-----------------------------------------------
Images can be found in cd ~/openwrt/trunk/bin/ar71xx/

Something like : tl-wr1032nd v2-factory.bin

To upload the image to your device you need to connect the device to your PC and go to the graphical page of your device. (First find the IP address of your device using command “route -n”. The IP address of your device is the Gateway IP address e.g. 192.168.0.1. Type the IP address in your browser. You will ask for the user and password. The user and password of your device is at the back of your device. Which is mostly “admin” for both of them.)

After going to the router page you should see a panel on left hand side.  

Open the system Tools on the left panel of the page and choose Firmware Upgrade.
 
Then browse your file : ~/openwrt/trunk/bin/ar71xx/tl-wr1032nd v2-factory.bin

and press upgrade to install Openwrt firmware on your device. 

9. Connection to the OpenFlow Switch
-------------------------------------
I used factory image from trunk mentioned above. If it was new install there won't be password set and you can use Telnet for the first time to login and then you can set password.

(telnet 192.168.1.1 and the use “passwd” command to set password on your device. However, the next time you want to login to your device you net ssh to your device.e.g. "ssh root@192.168.1.1").

If you upgraded from previous version of OpenWRT, password will be same.
Below is login message at first login after uploading factory image.

    System:~$ telnet 192.168.1.1 

    Trying 192.168.1.1... 

    Connected to 192.168.1.1. 

    Escape character is '^]'. 

 === IMPORTANT ============================ 

  Use 'passwd' to set your login password 

  this will disable telnet and enable SSH 

 ------------------------------------------ 

    BusyBox v1.22.1 (2015-02-27 16:47:45 AEST) built-in shell (ash) 

    Enter 'help' for a list of built-in commands. 
    
      _______                     ________        __ 
    
     |       |.-----.-----.-----.|  |  |  |.----.|  |_ 

     |   -   ||  _  |  -__|     ||  |  |  ||   _||   _| 

     |_______||   __|_____|__|__||________||__|  |____|
 
              |__| W I R E L E S S   F R E E D O M 

     ----------------------------------------------------- 

     CHAOS CALMER (Bleeding Edge, r44549) 

     ----------------------------------------------------- 

      * 1 1/2 oz Gin            Shake with a glassful 
      * 1/4 oz Triple Sec       of broken ice and pour 
      * 3/4 oz Lime Juice       unstrained into a goblet. 
      * 1 1/2 oz Orange Juice 
      * 1 tsp. Grenadine Syrup 
     ----------------------------------------------------- 

    root@OpenWrt:/# 

10. Upgrade the system 
----------------------

 Later upgrade the factory image with squashfs-sysupgrade.bin , which was generated with your custom compilation.

From your machine:

        scp openwrt-ar71xx-generic-tl-wr1043nd-v2-squashfs-sysupgrade.bin root@192.168.1.1:/tmp

On OpenWRT router:

        sysupgrade -v openwrt-ar71xx-generic-tl-wr1043nd-v2-squashfs-sysupgrade.bin

You can notice below, now latest version of Bleeding Edge is installed:

    BSystem:~$ ssh root@192.168.1.1 

    root@192.168.1.1's password: 

    BusyBox v1.22.1 (2015-02-27 16:47:45 AEST) built-in shell (ash) 

    Enter 'help' for a list of built-in commands. 

      _______                     ________        __ 
 
     |       |.-----.-----.-----.|  |  |  |.----.|  |_ 
 
     |   -   ||  _  |  -__|     ||  |  |  ||   _||   _| 

     |_______||   __|_____|__|__||________||__|  |____| 

              |__| W I R E L E S S   F R E E D O M 

     ----------------------------------------------------- 

     CHAOS CALMER (Bleeding Edge, r44549) 

     ----------------------------------------------------- 

      * 1 1/2 oz Gin            Shake with a glassful 
      * 1/4 oz Triple Sec       of broken ice and pour 
      * 3/4 oz Lime Juice       unstrained into a goblet. 
      * 1 1/2 oz Orange Juice 
      * 1 tsp. Grenadine Syrup 

     ----------------------------------------------------- 

    root@OpenWrt:~# 

One other check you can do verify if you custom firmware is installed successfully is to verify difference between packages installed in steps 9 & 10. By using 'opkg list' command.

11. Install required packages manually
-----------------------------------------
If TC was not installed before:

Download TC from the package folder in (generic/  OR  mikrotik/ )of this website :

https://downloads.openwrt.org/snapshots/trunk/ar71xx/

Look for something like “tc_3.19.0-1_ar71xx.ipk” then:

    On desktop- scp ./tc_3.19.0-1_ar71xx.ipk root@192.168.1.1:/tmp/offline-packages

    On router- opkg install ./tc_3.19.0-1_ar71xx.ipk

Create link for TC as follows, it's needed because OpenFlow package won't start without TC.

    cd /sbin

    ln -s /usr/sbin/tc

Also create functions.sh link in /etc as below:

    cd /etc

    ln -s /lib/functions.sh

Reboot the router to verify if OpenFlow running normally. It should be running ofprotocol and ofdatapath processes.

    To check: ps | grep of

At least of protocol service should be running if network config and controller address is not correct.

    root@OpenWrt:~# ps | grep of 

        3 root         0 SW   [ksoftirqd/0] 

      938 root      1016 S    ofprotocol tcp:127.0.0.1:6634 tcp:192.168.1.10:6633 

     1086 root      1356 S    grep of 

For trunk version LUCI is not included in distribution by default. You can use "opkg install  luci" command to install it.

For some reason if you cannot use OPKG, it can be installed manually like TC package.

On router:

    mkdir /tmp/offline-packages

On desktop:

    mkdir ~/offline-packages

And download below packages:

libiwinfo-lua_35_ar71xx.ipk

liblua_5.1.5-1_ar71xx.ipk

libubus-lua_2014-02-23-334c38918063b5ece164624e20490021b2bff38a_ar71xx.ipk

libuci-lua_2014-02-18.1-1_ar71xx.ipk

lua_5.1.5-1_ar71xx.ipk

luci-app-bmx6_2_ar71xx.ipk

luci-i18n-english_trunk+svn9220-1_ar71xx.ipk

luci-lib-core_trunk+svn9220-1_ar71xx.ipk

luci-lib-ipkg_trunk+svn9220-1_ar71xx.ipk

luci-lib-lmo_trunk+svn9220-1_ar71xx.ipk

luci-lib-nixio_trunk+svn9220-1_ar71xx.ipk

luci-lib-sys_trunk+svn9220-1_ar71xx.ipk

luci-lib-web_trunk+svn9220-1_ar71xx.ipk

luci-mod-admin-core_trunk+svn9220-1_ar71xx.ipk

luci-mod-admin-full_trunk+svn9220-1_ar71xx.ipk

luci-proto-core_trunk+svn9220-1_ar71xx.ipk

luci-sgi-cgi_trunk+svn9220-1_ar71xx.ipk

luci-theme-base_trunk+svn9220-1_ar71xx.ipk

luci-theme-openwrt_trunk+svn9220-1_ar71xx.ipk

uhttpd_2013-11-21-cd66639800ee2882a0867ec54868502eb9b893d8_ar71xx.ipk

Also download tc package in case you were not able to select during compilation.

    cd ~/offline-packages

    scp ./*.ipk root@192.168.1.1:/tmp/offline-packages

On OpenWRT:

    cd /tmp/offline-packages

    opkg install ./*.ipk

If there is space issue in installing packages (/overlay is full) you will have clear configuration data first.

    mtd -r erase rootfs_data

Device will reboot with factory settings, you will have to login using telnet and reset the password. But all the packages from last sys upgrade will be there.

Later packages can be installed one by one or few at a time. You are most likely to get space issues on WR740N. Enable commands are similar

The information in step 12 is mostly taken from[2],[4]. 
12-Configuring TP-LINK WR1043ND v2.1 as OpenFlow switch on OpenWRT 
----------------------------------------------------------
Until now, I provided details of compiling custom firmware for TP-LINK WR1043ND v2.1 to configure it as OpenFlow enabled switch. In this post I detail the complete configurations to enable it as OpenFlow enabled switch.

In my next post I will detail another configuration set along with OpenVSwitch configuration details.

    vim /etc/config/network
-----------------------
    config interface 'loopback'
                    
            option ifname 'lo'         
            option proto 'static'         
            option ipaddr '127.0.0.1'              
            option netmask '255.0.0.0'             
                                      
    config globals 'globals'
                       
            option ula_prefix 'fd0a:a4f6:d19c::/48' 
                                      
    config interface 'lan'  
       
            option ifname 'eth1'       
            option force_link '1'         
            option type 'bridge'          
            option proto 'static'      
            option ipaddr '192.168.1.2'   
            option netmask '255.255.255.0' 
            option ip6assign '60'   
  
    config switch  
                       
            option name 'rtl8366rb'       
            option reset '1'                       
            option enable_vlan '1'     
           option enable_learning '0'    
                                               
    config switch_vlan 
                
            option device 'rtl8366rb'     
            option vlan '1'                        
            option ports '1 5t'        
                                      
    config switch_vlan  
             
            option device 'rtl8366rb'  
            option vlan '2'               
            option ports '2 5t'      
                                   
    config switch_vlan 
                    
            option device 'rtl8366rb'
            option vlan '3'           
            option ports '3 5t'      
                                 
    config switch_vlan 
               
            option device 'rtl8366rb'
            option vlan '4'          
            option ports '4 5t'       
                                 
    config switch_vlan 
              
            option device 'rtl8366rb'
            option vlan '5'          
            option ports '0 5t'      
                                 
    config interface 
                
           option ifname 'eth1.1'   
           option proto 'static'    
                                 
    config interface 
                
            option ifname 'eth1.2'   
            option proto 'static'    
                                 
    config interface   
              
           option ifname 'eth1.3'
           option proto 'static'    
                                 
    config interface  
            
           option ifname 'eth1.4'   
           option proto 'static' 
                                   
    config interface 'wan'  
            
        option ifname 'eth0'     
        option proto 'static'         
        option ipaddr '192.168.2.1' 
        option gateway '192.168.1.1'
        option dns  '192.168.1.1'                                              
        option netmask '255.255.255.0'                                         
        option type 'bridge'                                                   
                                                                 
-----------------------

    vim /etc/config/openflow
-------------------------

    config 'ofswitch' 

            option 'dp' 'dp0'
            option 'dpid' '000000000001'
            option 'ofports' 'eth1.1 eth1.2 eth1.3 eth1.4 wlan0'
            option 'ofctl' 'tcp:192.168.1.101:6633'
            option 'mode'  'outofband'


-----------------------

    vim /etc/config/wireless
------------------------

    config wifi-device 'radio0' 

            option type 'mac80211' 
            option channel '11' 
            option hwmode '11g' 
            option path 'platform/qca955x_wmac' 
            list ht_capab 'LDPC' 
            list ht_capab 'SHORT-GI-20' 
            list ht_capab 'SHORT-GI-40' 
            list ht_capab 'TX-STBC' 
            list ht_capab 'RX-STBC1' 
            list ht_capab 'DSSS_CCK-40' 
            option htmode 'HT20' 
            option disabled '0' 

     config wifi-iface 'wlan0'

            option device 'radio0' 
            option network 'lan' 
            option mode 'ap' 
            option ssid 'OpenFlow-111-lan'
            option encryption 'psk2' 
            option key '123*QWE123*QWE' 


    config wifi-iface 'wlan1'

            option device 'radio0' 
            option network 'wan' 
            option mode 'ap' 
            option ssid 'OpenWrt-111-wan' 
            option encryption 'psk2' 
            option key '123*QWE123*QWE' 

-----------------------

    vim /etc/config/firewall
------------------------

    config defaults  
                                                   
            option syn_flood        1                                   
            option input            ACCEPT                              
            option output           ACCEPT                              
            option forward          ACCEPT   

Reboot the router or restart network services after changing the configurations.
Then the wireless light should be Blinking and you can see the SSID of the wireless interface on your wireless devices (i.e. Laptop, mobile)

References:
-------------
[1]http://vishalshahane.blogspot.com.au/2014/04/compiling-custom-firmware-for-wireless.html

[2]http://vishalshahane.blogspot.com.au/2014/04/configuring-tp-link-wr1043nd-v21-as.html

[3]https://www.youtube.com/watch?v=Bcu90aQGvqk

[4]http://archive.openflow.org/wk/index.php/Pantou_:_OpenFlow_1.0_for_OpenWRT

[5]https://kaarthek.wordpress.com/2014/02/03/creating-an-openflow-enabled-wireless-router-step-4/
 