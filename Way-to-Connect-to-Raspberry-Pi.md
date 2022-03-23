# Share WIFI with Raspberry Pi

* Create a [WIFI hotspot](https://github.com/lakinduakash/linux-wifi-hotspot) on your laptop
  * The above link is for Linux. Check similar options for MAC OS & Windows.
  * NOTE: You should be sharing the WIFI you're using instead of sharing mobile data.
* Create:
  * SSID - "YourComputerName_ap"
  * Password - "YourPassword"
  * Wifi Interface - "choose the WIFI you're currently using - BU 802.1x?"
  * Internet Interface - docker0
* From the dropdown connected devices, find the IP addr
  * `ssh pi@IP_addr`
  * For our teams only, this makes the IP addrs dynamic
* Use the Pi!