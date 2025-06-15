## 1. Install the Software Development Kit (SDK) on the host machine for application development

>Follow the Yocto repository suitable for the target device to generate the SDK and install it on the host machine.

   | Yocto Repository | Targets |
   | :--- | :--- |
   | [meta-calixto-nxp](https://github.com/eaglelinuxplatform/meta-calixto-nxp) | i.MX93 Versa, i.MX6ULL Versa, i.MX6ULL Tiny, i.MX6ULL Stamp |
   | [meta-calixto-rz](https://github.com/eaglelinuxplatform/meta-calixto-rz) | RZ/G2L Versa, RZ/V2L Versa, RZ/G2L Optima, RZ/V2L Optima, RZ/G2UL Tiny | 
   | [meta-calixto-ti](https://github.com/eaglelinuxplatform/meta-calixto-ti) | AM335x Versa NXT, AM335x Stamp, AM335x Stamp NXT, AM335x Tiny, AM335x Tiny NXT | 
     

## 2. Install Eclipse on Host machine

>Download Eclipse version 2025-03 Tarball from the website

  * [Eclipse_2025-03](https://www.eclipse.org/downloads/packages/release/2025-03/r)

>Create a directory to extract the Tarball

    mkdir -P /home/${USER}/eclipse_installer
>
    cd /home/${USER}/eclipse_installer

>Extract the Eclipse Tarball to the created directory
   
    tar xfvp /home/${USER}/Downloads/eclipse-inst-jre-linux64.tar.gz -C .

>Run the eclipse installer

    ./eclipse-inst
             
>Choose **Eclipse IDE for C/C++ Developers** and click **Install**.

<img src="https://github.com/user-attachments/assets/73844cb3-5714-4dde-99cf-57473d858d73" width="600"/><br>

>Select the **Installation Folder** and **Accept** the user agreement to finish the installation.
    
## 3. Open Eclipse IDE

>Open Terminal and setup the toolchain
    
    source <SDK_PATH>/environment-setup-<ARCH>-poky-linux

>[!Note] 
>SDK_PATH refers to the directory where the SDK is installed. ARCH denotes the target architecture and can typically be found within the installed SDK folder.

>Launch Eclipse IDE from the same Terminal window

    cd ./<ECLIPSE_INSTALLED_PATH>/eclipse

>[!Note] 
>ECLIPSE_INSTALLED_PATH refers to the directory where the eclipse is installed.


## 4. Install Yocto Plugin on Eclipse IDE

>Yocto generated images will be in the following directory   

    ls /home/${USER}/calixto-yocto-bsp/<build_dir>/tmp/deploy/images/<machine> 

## 5. Booting

>Check whether following images are in the **Output Image Location** :
  
   | Components | Images |
   | :--- | :--- |
   | Example of **Bootloader** | `u-boot-sd-2024.04-r0.imx` |
   | Example of **kernel**     | `zImage--6.6.52+git0+6922991185-r0-imx6ull-tiny512-20250409052808` | 
   | Example of **dtb**        | `imx6ull-calixto-tiny.dtb` |
   | Example of **rootfs**     | `core-image-minimal-imx6ull-tiny512.rootfs-20250409052808.tar.zst` |  

## 6. SD Card preparation

>Follow the steps described in the link to create bootable SD Card for IMX6ULL TINY SOM
- [IMX6ULL TINY SOM - SD Card Creation](https://github.com/eaglelinuxplatform/meta-calixto-nxp/wiki/sd%E2%80%90card%E2%80%90creation%E2%80%90imx6ull)

## 7. **Board power up and booting**
 
   * Insert **SD Card** on SD card **J11** connector  
 
   * Connect **12V DC** power supply to **J5** connector

   * Connect **USB to Serial** converter to **J13** connector
 
## 8. **Root File System Login details**
      
  | Root Username | root |
  | :---: | :--: |


***
