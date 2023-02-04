## Getting Stuff Ready 

First you will need to buy a USB - Serial adapter. I just bought a cheap one in amazon and did the job. Don't forget also to buy jumper cables and pins.

![image](https://user-images.githubusercontent.com/42917235/216757620-2832b290-01e6-49ff-bc4f-bcdd268d0552.png)


Once having all the needed material, leave the router's case by unscreweing the screws behind. The screws are hidden behind a sticker, it took me a while to realise that. 

After that, cut four pins and fit them into the holes of the picture:

TODO

Then connect only the following:

* `GND` of the router on the `GND` of the USB adapter
* `TX` of the router on the `RX` of the router
* `RX` of the router on the `TX` of the USB adapter

Now, start a serial session using `screen` or something similar:

```bash
sudo screen /dev/ttyUSB0 115200,cs8,-parenb,-cstopb,-hupcl
```

### Caveats about using the serial TTY

The quickest way to get the serial console is to cut 5 pins, and make it fit the five holes of the PCB, like in the picture:

TODO

Now, it's ideal to sold the pins into the PCB, but is not necessary. Just by pressing with a finger is enought to have proper serial communication.

TODO

And, do not worry. This is safe. The serial port is only used for telling the bootloader to enter in mode "TFTP Recovery". Transference of the firmware is done via the network.

## Installation

Next step is to verify that we can see the bootloader. Then, we will try to stop the load of the kernel by typing `4`. 

Now, in order to install OpenWrtm, you need to follow instructions from `E5400`. Let's see them step by step:

1. *Connect to UART, use LF as EOL (not (CRLF)*  
With the `screen` command of the above, that shouldn't be an issue.

2. *Set an IP address*  
In this step, you will configure in the U-Boot the IP address of the TFTP client (the router) and the server (your computer). The client will ask fot a bootable file and the server will provide that file to the router (*openwrt-ramips...intramfs-kernel.bin*). However, before making that changes, maybe it make sense to run the `printenv` command and check which defaut values are already configured. In this documentation I'll change the addresses to make it more complete.

2.1. *Press 4 During Boot*  
Right after the router starts bouting, immediately press `4` key for stopping the proces. U-Boot will cancel the load of the OS and it will show a "prompt" indicating that you can interact with the router.

2.2. Set server TFTP IP

Run the following command:

```bash
setenv serverip 192.168.1.2
```

2.3. Set client IP

Run the following command:

```bash
setenv ipaddr 192.168.1.1
```

2.4. Indicate the name of the bootable file

Run the following command:

```bash
setenv bootfile owrt.bin
```

With that we specify the name of the file that the TFTP client (the router) will ask the TFTP server of your computer. Whatever name is valid, just make sure that the name here matches the name in the file of the TFTP server.

2.5. Save configuration

Run the following command:

```bash
saveenv
```

2.6. Reboot the router

Run the following command to start the reboot:

```bash
reset
```

3. *Load OpenWrt kernel image from TFTP.*  
In this step is assumed that a TFTP server is running in your computer, listening to the `serverip` address you previously set, and serving the `owrt.bin` file that you have defined with the `bootfile` parameter. To have a TFTP server up and running, see this tutorial about [setting a TFTP server with Linux](todo).

3.1. Press `1` key during boot.  

  * That will interrupt the startup process of U-Boot and start the TFTP client from the router.
  * Now, router will ask for temporal IP addresses, but you should have already configured them via serial before. So you just need to press enter.

4. *Boot into OpenWrt and perform sysupgrade with sysupgrade image*

If everything went fine, the TFTP client from the router will obtain the file from the TFTP of your computer, will copy it into his RAM memory and will start the OS from there. 

---

**Important: Until that point all the operations are not destructive. If the router reboots or anything happens, you will still having the original firmware**

----

If OpenWrt started fine, you should be able to log in via ssh:

```bash
sssh 192.168.1.1 # No password is needed
```

At that point, you can overwrite factory firmware and install definetelly OpenWrt using the `sysupgrade` tool. What we loaded was the *initramfs* firmware version. This version provides the Linux kernel and a bare-minimum OS (e.g., without web interface) that is loaded into the RAM memory, without write into flash memory. Be sure that you have used this image, and not others, in order to load it via TFTP. If you load other images, U-Boot will not be able to load them. The *initramfs* images can be downloaded from ... TODO

Now, from the TFTP server machine run:

```bash
scp sysupgrade.bin root@192.168.1.1:/root
```

That will copy the image that will install the OS definetelly. Finally, to install OpenWrt run:

```bash
sysupgrade -n -v /root/sysupgrade.bin
```

## After Installation

## Installing LuCI (GUI)

Since this is a snapshot version, the graphical interface does not come installed by default. To do so, follow [this simple tutorial to have it running](https://openwrt.org/docs/guide-user/luci/luci.essentials).

### Mesh Networks

* Very good Tutorial to understand and deploy mesh networks with OpenWrt: [Video](https://www.youtube.com/watch?v=vVoZppb_FR0)
  * **[UNTESTED]** Repo for automating steps shown in the video by using bash scripts: [Github repo](https://github.com/onemarcfifty/openwrt-mesh) 