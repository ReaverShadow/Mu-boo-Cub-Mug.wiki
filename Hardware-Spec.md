#### Mechanical
* SO-DIMM socket
* Screw stand-offs + screws
* USB-C connectors
#### Pinout
If PCB layout allows I would like to have have GPIOs, UART and an unused I2C bus accessible via removable compartment on the enclosure.
#### LEDs
* Power on
#### Buttons
* Power tact switch
* Performance mode tact switch

CPU PL1 limits
Performance Mode | Battery | USB-PD (12V/3A) | USB-PD (12V/5A)
--- | --- | --- | ---
Default | 6W | 22W | 35W
Unleashed | 22W | 30W | TBD
Note1: headroom for board power draw needs to be considered. preliminary estimating 10W
Note2: unleashing will likely cause fan to be high
Note3: PL2 numbers will need to be determined based on testing draw/thermals.

#### Ports
* ~~2x USB 4.0 Type-C~~ OCuLink (Fall-back, due to limited availability of datasheets/chips to greater public, and possible BIOS integration needed)
* 2x USB 3.2 Gen2 Type-C
* 1x USB 2.0 Type-A (no promises, based on available PCB and mechanical space.)
#### Storage
* M.2 2230 NVMe SSD via HSIO2/3 (PCIe 3.0 x1, 1.97 GB/s, half the USB4 transfer rate as limited by the system )
> * Ideally PCIe x4 (HSIO0-3)
> > * Hoping either PCIe BIOS (coming soon), or can discuss with Lattepanda BIOS team, if HSIO0/1 can be grouped with HSIO2/3 to form a PCIe 3.0x4 port. (Since all the lanes belong to the same controller, i'm hopeful.)
> > * If stuck with only a PCIe x2 port, an NVMe at x2 will still 4 times faster then SATA3 SSD, even if it's limited to it's full speed. 
#### Connectivity
* ~~USB 4 Controller Intel JHL8540 Maple Ridge via HSIO 8-11 (PCIe 3.0 x4)~~ (indoubt)
> * ASM4242 is an alternative, but doesn't seem avaiable
> * fall-back OCuLink
* M.2 E Key 2230 WLAN network card via HSIO6 (PCIe 3.0 x1, 0.985 GB/s)
> * Intel® Wi-Fi 6E AX210
> > * There is a history of issues with Virtual Desktop when using Windows and Intel WiFi cards in AP mode. May need to use Broadcomm chipset.
> * having WiFi module soldered directly onto board would be better for space saving, but adds more complication to design. Would consider in a final build. 
> * Investigate if can use TCP (Technology Computer Port)
#### Main Battery (Based on N100 mini-pc review 22W while running The Witcher 3)
* 4 x Standard 18650 Li-Ion cells, range for 2Ah to 3.5Ah. 
> * If 4x Li-po (nominal 14V4), at approx 22W x 2.5Hours = 55Wh. Avg V = ( peak + discharged )/2 = ( 16V8 + 12V )/2 = 14V4. mAh = ( Energy (Wh) x 1000 )/ nominal V = 3819mAh. Add 1.2 efficiency losses, reliability and battery longevity = 3819mAh * 1.2 = approx 4500mAh.
- ~~Battery Management IC, TBD, based on communication with community and possible LattePanda~~ 
#### Power
* USB-PD IC
* Buck converter. Aim for as self contained as possible, perhaps a module for V1. (Specially choose 14V8 nominal battery as to avoid using Boost, which are less efficient.) 
#### RTC
* battery socket (CR1220 3V)
#### protection
* Reverse Current and surge/over voltage protection