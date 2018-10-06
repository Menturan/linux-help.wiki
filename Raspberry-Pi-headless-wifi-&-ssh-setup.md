These instructions assumes that you are using Raspbian Stretch. 

Start by inserting/mounting your Raspbian-sd-card to your computer. 

# Wifi
Navigate to the filesystem-partition of you sd-card and modify the `etc/wpa_supplicant/wpa_supplicant.conf` by adding the following:
```
ctrlinterface=DIR=/var/run/wpasupplicant
GROUP=netdev
update_config=1
country=My-two-letter-country-code

network={
  ssid="Your network SSID"
  psk="Your WPA/WPA2 security key"
  key_mgmt=WPA-PSK
}
```
[Find out your country code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements)
# Activate SSH

Go to the boot-partition of you sd-card. NOT your own filesystem /boot!
Create an empty file called `ssh`.
```
touch boot/ssh
```