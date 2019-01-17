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


