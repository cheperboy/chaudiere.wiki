
# Installation
1. Format SD card FAT32
2. Download [Raspbian](https://www.raspberrypi.org/downloads/raspbian/)image
3. Flash image with [Etcher](https://www.balena.io/etcher/)

# Wifi setup before first boot
[help](https://howchoo.com/g/ndy1zte2yjn/how-to-set-up-wifi-on-your-raspberry-pi-without-ethernet)

From Windows PC with Notepad++ in SD card in partition “boot”
Create file `boot/wpa_supplicant.conf` 
(Raspbian will move it in `/etc/wpa_supplicant/` when the system is booted)
In Notepad++“Edit” > “EOL Conversion” > “UNIX/OSX Format”. “UNIX” is then shown in the status bar.
Add content:
```ruby
country=FR # Your 2-digit country code
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
network={
    ssid="YOUR_NETWORK_NAME"
    psk="YOUR_PASSWORD"
    key_mgmt=WPA-PSK
}
```
