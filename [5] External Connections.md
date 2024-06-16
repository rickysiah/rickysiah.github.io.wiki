# External Connections

## DC-Input (CN1)
- Voltage 12VDC -24VDC +/- 10%
- Power: at least 36W (3A) is recommanded
- Wire: 18-24AWG Solid or 18-22AWG Stranded
- Install Protective Earth Wire
- Main PCB board shall connect to the chassis Earth as well

| PIN | Signal Name |
|----------|----------|
| 1 | VDC Input |
| 2 | GND |
| 3 | Earth |
---

## RTC Battery Holder (BT1)
- Used CR1220 battery to retain the RTC time memory
---

## Dual Ethernet Ports (CN3 & CN7)
- 10/100 Base-T (CN7)
- 10/100/1000 Base-T (CN3)
- Link / Activity LEDs
---

## Dual USB-A Ports (CN6)
- USB 2.0 High-Speed
- Output 5V @ 1A and shared among all USB ports
---

## Micro USB-B Ports (CN5)
- Firmware upgrade
- Force RPIBOOT when shorted P8, 1-2 pins
---

## Display Connectors (CN2, FP1, FC2)
- Output HDMI 1920 x 1080 full HD (CN2)
- FFC (FP1) for HDMI to LCD for touch panel application
- Support 4 planes for DSI1 display (FC2)
---

## Camera Connector (FC1)
- Support 4 planes for CAM1
- The Raspberry Pi official Camera Module v1 (5-Magapixels)
- The Raspberry Pi official Camera Module v2 (8-Magapixels)
- The Raspberry Pi official Infrared Camera Module v2 (8-MagapixelsPi NoIR)
---

## FAN Connector (J1)
- Support **5V ONLY** PWM Fan controller
  
| PIN | Signal Name |
|----------|----------|
| 1 | GND |
| 2 | +5V |
| 3 | TACH |
| 4 | PWM |
---

## RS-485 Ports (CN11 & CN12)
- Enable RS485 termination (insert jumper at P3 or P4 for 120ohm termination)
- Half Duplex upto 10Mbps (depends on the chip selection)
- Support isolation RS485 module (upon request, max speed is 115200bps)
  
| PIN | Signal Name |
|----------|----------|
| 1 | RS485 D+ |
| 2 | RS485 D- |
| 3 | Earth |
---

## PCIE Ports (CN9 & CN10)
- PCIe Gen 2 x1 for M.2 connector (CN10). It also support USB or SPI0 for LORA module.
- Support USB Mini PCIe (CN9) for 3G/4G module telemetry.
- Example of NVMe SSDs (M.2 2242):
  - KingSpec NE 2242, 128GB
  - Western Digital PC SN520, 128GB
  - Transcend MTE452T, 128GB

- Example of Wireless/LTE/GPS modules (M.2 3042):
  - Huawei ME906s-158
  - Huawei ME936
  - Sierra Wireless AirPrime EM7345
  - SIMCom SIM7600G-H

## SIM Connector (CN8)
- Micro-SIM connector and interfaced to USB Mini PCIe
- **NOTE:** Support eSIM for M.2 connector (upon request)
---

## Digital I/O (CN13)

### Digital Outputs:
- 4x digital outputs are open drain
- High Level: up to 60V can be applied to Digital Output
- Low Level: 1.5V max @ 500mA

### Digital Inputs:
- 4x digital inputs have internal pull-down of 6.8kOhm.
- High Level: minimum of 5V @ 1mA at the input terminal, 60V @ 10mA max
- Low Level: maximum of 1V at the input terminal

| PIN A | Signal Name A | Signal Name B | PIN B |
|----------|----------|----------|----------|
|1  |DIN 1  |DOUT 1 |2
|3  |DIN 2  |DOUT 3 |4
|5  |GND    |GND    |6
|7  |DIN 3  |DOUT 3 |8
|9  |DIN 4  |DOUT 4 |10
|11 |GND    |GND    |12