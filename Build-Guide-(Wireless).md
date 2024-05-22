The wireless build uses a Pro Micro-compatible Bluetooth board like the [nice!nano](https://nicekeyboards.com/nice-nano/) or [nRFMicro](https://github.com/joric/nrfmicro) and [ZMK](https://zmk.dev/) as firmware. Note: ZMK does not support the use of TrackPoint.

# Bill Of Materials

| Part Name                | Amount | Notes / Link                                                 |
| ------------------------ | ------ | ------------------------------------------------------------ |
| PCB                      | 2      | See the [release page](https://github.com/crehmann/TPS42/releases) for the latest Gerber files or use KiCad to generate them |
| Case                     | 2      | See the [release page](https://github.com/crehmann/TPS42/releases) |
| nice!nano or nRFMicro or | 2      | see [nice!nano](https://nicekeyboards.com/nice-nano/) or [nRFMicro](https://github.com/joric/nrfmicro) |
| Microcontroller Sockets  | 4      | (*Optional*)<br />Note: I did not use sockets and soldered the pro micros directly with the pin headers to the PCB.  If you are going to use sockets and the 3dp case, you may need to modify the case parameters to match the measurements. |
| Diodes                   | 36/42  | 1N5819 SOD323                                                |
| Switches                 | 36/42  | Only Kailh Choc switches are supported (PG1350)              |
| Hot Swap Sockets         | 34/40  | *(Optional)*<br />Note that two switches have to be soldered due to space restrictions of the TrackPoint. |
| Battery Switch           | 2      | Yuandi TA-3521-A3 https://lcsc.com/product-detail/Slide-Switches_Yuandi-TA-3521-A3_C514008.html |
| Tactile push button      | 2      | *(optional)*<br />e.g. https://www.sparkfun.com/products/8720 |
| Battery                  | 1      | I used a 301230 LiPo battery I had at hand but the case will definitely fit larges ones. |
| M2 Case Spacers          | 4      | The height depends on whether you are going to use hot swap sockets and/or a TrackPoint module. I am using `4mm` spacers together with hot swap sockets and a TrackPoint |
| M2 Inserts               | 2      |                                                              |
| M2 Screws                | 10     | For the M2 spacers, length around 4mm                        |

## LCD Display Shield BOM

| Part Name           | Amount | Notes / Link                                                 |
| ------------------- | ------ | ------------------------------------------------------------ |
| LCD Shield          | 2      | *Optional:* If you want to use a memory friendly sharp memory display, then you will need two LCD shields in addition to the main PCB. See the [release page](https://github.com/crehmann/TPS42/releases) for the latest Gerber files or use KiCad to generate them (I ordered them with a thickness of only **0.6mm** to keep a low profile) |
| LCD Display         | 2      | LS011B7DH03                                                  |
| 560/680pF Capacitor | 1      | SMD 0603 Footprint  (C1)                                     |
| 1uF Capacitor       | 2      | SMD 0603 Footprint  (C2, C3)                                 |
| 10kΩ Resistor       | 1      | SMD 0603 Footprint  (R1)                                     |
| Ferrite Beads       | 2      | SMD 0805 Footprint  (FB1, FB2)                               |
| FFC & FPC Connector | 1      | Pitch 0.5mm, Positions: 10                                   |



# Instructions

1. Solder the diodes to the bottom of the PCB
4. Solder the hot swap sockets to the PCB
5. Optionally: Prepare two LCD shields (one for each side). You may want to test them before soldering them to the main PCB as it is difficult to hand solder the fpc connector.
4. Solder the LCD shield from the **top** to the main PCB, the fpc connector **facing down**. Make sure it is as flush as possible. 
5. Solder the microcontroller (facing down) to the top of the PCB. Make sure to bridge the jumpers on the bottom side of the PCB around the pins
6. Position the LCD display inside the 3dp case and fix it with some tape. Place the power switch into the case. 
7. Insert the main PCB into the 3dp case. Carefully ensure the pins of the power switch are in line with the main PCB and the fpc cable of the display is routed through the hole in the PCB.
8. Solder the power switch to the PCB and install the switches. Make sure to solder the two switches S1 and S6 (the ones without hot swap sockets) 
9. Carefully insert the fpc cable of the LCD display into the connector (use tweezers)
10. Install the M2 spacers (two per side) with two screws to the case and the M2 insert. 
11. Solder the battery to the main PCB and fix it in place with some tape
12. Close the case by screwing the bottom plate into place and add your keycaps

**Some Pictures for visual aid**
|![Case - LCD](https://raw.githubusercontent.com/crehmann/TPS42/main/Assets/wireless_case_lcd.jpg)|![PCB - Back](https://raw.githubusercontent.com/crehmann/TPS42/main/Assets/wireless_pcb_side.jpg)|![Case - Side](https://raw.githubusercontent.com/crehmann/TPS42/main/Assets/wireless_case_pwr_switch.jpg)|![Case - Final](https://raw.githubusercontent.com/crehmann/TPS42/main/Assets/wireless_top.jpg)|
|----|----|----|----|
# ZMK Config

You can find my ZMK configuration in the following repository: [buzzard-config/boards/arm/tps42 at main · crehmann/buzzard-config (github.com)](https://github.com/crehmann/buzzard-config/tree/main/boards/arm/tps42)

Note that I have used a nRFmicro

Another configuration from hunterwei which is using a shield configuration: https://github.com/hunterwei/tps42-config