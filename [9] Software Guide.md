# Software Guide

## CM4 UART to RS485

- It is closed by default. If you want to open it, you need to add content in **config.txt**:
    ```
    sudo nano /boot/config.txt
    ```
    Added the following lines
     ```
    dtoverlay=uart3
    dtoverlay=uart5
    ```
- **GPIO4/GPIO5** (BCM code 4/5) will be device number **ttyAMA1**.
- **GPIO12/GPIO13** (BCM code 12/13) will be device number **ttyAMA3**.  
---

## USB to RS485
- Please add a description here

---

## RTC PCF85063A
- To enable I2C to connect to the RTC controller, you need to set the dtparam=i2c_vc=on configuration file. RTC is on i2c-10, address is 0x51 (7-bit address).

---