## Priorities
#### Priority 1: Battery 
* Based on Mu web info, TDP is between 6W to 35W. Let's preliminarily plan out 3 power modes, 6W, 18W, 35W.
> testing to verify this will be needed, as review of N100 mini-pc showed idle of 9W and workload of 22W.
* Aim is for the approx. 2.5 hours of use @ 22W = 55Wh.  4 x Standard 18650 Li-Ion cells to start, aim for 3Ah per cell.
  > > Investigate 21700 cell cost compared to 18650
> * Fully Charged (4.2V per cell): 4V2 × 4 = 16V8
> * Nominal Voltage (3.7V per cell): 3V7 × 4 = 14V8
> * End-of-Discharge (3.0V per cell): 3V0 × 4 = 12V
> * Current = Power/Voltage = 22W/14.8 = 1.49A
> * Duration = Capcity/Current = 3A/1.49A = 2.01 Hours
* The desire is for the battery life/status to be integrated into the OS, as if it was a laptop battery. This way the user can see the remaining battery when using Remote Access/Streaming, without having to pull the device out of bag/pocket.
>  * There are two options: either, Windows has a SMBus/I2C driver which can detect various BMIC (unless there is a standard i'm not aware of. OR (and what i think it more likely), the BIOS is programmed with the address of the BMIC, and maintains all communication. The OS then pulls this information from the BIOS. If this is as i suspect, the latter, then I hope i can request and discuss with the LattePanda BIOS Team adding this ability, and they can even tell me what BMIC they would prefer if any. 
> * Investigation Update, with some contraditory info:
> * 1) My initial quick search seem to indicate, an OS (such as Windows) does get the power information from BIOS through the ACPI (Advanced Configuration and Power Interface) Table. Major firmware update steps on top of address mapping: (Source ChatGPT, so i would need to verify)
> > * DSDT (Differentiated System Description Table): This table must be updated to include descriptions of the new BMIC and its associated battery. The DSDT provides the operating system with the necessary information to manage the hardware.
> > * BAT0/BAT1 Objects: These ACPI objects represent the primary and secondary batteries. They must be defined correctly to describe the battery's properties and status.
> > * Power Source Objects (ACPI Power Source Object - AC): Define the power source objects to ensure the operating system can correctly identify and switch between power sources (e.g., AC adapter and battery).
> > * Battery Status Methods (e.g., _BST, _BIF): Implement methods in the ACPI tables to provide the battery status (_BST) and battery information (_BIF) to the operating system.
> * 2) However, attempting to verify, i came across the UPS (Universal Power Supply) Hat created by the DFRobot (which i think is the same ppl at LattePanda). It is powered by 3 18650 Cells. It is said it "supports the HID-UPS protocol, which can be recognized as a battery device in the operating system. You can use system power management to implement power-saving modes and automatic shutdown functions, just like using an internal laptop battery." and the their [wiki](https://wiki.dfrobot.com/SKU_DFR0682_LattePanda_Alpha_Delta_UPS_Hat) shows picutres of Windows showing batter. HURRAY!
> * now the downside is this seems to be using the arudino co-processor as the BMIC.... which i don't plan or want to incorportate for a number of reasons, size, more power draw, to name a few. but i may be able to review the source code, and see if i could implement using the same HIDPowerDevice library.
> * So this is great for Windows, but i would still prefer a more universal solution, where that information is pulled from the ACPI of the BIOS, as this would allow proxmox as well as other, plug and play.
> * 3) Additionally, and this is more of a note, but the LattePanda Alpha has a LiPo connector, and it appears to be a pretty standard pinout. BUT with only Voltage and GND, which i believe means the board likely has BMIC onboard.

#### Prioirty 2: Size
* Mu: 69.6 x 60mm (Credit Card: 54 x 85.6mm)
* 18650 cell, D18mm x L65mm, 21700 cell, D21mm x L70mm
* Preliminary:  4 x 21mm battery width (single row, side-by-side, all 4 cells) + 2 x 1mm enclosure wall thickness + 2 x 1mm wiggle = 88mm wide. 

## Cahllenges
#### Challenge: Possible Requests and Discussions with LattePanda BIOS Team
1) (Update is needed) In order for OS to have battery info/status, does it need to be passed through BIOS, and can they provide bios with that capabiltiy. 
2) Request for binding HSIO0-3, as a PCIe3.0 x4, as well as HSIO8-11 for two seperate PCIe3.0 x4 connections. additionally, having HSIO6 for PCIe3.0 x1. (This could be planned by Lattepanda with coming soon PCIe BIOS branch)
3) Discuss and request BIOS detecting, when the unit is connected to external power or running on battery, either using a GPIO or via USB-PD IC messaging.
> Additionally, and ideally have the BIOS detect when a GPIO is pulled low, to have PL1/PL2 change between two sets of value at any time. Alternatively, if that's not possible, the BIOS will set the PL1/PL2 level based on the GPIO state at boot.
> > I generally prefer the first option, but if the second option, should Lattepanda wish to give the option, could create "BIOS setting saves #1 and #2". GPIO low at boot would load setting 1, or at boot, high would load setting 2. This would give user more choice for how they want to run the Mu without needing a monitor and accessing the bios. 

#### Challenge: High speed traces
- Routing any high speed differential trace will always be a PITA, and pretty much guaranteed need a few board spins to nail the eye. 

#### Challenge: implementation of remote access/streaming.
I'm currently aware of two method to establish a wireless connection Mu-boo Cub Mug, and another device. 
* connecting to a external router, and 3rd device. which is completely counter to the project purpose.
* connecting to the WiFi card on the Mu-boo Cub Mug. which has its own obstacles and issues.
The two route for the later would:
1) (need to revise) using Windows network config to share a connection, typically this would be done through Windows setting and creating a bridge between ethernet port and wireless adapter (soft Access Point). However, there will not be an ethernet adapter, and thus the wireless adapter would need to be set to ad-hoc to turn it into an access point. It is well documented that the reliability of both those ways is not great. As well as Intel adapters being terrible for ad-hoc mode. Additionally, B-Link has/had a usb wireless adapter specifically designed to connect with the Quest via WiFi, but this adapter was problematic with Virtual Desktop users. In fact, the minimum requirements are for a PC/Laptop to be connected to a router via a physical wired connection.
2) but since, your still connecting wirelessly to a router, that where the second route would come in. Using the virtualization capability of the N100 chip, with something like Proxmox to run two guess OS, one an Open Source router like OpenWRT and Windows.

Unfortunately, a small hiccup would be if you connect a quest wireless to the Mu-boo Cub Mug, neither would have a connection to the internet. I suspect this could be accomplished in Windows, but know it can be done in an open-source router where you bridge the wifi to another wifi device. ideally, you'll want to connect the 2.4Ghz band the internet, leaving the 5GHz or 6GHz band dedicated to only your streaming devices. 

This is where another potential issue crops up. limited resources of core and ram. you basically have 3 OS (proxmox, openWRT and indows) running similtaneously. Ideally, I would like to investigate and try to solve these issues and "hiccups" on Windows, without having to use virtualization. but this would likely take more time, and I would assign it as a V1.1 task. 

## Choices
#### Choice: Reason I choose USB 4 over OCuLink, considering gaming is a pillar of need. (This maybe more to reassure myself).
Without a doubt, as showing in multiple reviews and analysis (i'll link any i find below), OCuLink wins in the eGPU department. BUT... this is not soley developed around gaming/eGPU. The top goals of the project is around portability, not absolute, but reasonable, in terms of size, weight, duration.

1st factor to consider is, where will System bottleneck(s) be? The N100 is an e-core only chip, and on average, it's CPU tests are around 1/2 performance of other CPU of the same year/generation. Frame per second (FPS) is typically CPU dependent (and the link speed between it with GPU), whereas resolution is more GPU dependent. Not to mention the limit of 8GB of RAM. Next, according to the N100 public documents, the max PCIe link speed is x4 (I will reach out to Lattepanda to see if they can verify that PCIe controller 1 and PCIe controller 3 CANNOT be bonded to form a x8 slot). As shown below, on paper, this puts USB4 and OCuLink at the same badnwidth. But, and Unfortunately, the USB protocol will also introduce overhead into the system, further limiting FPS, So you might say, "Well Reaver, all the more reaosn to use OCuLink". Let's see a Side-by-side:

"Paper" Feature | USB 4 | OCuLink-2
--- | --- | ---
Standardization Body |	USB-IF (USB Implementers Forum)	| PCI-SIG (PCI Special Interest Group)
**Primary Use Case**	| "Universal connectivity (data, video, power)" i.e. consumers |	Internal storage and enterprise connections
Max Data Transfer Rate (don't forget this doesn't take into account protocol overhead, which is the real killer) |	Up to 5GB/s (40Gbps, limited to 4GB/s)	| Up to 16GB/s (i.e. PCIe 4.0 x8 lanes max, but we're limited to 4GB/s, or 31.5 Gbps, as it's PCIe3.0 x4)
**Protocol Support**	| USB, PCIe, DisplayPort	| PCIe (x1, x2, x4, x8 lanes) 
Backward Compatibility |	USB 3.2, USB 2.0, Thunderbolt 3	| PCIe (PCIe 3.0 and 4.0 backward compatibility)
**Power Delivery** |	Up to 100W (USB Power Delivery)	| No direct power delivery
**Connector Type**	| USB Type-C |	OCuLink-specific connectors
**Hot Plugging** | Yes | No (well, apparently yes, but need specialized controllers)
Latency |	Low, optimized for peripheral connections |	Very low, optimized for high-speed storage interfaces
Cable Length | Shouldn't be connecting either with longer then 1 meter cable. Longer the cable the more error and performance hit you'd take.

In the table above, I've highlighted the aspects where USB 4 particularly excels for me. USB is ubiquitous, backwards compatible, tried and tested (components, hardware, software), and capable of not only data transfer and tunneling PCIe, but also video output (though I wish input/capture was standardized) and bi-directional power delivery—truly "one port to rule them all."

Considering these aspects, the smaller and easier-to-handle USB-C connector, the availability of various options like right-angle connectors due to its ubiquity, and the N100's limited PCIe bandwidth along with other potential bottlenecks of a lower power design, USB4 was the optimal choice for this project. This project is not intended to handle new or mission-critical tasks but to serve as a practical solution. From a gaming perspective, it's meant as a compromise and a reason to play some of the older games you might have missed.

Additionally, it's worth noting that OCuLink not being hot-pluggable and requiring a second cable for power can complicate things further.

Ideally, I would incorpoate both USB4 and OCuLink. Hell, i even thought of using a PCIe switch of various types. 

[One XPlayer X1 w/ OneXGPU](https://www.xda-developers.com/oculink-egpu-hands-on/)

[N100 performance referrence, No eGPU](https://www.notebookcheck.net/Intel-N100-performance-debut-Beelink-Mini-S12-Pro-mini-PC-review.758950.0.html)

[LattePanda Mu review](https://www.cnx-software.com/2024/06/10/lattepanda-mu-review-intel-n100-compute-module-Windows-11-carrier-boards-pcie-slots/)

Note: a note that could affect performance, in addition to protocol overhead, is error correction techniques, which might be more effective for PCIe, especially at these bit rates. But that's another topic for another investigation.

# Preliminary Hardware Specification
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
* 2x USB-C, both will be charging capable. 
> This is the current plan. Since there are many USB-A devicces out there, I am/have considered adding one USB2.0 Type-A port, if PCB and phsysical space will allow. 
#### Storage
* M.2 2230 NVMe SSD via HSIO2/3 (PCIe 3.0 x1, 1.97 GB/s, half the USB4 transfer rate as limited by the system )
> * Ideally PCIe x4 (HSIO0-3)
> > * Hoping either PCIe BIOS (coming soon), or can discuss with Lattepanda BIOS team, if HSIO0/1 can be grouped with HSIO2/3 to form a PCIe 3.0x4 port. (Since all the lanes belong to the same controller, i'm hopeful.)
> > * If stuck with only a PCIe x2 port, an NVMe at x2 will still 4 times faster then SATA3 SSD, even if it's limited to it's full speed. 
#### Connectivity
* USB 4 Controller Intel JHL8540 Maple Ridge via HSIO 8-11 (PCIe 3.0 x4)
> * ASM4242 is an alternative, but doesn't seem avaiable
> * fall-back OCuLink
* M.2 E Key 2230 WLAN network card via HSIO6 (PCIe 3.0 x1, 0.985 GB/s)
> * Intel® Wi-Fi 6E AX210
> > * There is a history of issues with Virtual Desktop when using Windows and Intel WiFi cards in AP mode. May need to use Broadcomm chipset.
> * having WiFi module soldered directly onto board would be better for space saving, but adds more complication to design. Would consider in a final build. 
> * Investigate if can use TCP (Technology Computer Port)
#### Main Battery (Based on N100 mini-pc review 22W while running The Witcher 3)
* 4 x Standard 18650 Li-Ion cells, range for 2Ah to 3.5Ah. 
> * If 4x Li-po (nominal 14V4), at approx 22W x 2.5Hours = 55Wh. Avg V = ( peak + discharged )/2 = ( 16V8 + 12V )/2 = 14V4. mAh = ( Energy (Wh) x 1000 )/ nominal V = 3819mAh. Add 1.2 efficeny losses, relaiabity and battery longetivity = 3819mAh * 1.2 = approx 4500mAh.
- Battery Management IC, TBD, based on communication with community and possible LattePanda
#### Power
* USB-PD IC
* Buck converter. Aim for as self contained as possible, perhaps a module for V1. (Specially choose 14V8 nomial battery as to avoid using Boost, which are less efficent.) 
#### RTC
* battery socket (CR1220 3V)
#### protection
* Reverse Current and surge/over voltage protection

## Stages
1) Investigate, Research, Planning
a) Research and discuss with LattePanda Team passing battery status to OS Level.
b) Getting Thunderbolt chip Reference Manual from Intel
c) finalize alpha components (look to see if i can find a damaged/broken Thunderbolt PCIe expansion card with same chip for circuit reference. Options:Gigabyte GC-TITAN RIDGE 2.0, ASRock Thunderbolt 4 AIC, ASUS ThunderboltEX 4 )
d) purchase battery related components, USB-PD IC, as well as WiFi card. 
2) use included carrier board to get familar with BIOS and do some baseline performance testing, possibly seeing stability ith undervolting.
> Installing Windows natively
> > Create some baseline data point with typical benchmarks used in reviews.  
> Setup VM host, Proxmox, and install openWRT guest OS, and install Windows Guest OS
> > Create second set of bench data points.
> > 
3) Using carrier, prototype battery pack, and get it to pass through to Windows.
4) Macro testing PCB Design v0.1, ordering.
5) 
6) Enclosure Design and printing.









