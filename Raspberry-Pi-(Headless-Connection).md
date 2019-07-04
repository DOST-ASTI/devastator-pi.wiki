## Headless Raspberry Pi Setup via Wifi

***

1. Download Raspbian Lite from the [Raspbian Website](https://www.raspberrypi.org/downloads/raspbian/). 
    
###### Note: This project was tested against Raspbian Stretch, however the latest stable release Raspbian Buster should also work.

2. Install the image on an SD Card. You can find the relevant detailed instructions [here](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)

3. Add an 'ssh' file (without extensions) on the boot folder of the SD card.

4. Create a new file `wpa_supplicant.conf` on the boot folder with the following contents. 

```
update_config=1
ctrl_interface=/var/run/wpa_supplicant

network={
    scan_ssid=1
    ssid="YOUR_NETWORK_NAME"
    psk="YOUR_PASSWORD"
    key_mgmt=WPA-PSK
}
```
5. Find the ip address of your PI. You can find this in your Router’s DHCP lease allocation table. If you do not have access to your router's settings. You can opt for third party software such as [fing](https://www.fing.com/) to show you the ip address of your raspberry pi. 

6. In your workstation PC with ssh installed. Access the raspberry-pi using the default credentials:
```
username:pi
password:raspberry
```

7. You can now configure the raspberry-pi to your liking!
