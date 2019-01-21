<https://github.com/kliment/Sprinter>

<https://github.com/grbl/grbl>


nnatsios nanodlp

Machine settings:

<https://pastebin.com/vC4k0gic>

Resin profile:

<https://pastebin.com/V1ipCwnK>

<https://drive.google.com/file/d/1e2FCYhbNnFaOmhq1BkwGvD9YgRqYNPCK/view?fbclid=IwAR14KSh7Qixj8Mol48gg4lgRdR65AsSpUX4GIIy-NUiYaM5PHq0zjeTQ_3w>


LS055R1SX04 screen

<https://www.aliexpress.com/item/High-Resolution-5-5-inch-2k-2560-1440-1440P-IPS-TFT-LCD-panel-screen-LS055R1SX04-for/32908361964.html?spm=a2g0s.12269583.0.0.75112412WjqS8Z&fbclid=IwAR3w1lBQdTfKCe7lsRo3V0F933dmpw29VPWqMIcxBkv62YU64mI4uG2P3RQ>

<https://www.aliexpress.com/item/High-Resolution-5-5-inch-2k-2560-1440-1440P-IPS-TFT-LCD-panel-screen-LS055R1SX04-for/32908361964.html>

<https://www.kudo3d.com/shop/bean-lcd-panel/?fbclid=IwAR15ae9dPzOh95tHmeAtbNrRd2fZi3PbJDhjlG3Q5adRYSAgIjfTuE0iO9Q>

<https://www.dropbox.com/s/3fmc8rmhjo30e51/Kudo3D_Firmware_Update_Manual_v1.0.pdf?dl=0>

<https://www.dropbox.com/s/ip16h077z7pdajg/Bean_mega2560_firmware_20181015.zip?dl=0>

Someone's SD card image

<https://drive.google.com/open?id=1dS2DkVGlHA9xqL9CaeGpc3h1F6701CHO>

There is a screw on top of the a4988. You can adjust it to increase the current.
The most important I’ve found is that the current on the motor driver is set to less than 1 amp (probably the 700-800mA range would be good). Measuring and setting the current is described at:

<https://www.youtube.com/watch?v=89BHS9hfSUk>

<https://www.myminifactory.com/object/3d-print-swirl-48774>

<https://forum.kudo3d.com/t/bean-resin-container-broke/1084/8>

<https://forum.kudo3d.com/t/bean-setup-parts-design/1195>

<https://forum.kudo3d.com/t/beans-resolution/1105/2>

Note that SLAcer.js displays the dot pitch to only 2 decimal places, rounded. The real dot pitch is 120.96 / 2560 = .04725, or 47.25 microns.

<https://github.com/foosel/netconnectd>

<https://github.com/jenssegers/RTL8188-hostapd>

Bean update ip target?  122.116.174.99 (not pingable, owned by hinet.net)

<https://forum.kudo3d.com/t/bean-autoupdate/1098/7>

Found it in the standard.py script

    def autoupdate(self):
      """
      Sends one or more gcode commands to the printer.
      """
      HOST = '122.116.174.99'
      DIRN = 'pub/mozilla.org/webtools'
      FILE = 'srclcd.zip'
      USER = '#######' (obfuscated intentionally)
      PASS = '#######' (obfuscated intentionally)
      myMAC = open('/sys/class/net/eth0/address').read()
      myMAC = myMAC.replace(":", "")
      self.sendlogcommand("AutoUpdate Begining ID:%s" % myMAC)

### Disassembly video
<https://www.youtube.com/watch?v=NakSrelJMDo>

## Marlin Arduino Mega 2560

### installing marlin firmware on ramps 1.4
<https://www.my-home-fab.de/en/documentations/reprap-firmware/installing-marlin-firmware-on-ramps-1.4/>

<https://solidutopia.com/marlin-firmware-user-guide-basic/>

<https://reprap.org/wiki/Marlin/>

<https://github.com/MarlinFirmware/Marlin/>

## why is this in the bean firmware bundle?

<http://thingm.com/products/blinkm/>
<https://blink1.thingm.com/>
<https://github.com/todbot/blink1/>


### ultrasonic dental scaler as a cutting tool for prints
<https://hackaday.com/2019/01/07/making-an-ultrasonic-cutter-for-post-processing-tiny-3d-prints/>

### power tests
```
I looks like the LEDs are about 80cm from the screen.

I did a quick power test with my kill-a-watt and at 120V the wattage was as follows.

5W initial idle state.
8W moving z-axis up 100mm.
40-44W during lamp exposure.
11W idle thereafter.
I used the test.zip to make the LEDs illuminate.
```

### glue parts
```
use a uv flashlight and some resin between parts to glue them together
```

### taavi vesk comments
```
Taavi Vesk After about 30 prints, the tempered glass upon the screen began collecting warm air from long prints, causing holes in prints. I tried removing the bubbles, but the glass will not stick normally, so i had to order some new. So don't start blaming broken screen with dark spots until you are sure that the screen is actually gone bad. Don't forget to clean VAT if you think your print has a piece missing. Oh an check if your power jack is tight, mine wasn't, so when I tried to tighten, bad soldering and loose wires happened.
```


<https://github.com/Photonsters/anycubic-photon-docs>

<https://github.com/altLab/photon-resin-calibration>