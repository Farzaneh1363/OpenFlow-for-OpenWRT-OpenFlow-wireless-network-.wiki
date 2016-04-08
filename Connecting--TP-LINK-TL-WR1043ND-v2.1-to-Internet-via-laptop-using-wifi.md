   
https://github.com/Farzaneh1363/Internet-connection-sharing 

    sysctl net.ipv4.ip_forward

    sudo sysctl net.ipv4.ip_forward=1

    sysctl net.ipv4.ip_forward

    sudo iptables --flush

    sudo iptables --table nat --flush

    sudo iptables --delete-chain

    sudo iptables --table nat --delete-chain

    sudo iptables --table nat --append POSTROUTING --out-interface wlan0 -j MASQUERADE

    iptables --append FORWARD --in-interface eth0 -j ACCEPT

    sudo iptables --append FORWARD --in-interface eth0 -j ACCEPT

    sudo service iptables restart
