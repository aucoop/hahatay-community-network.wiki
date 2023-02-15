Reference video: _How to build a Raspberry Pi NAS_ ([Video](https://www.youtube.com/watch?v=gyMpI8csWis))

## What do we need?
* Raspberry Pi (ours Pi 3B+, with USB 2.0)
* MicroSD
* Hard Disks to make the NAS
* Ethernet cable (optional)
> We used HDD Disks that needed an external power source because the Raspberry only can provide 1.2 A, and we needed more. We used a Dell docker to connect the disks. 
## Download Raspberry Pi Imager
1. Open the App and select the Choose OS
<img src="https://user-images.githubusercontent.com/26599092/219011119-8eba9780-44cf-430c-8d65-6a8e21b36a82.png" width="300" height="225">

2. Select other software 

<img src="https://user-images.githubusercontent.com/26599092/219011258-e2b27f61-253c-4b6d-acec-12757eb43d17.png" width="300" height="225">

3. Select the Raspberry Pi OS Lite

<img src="https://user-images.githubusercontent.com/26599092/219010886-fd4e6aa7-cb45-4b1a-96b2-17ee194aa89c.png" width="300" height="225">

4. Connect a MicroSD to your computer and choose it as generic storage.
5. Configure in Advanced options the possibility to connect via SSH, you can change the name of the Raspberry and the user if you want to.
<img src="https://user-images.githubusercontent.com/26599092/219015303-5800c878-c837-4b32-a28a-1f821f3e9238.png" width="600" height="450">

6. Select Write
## Connect to the Raspberry via SSH
The first thing is to connect to your home router and see the IP dress assigned to the Raspberry. Launch the terminal and connect to the Raspberry via SSH.
```bash
ssh user_name@IP_adress
```
If everything is correct the terminal will ask you _(...)Are you sure you want to continue connecting?_. Say yes and press return. Then you will be asked to put the password of the Raspberry that was configured in point 5 of last section.
Once you have put the password you will be logged in!
To make sure everything is updated, we can run:
```bash
sudo apt update && sudo apt upgrade
```
This command updates the repositories and installs all the available updated.
## Install OpenMediaVault
This will be the NAS software.
We recommend to do the installation connected to the router with an Ethernet cable. We did it first with wifi and the installation was cut in the middle of the process due to connection loss.

The installation process demands sudo utilization.
To download and execute the script you can use either wget or curl, feel free to use what you prefer!

_wget script_
```bash
sudo wget -O - https://github.com/OpenMediaVault-Plugin-Developers/installScript/raw/master/install | sudo bash
```
_curl script_
```bash
sudo curl -sSL https://github.com/OpenMediaVault-Plugin-Developers/installScript/raw/master/install | sudo bash
```
Once the installation is over, you can open your usual web browser and log in into the IP address. You will see the interface of OpenMediaVault

