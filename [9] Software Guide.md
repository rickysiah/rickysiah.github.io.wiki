# Software Guide
- Please use the **config.txt** in the repository. By commenting out for any unused items when necessary.
- Installing the required dependenceis listed below
    ```
    sudo apt update && apt install -y build-essential gcc g++ gperf bison flex texinfo help2man make libncurses5-dev python3-dev autoconf automake libtool libtool-bin gawk wget bzip2 xz-utils unzip patch libstdc++6 rsync git
    ```
## UART0 for terminal debugging
- Connect a USB-TTL cable to P5 header.
- **GPIO14/GPIO15** (BCM code 14/15) is the device number for **ttyAMA0**.
  
---

## CM4 UART to RS485

- It is disabled by default. If you want to enable it, please modify the content in **config.txt**:
    ```
    sudo nano /boot/config.txt
    ```
    Added the following lines
     ```
    dtoverlay=uart3
    dtoverlay=uart5
    ```
- **GPIO4/GPIO5** (BCM code 4/5) is the device number for **ttyAMA1**.
- **GPIO12/GPIO13** (BCM code 12/13) is the device number for **ttyAMA3**.
- Only support **full auto RTS** control  
---

## USB to RS485
- Please add a description here

---

## RTC PCF85063A
- To enable I2C to connect to the RTC controller, you need to set the dtparam=i2c_vc=on configuration file. RTC is on i2c-10, address is 0x51 (7-bit address).

---

## Second SD Card
- Please add a description here

---

## SPI NOR Flash
- Please add a description here

---

## EERPOM
- Please add a description here

---

## TPM2.0 Secure Chip
- Please add a description here

---

## IO Expander
- Please add a description here
- Buzzer
---

## User Button and LEDs
- Please add a description here

---

## FAN Control
- Please add a description here

---

## CSI Camera
- Please add a description here

---

## DSI Display
- Please add a description here

---

## WIFI and BLE
- Please add a description here

---

## Mini PCIe for modem
- Please add a description here

---

## M.2 PCIe for NVMe
- Please add a description here

---