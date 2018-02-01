# Wifi
In `/etc/wpa_supplicant/wpa_supplicant.conf` modify and add the following:
```
ctrlinterface=DIR=/var/run/wpasupplicant
GROUP=netdev
update_config=1
country=SE

network={
  ssid="Your network SSID"
  psk="Your WPA/WPA2 security key"
  key_mgmt=WPA-PSK
}
```
# Activate SSH

Go to the boot-partition of you raspbian sd-card. NOT /boot!
Create an empty file called `ssh`.
```
touch boot/ssh
```