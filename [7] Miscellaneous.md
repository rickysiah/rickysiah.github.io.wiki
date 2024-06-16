# Miscellaneous Hardware

## I2C Device & Address

1. 2 devices mounted on I2C1 bus (GPIO2 and GPIO3), which are RTC and ADC.
2. This RTC (PCF85063A) is optimized for low power consumption. A programmable clock output, interrupt output, and voltage-low detector, century flag, alarm and timer functions are also provided. All addresses and data are transferred serially via a 2-wire bidirectional I2C-bus. Maximum bus speed is 400 kbit/s. it also provides year, month, day, weekday, hours, minutes, and seconds based on a 32.768 kHz quartz crystal.
3. FAN controller (EMC2301) - I2C0
4. Camera FC1 & DSI display FC2 - I2C0
5. EERPOM & unique ID chip (24AA02E48T) - I2C1
6. IO expander (PCA9535BS) - I2C1

Device Address: 10100011/0
Support coin battery type is: CR1220.
The driver for this peripheral is already loaded in the system image we provide.

## SPI Device
1. TPM2.0 secure chip (ATTPM20P) - SPI0
2. NOR flash (SST25VF080B) - SPI0
3. Mini-PCIe - SPI0

## USB UART & CM4 UART
RS-485 auto-RTS timing circuit 
2x USB-to-TTL (default)

- CM4 UART3_RX: GPIO5
- CM4 UART3_TX: GPIO4

- CM4 UART5_RX: GPIO13
- CM4 UART5_TX: GPIO12

## Micro SD
- Used SD1 for CM4 with MMC version (default)
- Used SD0 for CM4 lite version (upon request)

