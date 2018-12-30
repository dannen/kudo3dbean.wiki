I removed the card from the Bean and did a dd in linux to clone the card.

dd if=/dev/sdc of=./kudo3dbean.dd

The image is 7.3G in size and 1.7G compressed with gzip -9.

-r--------  1 jher jher 7.3G Dec 29 17:22 kudo3dbean.dd
-r--------  1 jher jher 1.7G Dec 29 17:05 kudo3dbean.dd.gz

md5sum of the file
89954f5a7ca10e345adc6eb03335b49d  kudo3dbean.dd

The internal partitions are offset as follows:

4194304 bytes  for partition 1
62914560 bytes for partition 2

To access the bean with an RJ45 cat 5 ethernet cable, I installed a dhcp service, configured it, started it, and setup my default ethernet device as follows:

ifconfig eno1 inet 192.168.31.1 netmask 255.255.255.0 up

I chose that netblock because running wireshark on the NIC captured data from the onboard raspberry pi where it was broadcasting on 192.168.31.56 looking for 192.168.31.1.

sudo apt install isc-dhcp-server

cat > /etc/default/isc-dhcp-server
INTERFACES="eno1"
^d

cat > /etc/dhcp/dhcpd.conf 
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

sudo ifconfig eno1 inet 192.168.31.1 netmask 255.255.255.0 up
sudo systemctl start isc-dhcp-server.service
tail -f /var/log/syslog

I was then able to connect to the Bean's interface.

http://192.168.31.11/

The Bean filesystem appears to be a custom version of octoprint.

I determined this by mounting the dd image of the OS.

The internal partitions are offset as follows:

4194304 bytes  for partition 1
62914560 bytes for partition 2

mkdir -p /mnt/kudo_1 /mnt/kudo_2
mount -o loop,offset=4194304 kudo3dbean.dd /mnt/kudo_1
mount -o loop,offset=62914560 kudo3dbean.dd /mnt/kudo_2




