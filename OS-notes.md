## Imaging the OS

I removed the card from the Bean, inserted it into a microsd card reader on my linux host and did a "dd" in linux to clone the card.

`dd if=/dev/sdc of=./kudo3dbean.dd`

The image is 7.3G in size and 1.7G when compressed with gzip.


`gzip -9 kudo3dbean.dd`

    -r--------  1 jher jher 7.3G Dec 29 17:22 kudo3dbean.dd
    -r--------  1 jher jher 1.7G Dec 29 17:05 kudo3dbean.dd.gz


I then created an md5sum of the kudo3dbean.dd file.  This is useful for making sure you haven't accidentally altered the file later when working with it.

`md5sum kudo3dbean.dd`

89954f5a7ca10e345adc6eb03335b49d  kudo3dbean.dd


I then took the uncompressed image and determined the filesystem partitions on it with the following command:

`fdisk -l kudo3dbean.dd`

    Disk kudo3dbean.dd: 7.3 GiB, 7780433920 bytes, 15196160 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0xa6202af7

    Device         Boot  Start      End  Sectors  Size Id Type
    kudo3dbean.dd1        8192   122879   114688   56M  c W95 FAT32 (LBA)
    kudo3dbean.dd2      122880 15196159 15073280  7.2G 83 Linux

Take the "Units:" output (512) and multiply by the "Start" (8192 and 122880) to determine the filesystem offset.

The internal partitions are offset as follows:

    4194304 bytes  for partition 1
    62914560 bytes for partition 2

The Bean filesystem appears to be a custom version of octoprint.

I determined this by mounting the dd image of the OS.

The internal partitions are offset as follows:

    4194304 bytes  for partition 1
    62914560 bytes for partition 2

While in the directory containing the kudo3dbean.dd image, issue the following commands:

`sudo mkdir -p /mnt/kudo_1 /mnt/kudo_2`

`sudo mount -o loop,offset=4194304 kudo3dbean.dd /mnt/kudo_1`

`sudo mount -o loop,offset=62914560 kudo3dbean.dd /mnt/kudo_2`

If you issue a "df -k" command, you should now see the filesystems mounted as loop devices.

`df -k`

    Filesystem           Size  Used Avail Use% Mounted on
    udev                 3.9G     0  3.9G   0% /dev
    tmpfs                786M  9.5M  777M   2% /run
    /dev/sda1            433G  380G   31G  93% /
    tmpfs                3.9G  5.9M  3.9G   1% /dev/shm
    tmpfs                5.0M  4.0K  5.0M   1% /run/lock
    tmpfs                3.9G     0  3.9G   0% /sys/fs/cgroup
    cgmfs                100K     0  100K   0% /run/cgmanager/fs
    tmpfs                786M   24K  786M   1% /run/user/1000
    /home/jher/.Private  433G  380G   31G  93% /home/jher
    /dev/loop0            56M   20M   37M  36% /mnt/kudo_1
    /dev/loop1           7.1G  2.9G  3.9G  43% /mnt/kudo_2

You should now be able to change into the mount points and examine the filesystem.  Its probably best not to edit the filesystem as you may cause issues with the disk image.  At the very least, make a copy beforehand so you can revert later if you have issues.

`cd /mnt/kudo_1`

`ls -la`

    total 19940
    drwxr-xr-x  4 root root   16384 Dec 31  1969 .
    drwxr-xr-x 12 root root    4096 Dec 31 10:51 ..
    -rwxr-xr-x  1 root root   10825 May 30  2016 bcm2708-rpi-b.dtb
    -rwxr-xr-x  1 root root   11104 May 30  2016 bcm2708-rpi-b-plus.dtb
    -rwxr-xr-x  1 root root   10855 May 30  2016 bcm2708-rpi-cm.dtb
    -rwxr-xr-x  1 root root   12092 May 30  2016 bcm2709-rpi-2-b.dtb
    -rwxr-xr-x  1 root root   12866 May 30  2016 bcm2710-rpi-3-b.dtb
    -rwxr-xr-x  1 root root   17920 May 30  2016 bootcode.bin
    -rwxr-xr-x  1 root root     294 Jan 24  2015 cmdline-pi-tft.txt
    -rwxr-xr-x  1 root root     220 Jun  3  2015 cmdline.txt
    -rwxr-xr-x  1 root root     668 May 25  2017 config.txt
    -rwxr-xr-x  1 root root     666 May 25  2017 config.txt~
    -rwxr-xr-x  1 root root   18693 May 30  2016 COPYING.linux
    -rwxr-xr-x  1 root root    2496 May 30  2016 fixup_cd.dat
    -rwxr-xr-x  1 root root    6466 May 30  2016 fixup.dat
    -rwxr-xr-x  1 root root    9709 May 30  2016 fixup_db.dat
    -rwxr-xr-x  1 root root    9717 May 30  2016 fixup_x.dat
    -rwxr-xr-x  1 root root     137 Feb 16  2015 issue.txt
    -rwxr-xr-x  1 root root 4055172 May 30  2016 kernel7.img
    -rwxr-xr-x  1 root root 3964404 May 30  2016 kernel.img
    -rwxr-xr-x  1 root root    1494 May 30  2016 LICENCE.broadcom
    -rwxr-xr-x  1 root root   18974 Sep 25  2013 LICENSE.oracle
    -rwxr-xr-x  1 root root     743 Jan 24  2015 octopi.txt
    drwxr-xr-x  2 root root    8192 May 30  2016 overlays
    -rwxr-xr-x  1 root root  613624 May 30  2016 start_cd.elf
    -rwxr-xr-x  1 root root 4889352 May 30  2016 start_db.elf
    -rwxr-xr-x  1 root root 2740920 May 30  2016 start.elf
    -rwxr-xr-x  1 root root 3841544 May 30  2016 start_x.elf
    drwxr-xr-x  2 root root    8192 Jun 23  2016 System Volume Information

`cd /mnt/kudo_2`

`ls -la`

    total 120
    drwxr-xr-x  24 root root  4096 May 21  2018 .
    drwxr-xr-x  12 root root  4096 Dec 31 10:51 ..
    drwxr-xr-x   2 root root  4096 May 30  2016 bin
    drwxr-xr-x   2 root root  4096 Feb 15  2015 boot
    drwxr-xr-x   2 root root  4096 Apr 12  2015 build
    -rwxr-xr-x   1 root root  1345 Apr 12  2015 common.sh
    drwxr-xr-x   3 root root  4096 Feb 16  2015 dev
    drwxr-xr-x 111 root root 12288 Sep 12 12:09 etc
    drwxr-xr-x   4 root root  4096 Jan 24  2016 home
    drwxr-xr-x  12 root root  4096 Jun 30  2016 lib
    drwx------   2 root root 16384 Feb 15  2015 lost+found
    drwxr-xr-x   2 root root  4096 Nov  7  2015 media
    drwxr-xr-x   2 root root  4096 Jan 10  2015 mnt
    drwxr-xr-x   3 root root  4096 Apr 12  2015 opt
    drwxr-xr-x   2 root root  4096 Jan 10  2015 proc
    drwx------   3 root root  4096 Aug 10  2016 root
    drwxr-xr-x   9 root root  4096 Apr 12  2015 run
    drwxr-xr-x   2 root root  4096 Jun 30  2016 sbin
    drwxr-xr-x   2 root root  4096 Jun 20  2012 selinux
    drwxr-xr-x   2 root root  4096 Feb 15  2015 srv
    drwxr-xr-x   2 root root  4096 Oct 12  2013 sys
    drwxrwxrwt   4 root root  4096 Sep 12 11:17 tmp
    drwx------   4 root root  4096 Feb  2  2017 .Trash-0
    drwxr-xr-x  10 root root  4096 Feb 15  2015 usr
    drwxr-xr-x  11 root root  4096 Feb 16  2015 var

In the /mnt/kudo_1 or first partition of the image, there is a "octopi.txt" file.  This is what clued me into the premise that they're using a custom version of octoprint.  I'm not certain which release they're running but judging from the dates of the files, its at least a year out of date.

## Comparing with the current Octoprint image

I retrieved the current release of Octoprint from the octoprint website, unzipped the image file and mounted it.

`fdisk -l 2018-04-18-octopi-stretch-lite-0.15.1.img`

    Disk 2018-04-18-octopi-stretch-lite-0.15.1.img: 2 GiB, 2169504768 bytes, 4237314 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0xc7cb7e34

    Device                                     Boot Start     End Sectors  Size Id Type
    2018-04-18-octopi-stretch-lite-0.15.1.img1       8192   96453   88262 43.1M  c W95 FAT
    2018-04-18-octopi-stretch-lite-0.15.1.img2      98304 4237313 4139010    2G 83 Linux

`sudo mkdir -p /mnt/octo_1 /mnt/octo_2`

`sudo mount -o ro,loop,offset=4194304 2018-04-18-octopi-stretch-lite-0.15.1.img /mnt/octo_1`

`sudo mount -o ro,loop,offset=50331648 2018-04-18-octopi-stretch-lite-0.15.1.img /mnt/octo_2`

From there I can compare the OS release and the Octopi release.

`cat /mnt/kudo_1/debian_version`

    7.11

`cat /mnt/kudo_1/octopi_version`

    0.12.0

`cat /mnt/octo_2/etc/debian_version`


    9.4

`cat /mnt/octo_2/etc/octopi_version`

    0.15.1

Looks like the Kudo octopi release is 3 years old.

https://github.com/guysoft/OctoPi/releases/tag/0.12.0

The debian version (7.11) is from 2016.

https://www.debian.org/News/2016/2016060402

So its possible we could update the OS and the Octopi release.

In a prior edit I surmised that Kudo didn't know how to deal with the onboard wifi.  After examining the extensive .bash_history file in /home/pi, I am certain they knew how to use the onboard wifi nic.  I can only assume they chose not to use it because it was inside of the steel case and thus had a severe reduction in transmission power.


## Accessing the Bean locally from linux

To access the Bean with an RJ45 cat 5 ethernet cable, I configured my local ethernet device, installed a dhcp service, configured it, started it.  

In the notes below "^d" is shorthand for holding down the ctrl key and hitting "d".  That closes file inputs when you're copy and pasting code.


My default ethernet device is configured as follows:

`ifconfig eno1 inet 192.168.31.1 netmask 255.255.255.0 up`

I chose that netblock because running wireshark on the NIC captured data from the onboard raspberry pi where it was broadcasting on 192.168.31.56 looking for 192.168.31.1.

`sudo apt install isc-dhcp-server`

`cat > /etc/default/isc-dhcp-server`
    INTERFACES="eno1"
    ^d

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
