## nanoBean tests

### The image
I've taken the default <a href="https://www.nanodlp.com/nanodlp.zip">nanoDlp.zip</a> download from <a href="http://www.nanodlp.com">nanodlp</a>, extracted it to an 8GB microSD card and booted it.

Once started, I connected the ethernet cable to my laptop, started up a dhcpd service and I was able to ssh over to it (pi/raspberry). In the /boot partition, I modified the nanodlp-wifi.txt file to include my wifi setup.

```
ssh pi@192.168.1.100
<enter password>
sudo bash
cd /boot
nano nanodlp-wifi.txt
```

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

## Uncomment the following section to setup wifi connection
## You can have more than one wifi network
network={
   ssid="Wifi Name/SSID"
   psk="Password"
}
```

I saved that file and rebooted.  

```
sync
sync
sync
reboot
```

I then logged into my wifi router and found that the Kudo3dBean was listed in my network map.  I unplugged the ethernet cable and connected to the webpage.

<img width=640 src="https://github.com/dannen/kudo3dbean/blob/master/images/nanoBean_top.png">

I followed Nikos' <a href="https://github.com/NNatsios/nanoBean/blob/nanoBean/NanoBean%20Conversion%20guide%20V1.1.pdf">instructions</a> from his <a href="https://github.com/NNatsios/nanoBean">github page</a>

I grabbed the <a href="https://github.com/NNatsios/nanoBean/blob/nanoBean/setup_nanobean_2018-12-02.json">setup_nanobean_2018-12-02.json</a> Bean configuration and applied it as per the instructions.

Then I grabbed the three <a href="https://github.com/NNatsios/nanoBean/tree/nanoBean/Resin%20Profiles">resin profiles</a> and applied them as per the instructions.

I noticed at the top right corner that an update was available to nanoDLP so I clicked it and let the software upgrade itself.  I then rebooted the host and reconnected.

I haven't updated the Arduino Mega 2560 yet with the modified <a href="https://github.com/NNatsios/nanoBean/blob/nanoBean/Marlin20180108/Marlin_main.cpp">Marlin_main.cpp</a> file but I'll do that soon.

Everything seems to be functional so far.

---

## Imaging a working system

Now that I am certain everything works as I'd like it, I shut everything down, removed the microSD card, and placed it in an sd card reader on my linux box.  The partitions mounted automatically so I was able to change into the /boot partition and edit the nanodlp-wifi.txt file to be generic, removing my information.

I looked around and found the machine and resin profiles in /home/pi/printer/db.  They matched what I'd uploaded earlier from Nikos' github.

```
db/machine.json
db/profiles.json
```


Then I went into /var/log and zero'd out all of the log files.  We don't really need old logs so this will save space.  I then went into /boot and /rootfs respectively and created a "remove" file containing nothing but zeros in order to erase all of the empty disk space.  This should make everything compress nicely.

I dug around a bit to make sure any of my personal information (wifi creds) were no longer on the filesystem and then I umounted both partitions.

Using the command "fdisk -l /dev/sdc" I probed the microSD card for the partition locations and size.  Based on that output, I executed the following command to create and iso from the microSD card.

```
dd if=/dev/sdc bs=4k of=/media/nanobean.iso bs=512 count=3911680 conv=sparse
```
The block count on the card was 512 and the ending sector of the rootfs partition was 3911679 so I added 1 to that and created the disk image slightly larger than the contents of the disk.  I didn't care about any empty space on the microSD card because I had not yet expanded the disk space on the card.  The conv=sparse option told dd to ignore any sectors on the image with zeros in them.

Then I executed "zip nanobean.iso.zip nanobean.iso".  This took the image down from ~1.2GB to 458MB.

I've uploaded the image to google drive here:
<https://drive.google.com/open?id=1AFeZXlocqfSGn6ymTqyJt_zKQE08Wy33>nanodlp.iso.zip</a>

I've created an md5sum checksum file to make sure you get the exact, complete image.  It is stored in the kudo3dbean github files folder and available here:
<https://github.com/dannen/kudo3dbean/blob/master/files/nanoBean.iso.zip.md5sum>

Issue the following command (in *nix) to verify your image
```
md5sum nanodlp.iso.zip
```

Your output should match the checksum above.

In case you'd like to verify that there are no viruses or malware on the image, I've checked it against virustotal.  You can read the results here:
<https://www.virustotal.com/en/url/3295df9ad9221deeb692650dd061528a6b869a4623cee5cedd58adaa179e6dca/analysis/1547692445/?>


---

## Installing it

I use unix so I took a new microSD card, installed it in my card reader, and plugged that into my linux box.  I ran "gparted /dev/sdc" and erased all partition information on that card.  I issued the following command to extract the image from the zip file onto my microSD card.

```
unzip nanodlp.iso.zip
dd if=./nanodlp.iso of=/dev/sdc
```

Afterwards, I took the card out of the reader, put it back into the reader, and linux automounted the /boot and /rootfs partitions under my /media partition.  I changed into /boot, edited the nanodlp-wifi.txt, put my SSID and credentials back into the file, and saved the file.  I unmounted both partitions, removed the card from my reader, installed it in the RaspberryPi in my kudo3dBean and powered on the Bean.  Everything worked.  I could see the Bean on the wifi network and I could talk to the nanodlp web interface on the Bean.

---

## Disclaimer

I take no personal responsibility for your hardware if you use this image.  Everything you do is on you, not me.   That said, this image is a complete, working nanodlp (nanoBean) installation that was updated as of 2019-01-16.

You will need to update your Arduino Mega 2560 as per Nikos' instructions to enable your Kudo3dBean to print properly.