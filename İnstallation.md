Welcome to the White-Door-Router-System wiki!
Thank you for your interesting.

WDRS is Linux based router system. For a now only support Banana Pi but you can compile this project for your own development board.

At first you need [win32 disk imager](https://sourceforge.net/projects/win32diskimager/) software to write router image to your storage device. Secondly you need some ssh client to access your router terminal. Currently WDRS doesn't have a web gui. İf you use pre compiled image you don't need anything but if you compile your own image you need good hand skills and some development applications (like busybox,buildroot). In this guide i will explain only pre build images.

Write router image to your sd card. 

![](https://www.dijitaller.com/wp-content/uploads/2016/01/16.jpg)

Change your local network configuration to 10.0.0.0/24 on Modem or Router to access WDRS via ssh. Mostly Router or Modem providers using 192.168.2.1/24 or 192.168.1.1/24 on local network. At current do not forget change router or modem ip address change your local network block you can disable DHCP server on your router or modem. For example if your modem ip address like 192.168.2.1 you can replace with 10.0.0.1 .

------