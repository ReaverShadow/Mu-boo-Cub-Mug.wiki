## Roadmap 
Update 14-06-24: Post Mu-boo V1.
* Doing some preliminary mechanical layout and concept ~~sketches~~ doodles, I came up with a design concept, V-Delta varient. It's not pocketable, but i believe has a lot of potential for many, and i'm really excited about. As it's not pocketable, the design might allow more volume in the enclosure. This leads me to wonder if a expandable cluster design would improve performance. Thus, i will do some initial investigation into this, possibly doing the V-Beta post. 

## Variants
### Mu-boo V2

**Improvements:**
* Higher mAh capacity battery (10,000 mAH target).
* Size reduction due to various PCB optimizations, better battery choice.
* Hopefully find someone with much more mechanical and CAD experience to work on the project to improve the enclosure design (target is have customized thermal design, and ability to stand on surface).

**Possible New Features in consideration:**
* Add a Camera (ex. security, such as Hello Windows, or remote location monitoring, pickup detection, Motion/finger tracking, and other potential projects)
* Add 9-Axis motion sensor / gesture control
* ~~Proxcimity sensor~~ (you won't always be in front of device. it will be in bag, or pocket)
* ~~Eye Tracking~~ (same reason as proxcimity sensor) 
* Add Environmental Sensors
* MagSafe capability


***

### V-Alpha
The dream project. Adding a mobile dGPU to Mu-boo, for ultimate pocket-sized power.
> Note: Unlikely to happen start unless I work with a team, or get an organizations support. PCIe/USB trace routing, particularly around Thunderbolt chip will difficult as is it. 

***

### V-Beta
Battery-powered Cluster.

***

### V-Delta 
A Mu-sized portable PC/Server with Lattepanda Mu(s?) carrier board and configurable Case/Enclosure designed for Low-profile PCIe card, or carry-able Full Size PCIe card with integrated separate 12V power connection.
> Note 1: Expansion enclosure would not have a 
> Note 2: I suspect any GPU that has a TDP greater then 200W will be bottlenecked by N100 system, but there are other reasons you may need a full size card slot.

Base Core Enclosure
* Enclosure will consist of two parts. Base Core for low-profile GFX, which is more portable, or, Expanded yet carry-able design.
> * Possible cluster/SSI design with 2x Mu compute modules (Initial investigation from V-Beta will determine direction)
> * 1x PCIe3.0 x16 (mechanically, x4 electrically) slot. (Facilitates either low-profile, or, full-size card via Expanded enclosure)
> * 1x USB4 Host Controller (Preliminarily Intel JHL8540, ideally ASM4242m which has more DFP)
>> * Update: Further investigation on this has revealed I can't seem to find a source of the 3 available possible IC (VL830, ASM4242, RTS5930).
>> * -> USB4.0 to PCIe bridge chip, for M.2 M Key 2280 (Perhaps JHL8440)
>> * -> USB4 port, both PD and video out (two different locations on enclosure, for different orientations)
>>> * Reasoning: USB4.0 improved resource allocation capability. In addition to same reasons as for Mu-boo original, and allows for greater flexility of other projects. Ex. a project needs an additional PCIe slot (like AI co-processor), ethernet port, two screens and two USB 3.0 ports. ONLY USB 4.0 can get anywhere near accomedating that.  
> * 1x M.2 E Key for WiFi (x1 electrically)
>> *  For reference: WiFi 6 paper max bandwidth is 9.6 Gbps, but practical is 1-2Gbps. WiFI 7 is paper bandwidth 46 Gbps, 5-10Gbps Practical. This is likely based on # of links aswell.)
> * USB-PD 240W (Gigabyte 0RTX460 Low-profile is TDP 115W) 
> * The Physical design will be unique, not your typical retangular design. Emphasis will be aiming for portablity, but will try to include:
>> * 1x USB2.0 Type-A
>> * 1x USB2.0 Type-C
>> * 1x HDMI output
>> * 
> * Challenges: The challenge in the design will be to figure out a way to limit the power usage, particularly of the GFX so that a reason size battery can use used. Simply cutting off power at the PCIe 12V Aux wouldn't benefit as, PCIe standard allows for up to 75W and I'm not sure if cards are designed to limit current through slot. Ideally we'd want to limit it to 35W in battery mode. Aim for total draw of 55W. The alternative would be to not provide power to PCIe 12V in battery mode, but this would be like hot plugging PCIe. 
> 
>  * #### Expanded Enclosure
>  * Larger Enclosure frame to allow for full-size PCIe Card.
>  * Quick removal for taking your the more portable Base Core on the go.
>  * Additional integrated USB-PD 240W power connection.( there is the possibly for a more typical external brick, for higher wattage)
>    
> CWWK Mini PC has something like this called the Magic PC, and claim to have an x8 slot (Intel Doc No.:759603, Sec 19.4, figure.18, would suggest this is NOT possible. According to document, their are 3 seperate PCIe Controllers, two of which have a max of 4 lanes. CWWK's website only shows customs PCBs being attacked to the port, so they could be using their own implementation).
>
> [Low-profile RTX4060 Power Draw](https://www.thefpsreview.com/2023/12/13/gigabyte-geforce-rtx-4060-oc-low-profile-8g-video-card-review/6/)
