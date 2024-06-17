# Headers Expansion

## HAT Expansion Header (MD8)
- Support for standard Raspberry Pi HAT boards.
- Standard device-tree overlays can be used.
- HATs have access to full 40-pin HAT I/O and alternate functions.
- **NOTE** : I2C1 Bus (GPIO2/GPIO3) is shared with onboard devices. I2C addresses: 0x33, 0x43, 0x44, 0x51 are reserved for onboard devices.

| PIN A | Signal Name A | Signal Name B | PIN B |
|----------|----------|----------|----------|
|1  |3.3Vout          |5Vout    |2
|3  |I2C1_SDA (GPIO2) |5Vout    |4
|5  |I2C1_SCL (GPIO3) |GND      |6
|7  |GPIO4            |GPIO14   |8
|9  |GND              |GPIO15   |10
|11 |GPIO17           |GPIO18   |12
|13 |GPIO27           |GND      |14
|15 |GPIO22           |GPIO23   |16
|17 |3.3Vout          |GPIO24   |18
|19 |GPIO10           |GND      |20
|21 |GPIO9            |GPIO25   |22
|23 |GPIO11           |GPIO8    |24
|25 |GND              |GPIO7    |26
|27 |ID_SD (GPIO0)    |ID_SC (GPIO1) |28
|29 |GPIO5            |GND      |30
|31 |GPIO6            |GPIO12   |32
|33 |GPIO13           |GND      |34
|35 |GPIO19           |GPIO16   |36
|37 |GPIO26           |GPIO20   |38
|39 |GND              |GPIO21   |40
---

## Power Expansion Header (P1)
- To supply on board power to an expansion board
- VIN is between 12V to 24V from the incoming power supply

| PIN A | Signal Name A | Signal Name B | PIN B |
|----------|----------|----------|----------|
|1  |VIN |VIN  |2
|3  |VIN |VIN  |4
|5  |GND |GND  |6
|7  |GND |GND  |8
---

## USB Expansion Header (P2)
- Support for expansion boards with dual USB and IOs

| PIN A | Signal Name A | Signal Name B | PIN B |
|----------|----------|----------|----------|
|1  |+5V        |+5V        |2
|3  |USBH2_D-   |USBH3_D-   |4
|5  |USBH2_D+   |USBH3_D+   |6
|7  |GND |GND   |8
|9  |PCA_AIO7   |PCA_AIO5   |10
|11 |PCA_BIO7   |PCA_AIO6   |12
---

## BOOT Header (P8)
- CM4 EEPROM write enable pin
- Support TV output
- Shorting between pins 7-8 used to wake up CM4 from power down. If it is awake RUN_PG will be high so the jumper doesn't do anything. If it is asleep then RUN_PG will be at 0v and so pull global enable low
- To perform a firmware upgrade

| PIN A | Signal Name A | Signal Name B | PIN B |
|----------|----------|----------|----------|
|1  |GND    |nPRIBOOT   |2
|3  |GND    |EEP_nWP    |4
|5  |TV_OUT |NC        |6
|7  |RUN_PG |GLOBAL_EN  |8
---

## TTL Debug Header  (P5)
- A serial debug terminal pin out
  
| PIN | Signal Name |
|----------|----------|
|1  |GND
|2  |TXD0
|3  |RXD0
---

## JTAG Header  (P7)
- JTAG pin out
  
| PIN A | Signal Name A | Signal Name B | PIN B |
|----------|----------|----------|----------|
|1  |+3.3V  |TMS    |2
|3  |GND    |TCLK   |4
|5  |GND    |TDO    |6
|7  |RTCK   |TDI    |8
|9  |RTCK   |NRST   |10
---
