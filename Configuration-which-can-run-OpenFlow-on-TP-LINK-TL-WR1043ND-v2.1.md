vim /etc/config/network

    config interface 'loopback'
        option ifname 'lo'
        option proto 'static'
        option ipaddr '127.0.0.1'
        option netmask '255.0.0.0'

    config globals 'globals'
        option ula_prefix 'fd1a:ba97:8045::/48'

    config interface 'lan'
        option ifname 'eth1.1'
        option force_link '1'
        option type 'bridge'
        option proto 'static'
        option ipaddr '192.168.1.1'
        option netmask '255.255.255.0'
        option ip6assign '60'
        option gateway '192.168.1.102'
        option dns '8.8.8.8' 

    config interface 'wan'
        option ifname 'eth0'
        option proto 'static'
        option ipaddr '192.168.0.2'
        option netmask '255.255.255.0'

    config interface 'wan6'
        option ifname 'eth0'
        option proto 'dhcpv6'

    config switch
        option name 'switch0'
        option reset '1'
        option enable_vlan '1'

    config switch_vlan
        option device 'switch0'
        option vlan '1'
        option ports '0t 1 3'
                                     
    config switch_vlan                    
        option device 'switch0'       
        option vlan '2'               
        option ports '5 6'            
                                     
    config switch_vlan                    
        option device 'switch0'       
        option vlan '3'               
        option ports '0t 4'           
        option vid '3'                
                               
    config switch_vlan             
        option device 'switch0'
        option vlan '5'        
        option ports '0t 2'    
        option vid '5'         
                               
    config interface 'lan2'        
        option ifname 'eth1.3'
        option proto 'static'  
                               
    config interface 'lan3'        
        option ifname 'eth1.4'
        option proto 'static'  
                               
    config interface 'lan4'        
        option ifname 'eth1.5'
        option proto 'static' 
 

vim /etc/config/openflow

    config 'ofswitch'
        option 'dp' 'dp0'
        option 'dpid' '000000000001'
        option 'ofports' 'eth1.3 eth1.4 eth1.5 wlan0'
        option 'ofctl' 'tcp:192.168.1.103:6633'
        option 'mode'  'outofband'


vim /etc/config/wireless

    config wifi-device  radio0
        option type     mac80211
        option channel  11
        option hwmode   11g
        option path     'platform/qca955x_wmac'
        option htmode   HT20
        # REMOVE THIS LINE TO ENABLE WIFI:
        #option disabled 1

    config wifi-iface
        option device   radio0
        option network  lan
        option mode     ap
        option ssid     OpenWrt
        option encryption none

vim /etc/config/firewall

    config defaults
        option syn_flood        1
        option input            ACCEPT
        option output           ACCEPT
        option forward          ACCEPT
