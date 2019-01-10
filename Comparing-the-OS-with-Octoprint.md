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

I found a link to the name of the 0.12.0 version of Octoprint here:

2015-05-05-octopi-wheezy-0.12.0-2015-06-29.zip

https://plus.google.com/+GuySheffer/posts/eckRcDdczL2

Using that, I found this archive of Octoprint releases:

http://ftp.jaist.ac.jp/pub/raspberrypi/raspbian/images/


I'm downloading that release and will compare the two images.

That wasn't the image.  Taking a guess, I looked up when 0.13.0 was released and chose the image just prior to that release:

2016-03-18-raspbian-jessie.img

This image appears to be the correct one.  I did a long listing of the first partition filesystem and the dates and filesizes are identical.  I'm going to assume this was the release they built the Bean on.

    $ cd /mnt/octo_1
    $ strings kernel.img |grep inux
    Uncompressing Linux...
    DTOKLinux version 4.1.19+ (dc4@dc4-XPS13-9333) (gcc version 4.9.3 (crosstool-NG crosstool-ng-1.22.0-88-g8460611) ) #858 Tue Mar 15 15:52:03 GMT 2016

    $ cd /mnt/kudo_1/
    $ strings kernel.img |grep inux
    Uncompressing Linux...
    DTOKLinux version 4.1.19+ (dc4@dc4-XPS13-9333) (gcc version 4.9.3 (crosstool-NG crosstool-ng-1.22.0-88-g8460611) ) #858 Tue Mar 15 15:52:03 GMT 2016


Unfortunately they seem to have started with an older Octoprint release and built on top of it.  Several times by the looks of it.  There are thousands of differences between the files on the Octoprint vs. Kudo images.

I'm going to focus on the /home/pi/.bash_history file on the kudo image and see if I can sort out what they did.


They've blacklisted some broadcom wifi and bluetooth kernel modules for some reason.

https://wireless.wiki.kernel.org/en/users/drivers/brcm80211

    $ cat etc/modprobe.d/raspi-blacklist.conf
    #wifi
    blacklist brcmfmac     <--- broadcom wifi
    blacklist brcmutil     <--- broadcom brcm80211 wifi
    #bt
    blacklist btbcm        <--- broadcom bluetooth
    blacklist hci_uart     <--- generic bluetooth

    $ cat etc/modprobe.d/disable_rpi3_wifi_bt.conf
    ##wifi
    blacklist brcmfmac
    blacklist brcmutil
    ##bt
    blacklist btbcm
    blacklist hci_uart

They've updated the /boot/config.txt.  Looks like they've changed the HDMI parameters, overclocked the cpu, and some other tweaks.

    hdmi_force_hotplug=1

    hdmi_ignore_edid=0xa5000080

    disable_overscan=1
    #framebuffer_depth=24
    #gpu_mem=192
    #framebuffer_ignore_alpha=1
    #start_x=1

    #hdmi_cvt=1440 2560 49
    hdmi_group=2
    hdmi_mode=87
    hdmi_pixel_freq_limit=400000000
    #hvs_priority=0x32ff
    max_framebuffer_width=2560
    max_framebuffer_height=2560
    framebuffer_width=1440
    framebuffer_height=2560
    config_hdmi_boost=4
    hdmi_timings=1440 0 60 10 35 2560 0 4 1 3 0 0 0 50 0 198378000 0

    #hdmi_cvt 2560 1440 50


    #uncomment to overclock the arm. 700 MHz is the default.
    arm_freq=1000

    # enable raspicam
    dtoverlay=sdhost
    start_x=0
    gpu_mem=256
    core_freq=500
    sdram_freq=500
    over_voltage=2
    avoid_warnings=1
    max_usb_current=1

Maxchen?   maxchen <maxchen@ms2.hinet.net> 2015
hinet: Chunghwa Telecom Data Communication Branch Address: 24 hours free service call, No. 21, Section 1, Xinyi Road, Taipei City, China Tel: 0800-080-412

Max has edited these files which I think are the kudo printer utils in python.

    /home/pi/OctoPrint/src/octoprint/printer
    -rwxrwxrwx 1 root root  2106 Sep 11 07:44 estimation.py
    -rwxrwxrwx 1 root root   173 Sep 11 07:44 ftptest.py
    -rwxrwxrwx 1 root root 14974 Sep 11 07:44 __init__.py
    -rwxrwxrwx 1 root root 11444 Sep 11 07:44 profile.py
    -rwxrwxrwx 1 root root 70019 Sep 11 07:44 standard.py     <----maxchen
    -rwxrwxrwx 1 root root   127 Sep 11 07:44 test.py

/etc/rc.local has been edited

    #!/bin/sh -e
    #
    # rc.local
    #
    # This script is executed at the end of each multiuser runlevel.
    # Make sure that the script will "" on success or any other
    # value on error.
    #
    # In order to enable or disable this script just change the execution
    # bits.
    #
    # By default this script does nothing.

    # Print the IP address
    #sudo wifi autoconnect
    #sudo wifi autoconnect
    _IP=$(hostname -I) || true
    if [ "$_IP" ]; then
      printf "My IP address is %s\n" "$_IP"
    fi


    /home/pi/scripts/genCert
    #sudo -u pi /home/pi/scripts/webcamDaemon &

    /usr/local/sbin/haproxy -f /etc/haproxy/haproxy.cfg
    cd /home/pi
    sudo -u root /home/pi/OctoPrint/run --iknowwhatimdoing &
    #su -s /bin/bash -c startx pi&
    exit 0

user pi added to several groups

    $ grep pi etc/group
    adm:x:4:pi
    tty:x:5:pi
    dialout:x:20:pi
    cdrom:x:24:pi
    sudo:x:27:pi
    audio:x:29:pi
    video:x:44:pi
    plugdev:x:46:pi
    games:x:60:pi
    users:x:100:pi
    pi:x:1000:
    netdev:x:105:pi
    input:x:999:pi
    spi:x:1002:pi
    gpio:x:1003:pi
    console:x:113:pi

Also modified these files:

    /home/pi/OctoPrint/src/octoprint/static/js/app/viewmodels/printerset.js
    /home/pi/OctoPrint/src/octoprint/static/js/app/viewmodels/control.js

Interestingly, the disk image from Frankincell is nearly identical but has some differences.  I noticed that my /var/log/wtmp and his /var/log/wtmp.1 are identical but my wtmp.1 is much longer and contains a variety of logins that his does not.  I suspect that his Bean rotated the wtmp file and discarded the data which mine retained.

Other differences are in the various log files and some files in /home/pi have a different timestamp.  Nothing of too much worth.


2019-01-09

I removed the blacklisting configuration for the broadcom wifi/bluetooth chips and rebooted the system.  The pi does not come up with a wlan0 interface afterwards.

An lsmod does show the brcmfutil module loaded now so I suspect the proper drivers are being loaded.  Kudo must have removed the configuration in some additional way.   I'm downloading the current Raspbian lite to test it on the pi.

Raspbian Stretch Lite (2018-11-13) works fine on the Bean.  Wifi works well, even with the case closed.
I cannot figure out exactly what Kudo did to break the version of Raspbian on the Bean but I have a pure copy of the image to compare with.

Following the steps on the following url had identical results with the Bean, i.e. no wlan0 device.
<https://ask.fedoraproject.org/en/question/130550/after-upgrade-raspberry-pi-3-b-lost-wifi-device/>

I've disconnected the HDMI cable internally while testing all of this, just to keep the UV LEDs from being used.