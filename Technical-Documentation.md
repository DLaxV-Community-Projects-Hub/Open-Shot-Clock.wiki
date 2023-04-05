# Mark3

The Mark3 is the current design state. In the following documentation we try to give you some additional technical information on how the Open Shot Clock is designed and build.

## Overview

**Natural Aluminum**
![Case Overview](https://github.com/Shot-Clock-DLaxV/Open-Shot-Clock/blob/main/assets/case_overview.pptx.svg)
[[assets/case_overview.pptx.svg]]

**Black Anodized Aluminum**
![Case Overview](https://github.com/Shot-Clock-DLaxV/Open-Shot-Clock/blob/main/assets/case_black_overview.pptx.svg)


## Case Hardware

### The Frame
The Frame is build of [aluminium extrusion profiles](https://www.dold-mechatronik.de/Aluminum-profile-16x120E-I-type-groove-8) connected by 3d-printed corner joints. The profiles have three grooves of 8 mm width each. This grooves are used for mounting the front and back plate and the centre MDF plate where the electronics are mounted on.  In the future we plan to develop a  frame made of phenolic resin coated plywood as an additional design option to reduce material costs.

#### Extrusion Profile
![extrusion profile cross section view](https://github.com/Shot-Clock-DLaxV/Open-Shot-Clock/blob/main/assets/Extrusion_Profile.JPG)

The [profiles](https://www.dold-mechatronik.de/Aluminum-profile-16x120E-I-type-groove-8) are maximally durable and easy to work with. They are 120 mm wide, 16 mm high and available in natural aluminium silver or black anodized.

#### Corner Joints
![corner joints](https://github.com/Shot-Clock-DLaxV/Open-Shot-Clock/blob/main/assets/Corner_Joints.JPG)

The corner joints are 3d-printed. They are specially designed for the aluminium extrusion profiles form Dold Mechatronics. When you use other suppliers than our local german supplier please make shure all measures like edge radiuses match. If not you have to adopt the design to your needs. The profiles and corner joints are connected by M5 metric bolds. To make the connection water proof sealings are added between the joints and the profiles. We have also tested sealings for the bolds, but we think they are not really necessary. For printing the corner joints heat and impact resistant material is recommended.

### Plates

![plates](https://github.com/Shot-Clock-DLaxV/Open-Shot-Clock/blob/main/assets/Plates.JPG)

#### Front Plate
Due to good impact resistance and durability we use 4 mm thick transparent polycarbonate plates.

#### Base Plate
For the base plate we use 19 mm thick black MDF. It gives stability to the case from inside and we use it to mount the pcb and the LED-modules on it. The black color makes a good contrast to the brightness of the LEDs.

#### Back Plate
For the back plate we use solid PVC. It is water resistant, light but also durable and easy to machine. The back plate holds the supply, horn and data sockets as well as the ON/OFF latching switch. You also can add ventilation holes plus grids to maintain a cooling circulation if you want.


## Electronics

### Functional Overview - Display

![functional overview display](https://github.com/Shot-Clock-DLaxV/Open-Shot-Clock/blob/main/assets/functional_overview_display.pptx.svg)

### PCB Display

![PCB Display](https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/PCB_Display.pptx.svg)

#### Micro Controller
We take a Heltec Lora 32 v2.1 433 mhz (ESP32 with  Lora Module) as the brain and wireless communicator. It is important to use 433 mhz Lora modules because they are not as sensitive to disturbances as boards with higher frequencies. In the current state of the software the Lora module is just listening for incoming massages containing the number to display and the brightness in which the display should do it. The Lora 32 also runs a local Wifi network to make changes in the settings by smart phone or laptop and browser. It also offers the possibility to do firmware updates OTA (over the air). Recently Heltec published an upgrade of the Heltec Lora 23 board (V3). Due to the update the pin configuration changed and the V3 is not compatible with the current design. This issue has to be tackled in the future.

[Heltec Lora 32 V2](https://heltec.org/project/wifi-lora-32/)

[Hardware Updates Log (pinouts and schematics)](https://docs.heltec.org/en/node/esp32/dev-board/hardware_update_log.html#wifi-lora-32-hardware-update-logs)

#### Step Down
For regulating the fluctuating voltage  (11V ~ 13V) from the batterie to the 3.3V level of the Micro Controller and other components we use LM2596S DC-DC regulator-modules. For the LEDs and the Horn it is not necessary to regulate the voltage.

#### TTL to RS485
The TTL to RS485 module is connected to the Lora 32 via serial. It offers a second way to communicate with the Open Shot Clock Controller. A wire connection with RS485 is much more stable and reliable as the wireless Lora connection. In theory the maximal distance which is reliably covered is about 1200m. This is more than enough for our use case. Because we have so much buffer we do not daisy-chane the receivers like it is normally done in Modbus-networks, we connect them in star-formation. To send an receive messages via RS485 this module is connected via RX2/TX2 to the Lora 32 board. In the code it is integrated like a normal serial communication. For the display the TTL to RS485 is mainly used to receive commands from the controller.

#### PCA9685
The PCA9685 is connected with the controller over I2C and has 16 PWM outputs. We need the PWM signal for the mosfet driver.

[Technical Documentation by Adafruit](https://learn.adafruit.com/16-channel-pwm-servo-driver?view=all)

#### Mosfet Modules
We use 4 mosfet-modules of the type YYNMOS-4 with 4 channels each. So in sum we have 16 of the 12V-PWM channels available. 14 of them are used to drive the two 7-segment-LED-digits, one is used to drive the horn and one is actual free. It is reserved for driving a fan to maintain cooling the inside of the case (if this is proved necessary by testing). You can choose how you want to connect the loads like the LED-modules or the horn to the Driver. You can use the terminals on the mosfet-modules to connect them, this is recommended e.g. for the horn, but you can also use the sockets on the bottom of display-pcb e.g. for the LED-modules. The inputs are connected to 16 PCA9685 channels.

Details:
- Input signal voltage: 3V ~ 20V
- 4 Channels each
- Input current: above 5mA
- Output voltage: 5V ~ 36V (Current: within 5A, Max. current is 20A. When current is over 5A, please add heat sink).

Because our horn is just in use for very short time frames we don´t need the heat sinks on the mosfets.

For more information about YYNMOS-4 mosfet-modules check out this [documentation](https://robojax.com/learn/arduino/?vid=robojax_YYNMOS-4_MOSFET_PWM) by Robojax.

#### Diodes

The two 1N4004 diodes are integrated as so called "[flyback diodes](https://en.wikipedia.org/wiki/Flyback_diode)". The are places across the two potential inductive loads (horn/fan) we switch with the mosfets. This eliminates the sudden voltage spike seen across this inductive loads when we switch them off. Be attentive to install them properly polarized.


### LEDs

<img src="https://ae01.alicdn.com/kf/H7a00392f404e4280b536b4d8a7e250c4s/4-Teile-los-10-Zoll-7-Segment-Digital-Display-LED-Modul-Gr-e-150-260mm-f.jpg_Q90.jpg_.webp" width=60% height=60%>

For LEDs we use pre-manufactured single-color 12V [10" 7-segment LED-modules from Aliexpress](https://de.aliexpress.com/item/1005002126565517.html?spm=a2g0o.cart.0.0.202b4ae4v7MJnQ&mp=1&gatewayAdapt=glo2deu). We have tested several LED options for 5, 12 and 24V like WS2812B/WS2815-stripes, SK6812-striepes, SMD-5054-LED-stripes, P5 Full Color LED-Modul Matrix and the pre-mmanufactred 7-segment LED-modules. The  LED-modules from Aliexpress won the comparison. They are bright but also highly efficient and also very durable/resistible. They are coming with a 2-pin plug so we have chosen matching sockets for easy installation on the pcb. They are available in a wide range of different heights and colors. The 10" white LED-modules seem to be the best compromise between cost, brightness/visibility, handling and consumption. White ones are the brightest ones, they are perfectly visible outdoor in sunny conditions. We also tested red LED-modules, they could be a good option, too. We also tested the orange ones, they are less bright than the white and the red ones, but eventually they could work too, but they are not recommended by us because we don´t really know. Please let us know if you can gain experience with them. Other colors seem to be less bright so they are also not recommended by us. The white LED-modules are 13W max consumption for a two digit display resulting in 1.1A current. This mean displaying a '88' in full brightness. For the average consumption we calcualte with a factor of 0.6 resualting in a consumption of 7.8W or 0.66A at around 12V.

You could also choose bigger modules, but be aware you have to handle the higher consumption (electronics capability and battery discharge) and the cases need to be redesigned. This would result in a cost increase.

#### Attention!!

At all LED-modules delivered the colors for ground and 12V where interchanged, be aware to solder the sockets accordingly to your LED-modules onto the pcb! You can test the polarity with the help of a 12v supply, just try both options

### Momentary Latching Switch

<img src="https://m.media-amazon.com/images/I/51TzHRcAG1L._AC_SL1000_.jpg" width=40% height=40%> <img src="https://m.media-amazon.com/images/I/51ZuHIDKgML._AC_SL1000_.jpg" width=40% height=40%>

The [momentary latching switch](https://www.amazon.de/dp/B07QM53HK6/ref=emc_b_5_t?th=1) is a good choice because the switch is sufficiently protected against impact damage. We also tested switches which were far more outside of the case. They got damaged after some time. It is also nice that it indicates the display is turned on or off by the integrated light. So when an issue occurs it helps you to find out where the problem might come from, is it inside or outside the display. The momentary latching switch comes with its own socket with preassembled colored cables. This is convenient, you can connect it easily to the display-pcb terminals (don´t forget the terminal ferrules) or you might want to choose an installation between the DC input socket and the display-pcb, as you like. If you want to gain more space for the installation you could also use the blade sockets for the installation without using the preassembled socket. 

#### Attention!!

It is possible to plug the socket onto the switch in a reversed orientation. You have to avoid this!! See the manual in the documentation folder for more information.

### Cables, Plugs and Sockets

#### DC Cables

All cables we used inside and outside the case for DC purpose of one display are build from one very tough 5 m outdoor DC 15A max Cable extension. So we cut it in peaces, round about 2.5 m for DC IN with the 12V car connector on one side. There is a fuse holder inside the connector. The Fuse can be changed to your needs. For the connection between display and horn we cut off round about 1.5 m and the last meter is cut in half for inside installation. The car connector socket we do not need. To make the inside cable more flexibel you can take of the black cable insulation. For a more clean cable management it you might want to cut the taken off insulation in several 10 mm peaces and put them back on the two wires with a distances of about 5 cm.

#### DC Plugs and Sockets

As the best available plug and socket combination for our project we have identified the [Neutrik PowerCON TRUE1 connectors series](https://www.neutrik.de/de-de/neutrik/produkte/powercon). We know they are normally used for mains power, but they are the most robust and convenient outdoor connectors we could find so we just use them with two instead of three headers. Make sure you connect the same pins on the socket and the plugs.

In terms of saving money we decided to use the Varytec equivalent products by [Thomann](https://www.thomann.de/gb/index.html). For not EU based purchase you can use the original products by Neutrik or other equivalents.

<img src="https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/Varytec_Real_CM.JPG" width=20% height=20%> <img src="https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/Varytec_Real_PF.JPG" width=20% height=20%> <img src="https://www.neutrik.de/uploads/media/500x/07/3797-SCNAC-MPX_closed.png?v=3-0?v=201608011354" width=30% height=30%>

 For DC IN we take the [Varytec Real CM](https://www.thomann.de/de/varytec_real_cm.htm) socket with the [Varytec Real PF](https://www.thomann.de/de/varytec_real_pf.htm) plug and the [Neutrik SCNAC-MPX](https://www.neutrik.de/de-de/product/scnac-mpx) sealing. This combination is normal D-Type style.

<img src="https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/Varytec_Real_CF.JPG" width=20% height=20%> <img src="https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/Varytec_Real_PM.JPG" width=20% height=20%> <img src="https://www.neutrik.de/uploads/media/500x/06/3796-SCNAC-FPX_open.png?v=2-0?v=201608011354" width=30% height=30%>

For horn out we use the [Varytec Real CF](https://www.thomann.de/de/varytec_real_cf.htm) socket with the [Varytec Real PM](https://www.thomann.de/de/varytec_real_pm.htm) plug and the [Neutrik SCNAC-FPX](https://www.neutrik.de/de-de/product/scnac-fpx) sealing. Be aware they are not the same size like the normal D-Type sockets. 

For the installation inside the display case please use blade sockets for the connection to the bushing and insulated terminal ferrules for the connection to the terminals on the display-pcb. For the assembly of the outside cables just follow the instructions.

You can also use other combinations of sockets and plugs as well e.g. an suitable XLR product series or others. 

#### Attention!!

Never ever connect mains power to the display directly!!

#### RJ45 Sockets and Data Cables

For the RJ45 cable bushing are several options available, some you can find listed below with the matching retrofit cable carriers. The cable carriers make the connection waterproof and protects the plug against ripping out and damage the plug.  You have to see which one of them suits your needs best and is also available for you. Most options are designed matching the D-Type dimensions which we integrated to our design. If you choose one which is not D-Type than you have to adjust the design of the socket plate. It is required to use a RJ45 cable bushing with a 90° socket inside. Some sealing protection is also suitable for outdoor use. 


<img src="http://www.seetronic.com/upload/2022083111092163.jpg" width=30% height=30%> <img src="http://www.seetronic.com/upload/2022083111072239.jpg" width=30% height=30%> <img src="http://www.seetronic.com/upload/2022083111065482.jpg" width=30% height=30%> 

* [Seetronic SE8FDYH-16](http://www.seetronic.com/productsd-tid-29-pid-554.html) (old) | [SE8MC-02-B-NEW](http://www.seetronic.com/productsd-tid-29-pid-550.html) (black) or [SE8MC-02-NEW](http://www.seetronic.com/productsd-tid-29-pid-549.html) (silver)

<img src="http://www.seetronic.com/upload/2022083111134664.jpg" width=30% height=30%> <img src="http://www.seetronic.com/upload/2022083111072239.jpg" width=30% height=30%> <img src="http://www.seetronic.com/upload/2022083111065482.jpg" width=30% height=30%> 

* [Seetronic SE8FDYH-61-B-NS](http://www.seetronic.com/productsd-tid-29-pid-560.html) (update) | [SE8MC-02-B-NEW](http://www.seetronic.com/productsd-tid-29-pid-550.html) (black) or [SE8MC-02-NEW](http://www.seetronic.com/productsd-tid-29-pid-549.html) (silver)

<img src="http://www.seetronic.com/upload/2022083111211879.jpg" width=30% height=30%> <img src="http://www.seetronic.com/upload/2022083111201194.jpg" width=30% height=30%>

* **[Seetronic SE8FD05-2](http://www.seetronic.com/productsd-tid-30-pid-565.html) (silver/one-hand-upgrade of SE8FDH) | [SE8MC-05-NEW](http://www.seetronic.com/productsd-tid-30-pid-563.html) (silver/one-handed SE8MC) - we recommend this one**

<img src="https://www.neutrik.de/uploads/media/500x/00/5450-ne8fdp-r.jpg?v=1-0?v=201608011354" width=30% height=30%> <img src="https://www.neutrik.de/uploads/media/500x/04/13344-SE8FD-TOP.jpg?v=1-0?v=201608011354" width=30% height=30%> <img src="https://www.neutrik.de/uploads/media/500x/08/13298-NE8MX.jpg?v=1-0?v=201608011354" width=30% height=30%>

* [NE8FDP-R](https://www.neutrik.de/de-de/product/ne8fdp-r) (silver) + [SE8FD-TOP](https://www.neutrik.de/de-de/produkt/se8fd-top) | [NE8MX](https://www.neutrik.de/de-de/product/ne8mx) (silver)

<img src="https://www.neutrik.de/uploads/media/500x/00/5470-ne8fdp-r-b.jpg?v=1-0?v=201608011354" width=30% height=30%> <img src="https://www.neutrik.de/uploads/media/500x/04/13344-SE8FD-TOP.jpg?v=1-0?v=201608011354" width=30% height=30%> <img src="https://www.neutrik.de/uploads/media/500x/07/12857-NE8MX-B.jpg?v=1-0?v=201608011354" width=30% height=30%>

* [NE8FDP-R-B](https://www.neutrik.de/de-de/product/ne8fdp-r-b) (black) + [SE8FD-TOP](https://www.neutrik.de/de-de/produkt/se8fd-top) | [NE8MX-B](https://www.neutrik.de/de-de/produkt/ne8mx-b) (black)

You can also find lots of [D-Type](https://de.aliexpress.com/w/wholesale-ethernet-socket-d%2525252dtype.html?catId=0&initiative_id=SB_20230215115123&SearchText=ethernet+socket+d-type&spm=a2g0o.productlist.1000002.0) ethernet sockets and [other types](https://de.aliexpress.com/item/1005004719296471.html?spm=a2g0o.productlist.main.49.12014303rqcHKI&algo_pvid=2df53585-c507-46cc-a4e6-ce68dd36af76&aem_p4p_detail=2023021509531411158795321222200008455854&algo_exp_id=2df53585-c507-46cc-a4e6-ce68dd36af76-24&pdp_ext_f=%7B%22sku_id%22%3A%2212000030222959654%22%7D&pdp_npi=3%40dis%21EUR%211.45%211.16%21%21%21%21%21%402102160416764835947633712d074f%2112000030222959654%21sea%21DE%214210020672&curPageLogUid=dG4Z4433fGXW&ad_pvid=2023021509531411158795321222200008455854_5&ad_pvid=2023021509531411158795321222200008455854_5) on Aliexpress. They are likely less expensive but you have to be sure they meet all requirements. Additionally it´s recommended to use cable carriers which you can assemble without cutting off the RJ45 plug. I mention this because it happend to us that we bought the wrong ones and than we needed the special tooling to assemble the plug back to the cable. Please avoid this pitfall.

As cables you can use normal ethernet cables retrofitted with the cable carriers. Make sure the cables are long enough for your purpose. For reference, the average length section of the boards of a boxlacrosse rink  from centre to behind one goal is round about 42m, differences of height not included. Make always sure you have a bit more than you think you will need.


### Horn

<img src="https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/horn.jpg" width=40% height=40%>

The horn we use is a normal 12v car horn by Hella. We have chosen this horn because it is cheap but also loud. It has no right or wrong polarity so you can install the Ground and 12V wire as you want.

Details:

- Volume: 113dB
- Voltage: 12v
- Power consumption: 42W - 3.5A
- Frequency range: 350Hz - low tone

We assume there will be a starting current higher than the normal current. We haven´t measured it yet but we think it could be around 2 or 3 times higher. This would result in a current of around 10A for a very short time period. The mosfets and the batteries we recommend should handle this pretty well. Also the momentary latching switch have to be capable to handle the current. It is stated with 5A max, but due to the very short time frame the higher current occur it should also resist it. Up to now we hadn´t any issue with it.

### Functional Overview - Controller

![functional overview controller](https://github.com/Shot-Clock-DLaxV/Open-Shot-Clock/blob/main/assets/functional_overview_controller.pptx.svg)

### PCB Controller Upper

![PCB Controller Upper](https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/PCB_Controller_Upper.pptx.svg)

### PCB Controller Lower

![PCB Controller Lower](https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/PCB_Controller_Lower.pptx.svg)

### PCB Junction

![PCB Junction](https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/PCB_Junction.pptx.svg)

#### Micro Controller
We take a Heltec Lora 32 v2.1 (ESP32 with  Lora Module) as the brain and wireless communicator. It counts down and can process button inputs to control the shot clock. It is important to use 433 mhz Lora modules because they are not as sensitive to disturbances as boards with higher frequencies. In the current state of the software the Lora module is just sending massages containing the number to display and the brightness in which the display should do it. It also runs a local Wifi network to make changes in the settings by smart phone or laptop and browser. It also offers the possibility to do firmware updates OTA (over the air) and control the Shot Clock. Recently Heltec published an upgrade of the Heltec Lora 23 board (V3). Due to the update Pin configuration changed and the V3 is not compatible. This issue has to be tackled in the future.

[Heltec Lora 32 V2](https://heltec.org/project/wifi-lora-32/)

[Hardware Updates Log (pinouts and schematics](https://docs.heltec.org/en/node/esp32/dev-board/hardware_update_log.html#wifi-lora-32-hardware-update-logs)

#### TP4056
The TP4056 is for charging management for the lipo. The Lora 32 has it´s own charger, but up to now it was not possible for us to find a good solution to enable charging by the onboard charger but switching off the Lora 32, so we chose the tp4056 for this job and added a switch.

#### LDO SOT23-5
The low-dropout regulator is regulating the fluctuating voltage from the lipo down to 3.3V for the input of the Lora 32.

#### TTL to RS485
The TTL to RS485 module is connected to the Lora 32 via serial. It offers a second way to communicate with the Open Shot Clock Controller. A wire connection with RS485 is much more stable and reliable as the wireless Lora connection. In theory the maximal distance which is reliably covered is about 1200m. This is more than enough for our use case. Because we have so much buffer we do not daisy-chane the receivers like it is normally done in Modbus-networks, we connect them in star-formation. To send an receive messages via RS485 this module is connected via RX2/TX2 to the Lora 32 board. In the code it is integrated like a normal serial communication. In the RS485 junction the TTL to RS485 modules are mainly used to send commands to the displays. We have three possible RS485 outputs so we can connect max 3 Displays via wire.

#### Ethernet Sockets and Wires
We use Ethernet sockets and wires because they are very suitable to transmit RS485 messages, easily available and there are many matching accessories like cable-pull-reliefs.


## 3D Printing

The 3d printing files you can find in the documentation folder. We used different printers for prototyping parts eg. Prusa i3 MK3S, Prusa Mini or BIBO. When using filament with carbon additives you should use a hardened steel nozzle with a proper diameter. I used a 0.6mm [Nozzle X](https://www.amazon.de/gp/product/B07WX479Z2/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) by Genuine with no issues up to date. For slicing we used PrusaSlicer 2.5.0 for the here presented examples, but we also used others. Please be aware that you have to find your one matching settings for printing with your own printer. The following advice shall just be seen as guidelines and might differ from your settings.

### Structural Parts

For most structural parts we used the [extrudr® BDP ø1.75mm Greentec PRO CARBON](https://www.amazon.de/extrudr%C2%AE-%C3%B81-75mm-0-8kg-Greentec-Carbon/dp/B07R6TDJ1L?pd_rd_w=HgGCa&content-id=amzn1.sym.995b3ade-87fd-4685-9950-c7995e7b483c&pf_rd_p=995b3ade-87fd-4685-9950-c7995e7b483c&pf_rd_r=T7D9C822Z4E1YM986XE0&pd_rd_wg=YbhJX&pd_rd_r=ada2d944-da36-4d1b-bc0a-382866a7fe6d&pd_rd_i=B07R6TDJ1L&psc=1&ref_=pd_bap_d_grid_rp_0_1_t) filament. It is specified as durable against heat and also impact resistant due to the carbon additive. Also it is nearly easy printable as PLA. I like its mate finish which fits perfectly to our design and the haptic is great.

We had the luck to get free samples of Nylon SLS printed corner joints by [PCBWay](https://www.pcbway.com/). I´m not lying, they are totally perfect as you can see in the picture below. Due to its much better layer adhension the SLS printed parts are a way more impact resistant than the FDM printed ones. When money is no issue for you, you should give them a try. But I recommend to be very sure about the design of the corner jigs fit perfect to your aluminium profiles otherwise you could waste a lot of money when you have two order them more than ones because they are not cheap.

<img src="https://devdrik.de/wp-content/uploads/2022/11/IMG20221120162716-1536x2048.jpg" width=40% height=40%>

Nevertheless you can use any other material for 3d printing which meets the above mentioned requirements. Please let us know, if you tested other materials positively. Following I will sum up some of my print settings for exemplary structural parts. 

#### Lower and Upper Corner Joints

<img src="https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/3d_printed_corner_joint.jpg" width=70% height=70%>

I put one upper and one lower corner joint each on the plater for one print. Due to the geometry of the parts they tend to warp during print so I´ve added the pretty big wind shield. 

<img src="https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/Screenshot_PrusaSlicer_Corner_Joints.png" width=100% height=100%>

Print Plate: Textured Metal

- Printer settings: 0.3mm QUALITY @0.6  nozzle MK3 (modified)
- Filament: Extrudr GreenTEC Pro Carbon

- Layers and perimeters
  - Layer height: 0.3
  - First layer height: 0.2
  - Perimeters: 6
  - Solid layers: Top 4 / Bottom 4
  - Minimum shell sickness: Top 0.9 mm / Bottom 0.6 mm
  - Avoid crossing perimeters: yes

- Infill
  - Fill density: 30%
  - Fill pattern: Gyroid

- Skirts and brim
  - Loops (minimum): 1
  - Distance from brim/object: 2 mm
  - Skirt height: 100 layers
  - Draft shield: enabled

- Advanced
  - Elephant foot compensation: 0.2

- Filament Settings
  - Nozzle First layer: 235 °C
  - Nozzle Other layers: 230 °C
  - Bed First layer: 70 °C
  - Bed Other layers: 60 °C

#### Tripod Flange

<img src="https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/3d_printed_flange.jpg" width=70% height=70%>

I put only one flange on the plater for one print and printed the inner part of the flange separately. To avoid scratches while assembling the part I orientated the seams to the back of the part. A wind shield should not be necessary.

<img src="https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/Screenshot_PrusaSlicer_Flange.png" width=100% height=100%>

Print Plate: Textured Metal

- Printer settings: 0.4mm QUALITY @0.6  nozzle MK3 (modified)
- Filament: Extrudr GreenTEC Pro Carbon

- Layers and perimeters
  - Layer height: 0.4
  - First layer height: 0.2
  - Perimeters: 4
  - Solid layers: Top 4 / Bottom 4
  - Minimum shell sickness: Top 0.9 mm / Bottom 0.6 mm
  - Avoid crossing perimeters: yes
  - Seam position: Rear

- Infill
  - Fill density: 40%
  - Fill pattern: Gyroid

- Advanced
  - Elephant foot compensation: 0.4

- Filament Settings
  - Nozzle First layer: 225 °C
  - Nozzle Other layers: 225 °C
  - Bed First layer: 60 °C
  - Bed Other layers: 60 °C


#### Ventilation Grid

<img src="https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/3d_printed_ventilation_grid.jpg" width=70% height=70%>

If you want you can print more than one grid in one go. 

<img src="https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/Screenshot_PrusaSlicer_Ventilation_Grid.png" width=100% height=100%>

Print Plate: Textured Metal

- Printer settings: 0.3mm QUALITY @0.6  nozzle MK3 (modified)
- Filament: Extrudr GreenTEC Pro Carbon

- Layers and perimeters
  - Layer height: 0.3
  - First layer height: 0.2
  - Perimeters: 2
  - Solid layers: Top 5 / Bottom 5
  - Minimum shell sickness: Top 0.9 mm / Bottom 0.6 mm

- Infill
  - Fill density: 100%
  - Fill pattern: Rectilinear

- Advanced
  - Elephant foot compensation: 0.2

- Filament Settings
  - Nozzle First layer: 225 °C
  - Nozzle Other layers: 225 °C
  - Bed First layer: 60 °C
  - Bed Other layers: 60 °C

#### Type and Socket Plates

<img src="https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/Screenshot_PrusaSlicer_Type_Socket_Plate.png" width=70% height=70%>

I put one Type Plate and one Socket Plate on one Plater. Be aware that the Type Plate is not the same for both, it differs in the No. of the Shot Clock. 

<img src="https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/Screenshot_PrusaSlicer_Ventilation_Grid.png" width=100% height=100%>

Print Plate: Textured Metal

- Printer settings: 0.3mm QUALITY @0.6  nozzle MK3 (modified)
- Filament: Extrudr GreenTEC Pro Carbon

- Layers and perimeters
  - Layer height: 0.3
  - First layer height: 0.2
  - Perimeters: 2
  - Solid layers: Top 5 / Bottom 5
  - Minimum shell sickness: Top 0.9 mm / Bottom 0.6 mm

- Infill
  - Fill density: 100%
  - Fill pattern: Rectilinear

- Advanced
  - Elephant foot compensation: 0.4

- Filament Settings
  - Nozzle First layer: 225 °C
  - Nozzle Other layers: 225 °C
  - Bed First layer: 60 °C
  - Bed Other layers: 60 °C


### Controller Shells

<img src="https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/Screenshot_PrusaSlicer_Controller_Case.png" width=100% height=100%>

Print Plate: Textured Metal

- Printer settings: 0.3mm QUALITY @0.6  nozzle MK3 (modified)

- Layers and perimeters
  - Layer height: 0.3
  - First layer height: 0.2
  - Perimeters: 2
  - Solid layers: Top 4 / Bottom 4
  - Minimum shell sickness: Top 0.9 mm / Bottom 0.6 mm

- Infill
  - Fill density: 40%
  - Fill pattern: Gyroid

- Advanced
  - Elephant foot compensation: 0.3

- Filament Settings
  - Nozzle First layer: 225 °C
  - Nozzle Other layers: 225 °C
  - Bed First layer: 60 °C
  - Bed Other layers: 60 °C

### Sealings Corner Joint

<img src="https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/3d_printed_sealings_corner_joints.jpg" width=100% height=100%>

For most sealings we used the TPU [Flex 45 Sample 50g](https://die-3d-druckerei.de/produkt/flex-45-sample-50g) filament by TND3D. Buying a whole spool would be by far to much, even the sample is sufficient for more sealings than you need for two sets of displays. This TPU filament is shore 45D which is equivalent to round aboud 94A. It is pretty hard, maybe too hard but on the other hand this filament is relative easy to print.

<img src="https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/Screenshot_PrusaSlicer_Sealings_Corner_Joints.png" width=100% height=100%>

Print Plate: Smooth Metal

- Printer settings: 0.2mm QUALITY @0.6  nozzle MK3 (modified)
- Filament: Generic FLEX (modified)

- Layers and perimeters
  - Layer height: 0.2
  - First layer height: 0.2
  - Perimeters: 2
  - Solid layers: Top 0 / Bottom 0

- Infill
  - Fill density: 0%

- Skirt and brim
  - Loops (minimum): 0

- Speed
  - Perimeters: 20 mm/s
  - Small perimeters: 20 mm/s
  - External perimeters: 20 mm/s
  - Support material: 20 mm/s
  - Gap fill: 20 mm/s
  - First layer speed: 20 mm/s

- Advanced
  - Elephant foot compensation: 0.4

- Filament Settings
  - Nozzle First layer: 245 °C
  - Nozzle Other layers: 240 °C
  - Bed First layer: 70 °C
  - Bed Other layers: 60 °C

## Webserver and Settings

### Webserver

Both Lora 32 set up a webserver. You can join their WiFi and enter some setting sides, the OTA update side and at the controller WiFi also a controller interface.

Addresses:
- Test Page: 192.168.4.1
- Channel Change: 192.168.4.1/channel/
- Settings (Brightness): 192.168.4.1/settings/
- OTA Updates: 192.168.4.1/update/
- Controller Interface (only controller WiFi): 192.168.4.1/controller/

## Accessories

### Batteries

Batteries are a vital part of the shot clock setup. We found out that external batteries would be the best compromise. The displays can be designed thinner without reserving space for battery packs inside the case. It´s safer to use, charge and store them when they are external. If you wand or need you can have more than one set of batteries and just exchange nearly discharged batteries with charged ones during a game break to expand the time in service in a remote situation. It also makes the swap between batterie and power supply easy.

Beside the advantages there are also disadvantages to be covered with solutions when placing the batteries outside of the case. External batteries need to be water proof or has to be protected against water damage, especially in outside use. So if the batterie is not protected against water by itself we recommend a water and fire resistant [bag like this](https://www.amazon.de/gp/product/B07Q3Q3SK7/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1).

When choosing a batterie you have to consider that the batterie is 12V, how much capacity the batterie has which is directly resulting in the maximal time in service per single charge and the maximal power the batterie can deliver.

For the calculation of time in service per single charge we calculated an average load of 0.8A at 12V for a 10"-two-digit Display. The load maximum we estimated is at about 8A due to the starting current of the 42W / 3.5A horns.

We can recommend two 12v batteries:

#### Fox Halo 96K POWER PACK

<img src="https://foxcdn.blob.core.windows.net/fox-media/9389/halo-power_96k_cu01.jpg" width=60% height=60%>

The [Fox Halo 96k Power Pack](https://www.foxint.com/home/product/fox-halo-96k-power-pack) is the heavy lifting batterie pack in our quiver. Its 26Ah capacity result into minimum 22h in service at an average load of 0.8A and 1/3 capacity safety factor. Although they are designed for outdoor use, it is not explicitly stated that the batteries are waterproof so we recommend the fire and water resistant bag already mentioned above. You can charge the batterie pack either with the original 15V wall charger or a USB-C PD charger. When you get one batterie pack for around 180€ it is a good deal for lots of capacity.

Some more details:
- Capacity: 307.2Wh / 26Ah @12V/96000mAh @3.2V 
- Dimensions: 209mm x 157mm x 72mm
- Weight: 3kg
- DC Input: 12-24V/2A max
- Cigarette Lighter Socket Output 1 & 2: 12V 13A max
- USB-C Input: DC5V/3A 9V/3A 15V/3A 20V/2.25A
- USB-C Output: DC5V/3A 9V/3A 12V/3A 15V/3A 20.3V/3A
- USB Output1: DC3.6-6.5V/3A 6.5-9V/2A 9-12V/1.5A
- USB Output2: DC5V/2.4A

#### Total Cool

<img src="https://totalcool.co.uk/TC/wp-content/uploads/Totalpower-144-Klarna.png" width=60% height=60%>

The [Total Cool 144](https://totalcool.co.uk/shop/power-sources/totalpower-144/) is smaller and easy to handle, nevertheless it has 144Wh capacity and a waterproof case which makes it pretty suitable for our use case. The 144Wh bring in power for a minimum time in service of about 13h at an average load of 0.8A and 1/3 capacity safety factor. You can charge the batterie pack with the original 15V wall charger in about 4h. When you get it for around 130€ each it is a good deal. All in all the price is higher per Ah than for the Fox Halo 96k, but it is also more practical. 

Some more details:
- Capacity: 144Wh / 16Ah @12V/38000mAh @3.7V
- 12V Steckdose Ausgang: 12V 15A max
- Dimensions: 175mm x 105mm x 42mm
- Weight: 0.85kg
- Cigarette Lighter Socket Output: 12V 15A max
- USB Outputs: 5 V 2.4 A 5 V/1 A 5 V/2.1 A
- DC Input: 15V

You don´t need a waterproof bag for this batterie, but it´s recommended to place the batter not directly on the ground, when it is raining. Better mount it over ground highed and face the sockets faced to the ground.

### Tripod

<img src="https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/Tripod_set.JPG" width=60% height=60%>

For easy setup and better visibility on the field we use professional speaker stands with a 35 mm rod like this [set](https://www.thomann.de/gb/millenium_bs2211b_mkii_set.htm?shp=eyJjb3VudHJ5IjoiZ2IiLCJjdXJyZW5jeSI6NCwibGFuZ3VhZ2UiOjJ9&reload=1). When you setting it up you have to be aware of the risk that it can fall down and hurt people when it gets windy or it is not set up properly. Make sure this won´t happen.


