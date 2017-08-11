# Introduction

This wiki page provides information on Microchip's 802.11/BT Combo SoC ATWILC3000 and Atmel 802.11 SoC ATWILC1000 drivers. For more information, visit [ATWILC1000](http://www.microchip.com/wwwproducts/en/ATWILC1000) or [ATWILC3000](http://www.microchip.com/wwwproducts/en/ATWILC3000). The ATWILC1000 is a single chip IEEE 802.11 b/g/n fullMAC link controller, and ATWILC3000 is a single chip IEEE 802.11 b/g/n and Bluetooth 4.0 optimized for low power mobile applications. Enjoy the tutorials and useful information.

# Tutorials
* [WiFi](https://github.com/linux4wilc/driver/wiki/wifi)

## Download

Download the official release here: 

<https://github.com/linux4wilc/driver>

<https://github.com/linux4wilc/firmware>

The release candidates are also available in the following link.

For the kernel driver: `git clone https://github.com/atwilc3000/driver.git`

For the firmware: `git clone https://github.com/atwilc3000/firmware.git`

## Build
* Go to the wireless directory: `cd /kernel/drivers/wireless`

* Create the _atmel_ directory: `mkdir atmel`

* Place the wireless driver into the _atmel_ directory.

* Modify the **/wireless/Kconfig** to add wireless driver Kconfig.

```
# Add Atmel Kconfig 
source "drivers/net/wireless/atmel/Kconfig
```

* Modify the **/wireless/Makefile** to add wireless driver in the Kbuild.

```
# Add Atmel here
obj-$(CONFIG_ATMEL_SMARTCONNECT) += atmel/
```

* Configure the kernel with your favorite, for example, `make menuconfig`.

* Build the kernel.

For more practical information, refer to the specific platform [quick start guide](/atwilc3000/driver/wiki/quick-start-guide).