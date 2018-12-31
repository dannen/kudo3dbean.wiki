## Imaging the OS

I removed the card from the Bean, inserted it into a microsd card reader on my linux host and did a "dd" in linux to clone the card.

`dd if=/dev/sdc of=./kudo3dbean.dd`

The image is 7.3G in size and 1.7G when compressed with gzip.


`gzip -9 kudo3dbean.dd`

-r--------  1 jher jher 7.3G Dec 29 17:22 kudo3dbean.dd<br>
-r--------  1 jher jher 1.7G Dec 29 17:05 kudo3dbean.dd.gz<br>


I then created an md5sum of the kudo3dbean.dd file.  This is useful for making sure you haven't accidentally altered the file later when working with it.

`md5sum kudo3dbean.dd`

89954f5a7ca10e345adc6eb03335b49d  kudo3dbean.dd


I then took the uncompressed image and determined the filesystem partitions on it with the following command:

`fdisk -l kudo3dbean.dd`

Disk kudo3dbean.dd: 7.3 GiB, 7780433920 bytes, 15196160 sectors<br>
Units: sectors of 1 * 512 = 512 bytes<br>
Sector size (logical/physical): 512 bytes / 512 bytes<br>
I/O size (minimum/optimal): 512 bytes / 512 bytes<br>
Disklabel type: dos<br>
Disk identifier: 0xa6202af7<br>

Device         Boot  Start      End  Sectors  Size Id Type<br>
kudo3dbean.dd1        8192   122879   114688   56M  c W95 FAT32 (LBA)<br>
kudo3dbean.dd2      122880 15196159 15073280  7.2G 83 Linux<br>

Take the "Units:" output (512) and multiply by the "Start" (8192 and 122880) to determine the filesystem offset.

The internal partitions are offset as follows:

4194304 bytes  for partition 1<br>
62914560 bytes for partition 2<br>

The Bean filesystem appears to be a custom version of octoprint.

I determined this by mounting the dd image of the OS.

The internal partitions are offset as follows:

4194304 bytes  for partition 1<br>
62914560 bytes for partition 2<br>

`mkdir -p /mnt/kudo_1 /mnt/kudo_2`
`mount -o loop,offset=4194304 kudo3dbean.dd /mnt/kudo_1`
`mount -o loop,offset=62914560 kudo3dbean.dd /mnt/kudo_2`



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
ddns-update-style none;<br>
option domain-name "fnord.org";<br>
option domain-name-servers ns1.fnord.org, ns2.fnord.org;<br>
default-lease-time 600;<br>
max-lease-time 7200;<br>
log-facility local7;<br>
subnet 192.168.31.0 netmask 255.255.255.0 {<br>
        option routers                  192.168.31.1;<br>
        option subnet-mask              255.255.255.0;<br>
        option domain-search            "fnord.org";<br>
        option domain-name-servers      192.168.31.1;<br>
        range   192.168.31.10   192.168.31.20;<br>
}<br>
^d

_(My domain is fnord.org, you can use anything you'd like in the above configuration.)_

I then startup the dhcp service and watch the system logs.

`sudo ifconfig eno1 inet 192.168.31.1 netmask 255.255.255.0 up`
`sudo systemctl start isc-dhcp-server.service`
`tail -f /var/log/syslog`


From that point able to connect to the Bean's interface with a web browser.

http://192.168.31.11/<br>








