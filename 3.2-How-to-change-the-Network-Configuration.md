The network configuration is contained in the files:“/etc/network/interfaces” and “etc/wpa_supplicant.conf” files. To define a new configuration modify those files.
For example, the wireless IP address is contained in the first file, which can be opened in the Odroid with:

     $ vim /etc/network/interfaces

If you want to change the default wireless IP address from  192.168.43.102 to the new address (192.168.43.103) the new line should read:

    iface wlan0 inet static
       address 192.168.43.103


Save the file and reset the Odroid. From now on you can connect to the car using the Android APP and the new wireless IP address.

Save the file and reset the Odroid. From now on you can connect to the car using the Android APP and the new wireless IP address.
To change the wireless hotspot name, open the second file.
      $ vim etc/wpa_supplicant.conf
and change the network settings.  The current settings are:

      network={
        ssid="ROS"
        key_mgmt=WPA-PSK
        psk="elfmeter"
      }
