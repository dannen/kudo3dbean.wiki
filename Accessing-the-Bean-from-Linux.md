## Accessing the Bean locally from linux

To access the Bean with an RJ45 cat 5 ethernet cable, I configured my local ethernet device, installed a dhcp service, configured it, started it.  

In the notes below "^d" is shorthand for holding down the ctrl key and hitting "d".  That closes file inputs when you're copy and pasting code.


My default ethernet device is configured as follows:

`ifconfig eno1 inet 192.168.31.1 netmask 255.255.255.0 up`

I chose that netblock because running wireshark on the NIC captured data from the onboard raspberry pi where it was broadcasting on 192.168.31.56 looking for 192.168.31.1.

`sudo apt install isc-dhcp-server`

`cat > /etc/default/isc-dhcp-server`
    INTERFACES="eno1"<br>
    ^d<br>

`cat > /etc/dhcp/dhcpd.conf `
    ddns-update-style none;
    option domain-name "fnord.org";
    option domain-name-servers ns1.fnord.org, ns2.fnord.org;
    default-lease-time 600;
    max-lease-time 7200;
    log-facility local7;
    subnet 192.168.31.0 netmask 255.255.255.0 {
            option routers                  192.168.31.1;
            option subnet-mask              255.255.255.0;
            option domain-search            "fnord.org";
            option domain-name-servers      192.168.31.1;
            range   192.168.31.10   192.168.31.20;
    }
    ^d

_(My domain is fnord.org, you can use anything you'd like in the above configuration.)_

I then startup the dhcp service and watch the system logs.

`sudo ifconfig eno1 inet 192.168.31.1 netmask 255.255.255.0 up`
`sudo systemctl start isc-dhcp-server.service`
`tail -f /var/log/syslog`


From that point able to connect to the Bean's interface with a web browser.

http://192.168.31.11/
