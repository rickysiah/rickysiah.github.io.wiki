# Software Setup

- Raspberry Pi has an official document about [flash an image](https://www.raspberrypi.com/documentation/computers/compute-module.html#flash-an-image-to-a-compute-module) into the internal eMMC of the CM4.
- Please connect **micro USB Type-B cable** from your PC to CN5, and Force **RPIBOOT** when shorted 1-2 pins at P8. Then follow by a **RESET** or power cycle the board.

## For Windows Steps
1. Download the **rpiboot setup installer** by click [this link](https://github.com/raspberrypi/usbboot/raw/master/win32/rpiboot_setup.exe) to install the necessary drivers and the boot tool
2. Windows will now find the hardware and install the necessary drivers.
3. Search for **rpiboot** tool that we installed before and open it
4. Open file explorer and you will see the eMMC of the Computer Module 4 shown as a USB mass storage device
5. Download **Raspberry Pi Imager** software from [this link](https://www.raspberrypi.org/software/)
6. Open Raspberry Pi Imager software
![RPI_Imager](https://github.com/rickysiah/rickysiah.github.io/blob/main/wiki_pics/OS-select.png)
7. Press CTRL + SHIFT + X on the keyboard to open Advanced options window. Here you can set a hostname, enable SSH, set a password, configure wifi, set locale settings and more
![RPI_Advanced](https://github.com/rickysiah/rickysiah.github.io/blob/main/wiki_pics/rpi-imager-advanced.png)
8. Click **CHOOSE OS** and select your preferred OS. By default we used the latest **32-bit Raspberry Pi OS**
![RPI_OS](https://github.com/rickysiah/rickysiah.github.io/blob/main/wiki_pics/OS-select.png)

    > NOTE: You can select other OS such as 64-bit Ubuntu by navigating into Other general purpose OS

9. Click **CHOOSE STORAGE** and select the connected eMMC drive. Finally click **WRITE** and wait for a few minutes until the flashing process is complete.
![RPI_Final](https://github.com/rickysiah/rickysiah.github.io/blob/main/wiki_pics/RPI_Imager_Final.png)
10. Turn of the power. Next removed the USB cable and jumper from 1-2 pins at P8 so that the **RPIBOOT** can switch back to the original operation mode and finally, power up the board.

## For Linux Steps
We will use Git to obtain the **rpiboot** source code, so make sure Git is installed

1. Open a **Terminal** window and type the following to update the packages list

    ```
    sudo apt-get update
    ```
2. Install Git by the following command
    ```
    sudo apt install git pkg-config make gcc libusb-1.0-0-dev
    ```
3. Git might produce an error if the date is not set properly. Type the following to correct this
    ```
    sudo date MMDDhhmm
    ```
    > NOTE: Where **MM** is the month, **DD** is the date, and hh and mm are hours and minutes respectively.
4. Clone the usbboot tool repository, and then build and install the usbboot tool
    ```
    git clone --depth=1 https://github.com/raspberrypi/usbboot
    cd usbboot
    make
    ```
5. Run the usbboot tool and it will wait for a connection
    ```
    sudo ./rpiboot
    ```
6. Refer to the Windows Step from #5

## For CM4 Lite version
If your CM4 board is the Lite version **without eMMC** and you can to use a Micro SD card, we recommended you write images with an SD card reader.
> NOTE: Please contact the technical suppport if you need such lite version for the development
1. Download the newest **Raspberry Pi image** from [Raspberry Pi Website](https://www.raspberrypi.org/downloads/raspberry-pi-os/)
2. Connect your Micro SD card to the host PC with the card reader
3. Format the Micro SD card (the portable disk) by [SDFormatter](https://www.sdcard.org/downloads/formatter/)
4. Write the Raspberry Pi image to the Sd card by [Win32DiskImager](https://win32diskimager.org/), choose the image file, and click **WRITE** to start. It may prompt you to format the CM4 again after writing, just ignore it.
5. After writing, a disk named **BOOT** is recognized, go into the disk and modify the ***config.txt*** file. Add the line to the file:
   ```
   dtoverlay=dwc2,dr_mode=host
   ```
6. To finish, eject the **BOOT** disk from the host PC. Ensure your board remained power OFF before inserting the Micro SD card onto the board. Power up the board to continue your development
