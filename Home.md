**Docker Config Wifi over Bluetooth**

1. clone repo:<br>
*https://github.com/gtntdev/-WifiConfigViaBluetooth-Docker*

2. install docker and docker-compose:<br>
*https://dev.to/rohansawant/installing-docker-and-docker-compose-on-the-raspberry-pi-in-5-simple-steps-3mgl*

3. disable blueooth:<br>
`sudo ps aux | grep bluetooth` must result in no processes running.<br>
`sudo systemctl disable bluetooth`<br>
`sudo systemctl stop bluetooth`<br>
run `ps aux ..` command from above again and make sure no more process is running any more except the `... grep ...` process.

4. disable wifi:
`sudo ps aux | grep wpa` must result in no processes running.<br>
add *no hook* in `/etc/dhcpcd.conf` at the beginning of the file following:<br>
```
#custom_start
interface wlan0
        nohook wpa_supplicant
#custom_end
```
4.1 restart the dhcp service:<br> 
`sudo systemctl restart dhcpcd`<br>
`sudo systemctl disable wpa_supplicant`<br>
`sudo systemctl stop wpa_supplicant`

4.2 check if the wlan interface is softblocked:
`rfkill list all`.<br>
If it is enable it:
`rfkill unblock all`.

5. reboot and **double check** there are no more conflicting services running!<br>
If there is still a bluetooth process running it's necessary to mask the serivce `sudo systemctl mask bluetooth.service`

6. Edit the broadcast name of your bluetooth device [here](https://github.com/gtntdev/WifiConfigViaBluetooth-Docker/blob/main/WifiConfigViaBluetooth/bluetooth_agent/blue_auto_connect.sh) at line 6 to your needs (Default is: \\\'WifioverBT\\\' = WifioverBT).<br>

7. Edit the country wifi code in this [file](https://github.com/gtntdev/-WifiConfigViaBluetooth-Docker/blob/main/WifiConfigViaBluetooth/python_server/dev.py) at line 42 to your needs.<br>
build the image: `docker build -t gtntdev/debian-wifioverbt:1.0 .`.<br>
This may take some time...

8. start the container: `docker-compose up -d`

9. Optinal: when more devices are included, find Bluetooth Mac Address: `hcitool dev`<br>