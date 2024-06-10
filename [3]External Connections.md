## External Connections

### DC-INPUT
- 12VDC -24VDC +/- 10%
- Recommended Wire: 18-24AWG Solid or 18-22AWG Stranded
- Install Protective Earth Wire

---

### HAT EXPANSION SLOT
- Support for standard Raspberry Pi HAT boards.
- Standard device-tree overlays can be used.
- Enclosure expansion rings can be stacked to increase the enclosure height.
- HATs have access to full 40-pin HAT I/O and alternate functions.
- **NOTE** : I2C1 Bus (GPIO2/GPIO3) is shared with onboard devices. I2C addresses: 0x33, 0x43, 0x44, 0x51 are reserved for onboard devices.

| PIN A | Signal Name A | Signal Name B | PIN B |
|----------|----------|----------|----------|
|1  |3.3Vout    |5Vout          |2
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
|33 |GPIO13           | GND     |34
|35 |GPIO19           | GPIO16  |36
|37 |GPIO26           |GPIO20   |38
|39 |GND              |GPIO21   |40