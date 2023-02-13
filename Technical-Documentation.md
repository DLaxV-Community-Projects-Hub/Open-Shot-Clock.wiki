# Mark3

The Mark3 is the current design state. In the following documentation we try to give you some additional technical information on how the Open Shot Clock is designed and build.


## Case Hardware

### Overview

![Case Overview](https://github.com/Shot-Clock-DLaxV/Open-Shot-Clock/blob/main/assets/case_overview.svg)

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
For the back plate we use solid PVC. It is water resistant, light but also durable and easy to machine. The back plate holds the supply, horn and data sockets as well as the ON/OFF latching momentary switch. You also can add ventilation holes plus grids to maintain a cooling circulation if you want.


## Electronics

### Functional Overview - Display

![functional overview display](https://github.com/Shot-Clock-DLaxV/Open-Shot-Clock/blob/main/assets/functional_overview_display.svg)

### PCB Display

![PCB Display](https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/PCB_Display.svg)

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
We use 4 mosfet-modules of the type YYNMOS-4 with 4 channels each. So in sum we have 16 of the 12V-PWM channels available. 14 of them are used to drive the two 7-segment-LED-digits, one is used to drive the horn and one is actual free. It is reserved for driving a fan to maintain cooling the inside of the case (if this is proved necessary by testing).

For more information about YYNMOS-4 mosfet-modules check out this [documentation](https://robojax.com/learn/arduino/?vid=robojax_YYNMOS-4_MOSFET_PWM) by Robojax.



### Functional Overview - Controller

![functional overview controller](https://github.com/Shot-Clock-DLaxV/Open-Shot-Clock/blob/main/assets/functional_overview_controller.svg)

### PCB Controller Upper

![PCB Controller Upper](https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/PCB_Controller_Upper.svg)

### PCB Controller Lower

![PCB Controller Lower](https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/PCB_Controller_Lower.svg)

### PCB Junction

![PCB Junction](https://github.com/DLaxV-Community-Projects-Hub/Open-Shot-Clock/blob/main/assets/PCB_Junction.svg)

#### Micro Controller
We take a Heltec Lora 32 v2.1 (ESP32 with  Lora Module) as the brain and wireless communicator. It counts down and can process button inputs to control the shot clock. It is important to use 433 mhz Lora modules because they are not as sensitive to disturbances as boards with higher frequencies. In the current state of the software the Lora module is just sending massages containing the number to display and the brightness in which the display should do it. It also runs a local Wifi network to make changes in the settings by smart phone or laptop and browser. It also offers the possibility to do firmware updates OTA (over the air) and control the Shot Clock. Recently Heltec published an upgrade of the Heltec Lora 23 board (V3). Due to the update Pin configuration changed and the V3 is not compatible. This issue has to be tackled in the future.

[Heltec Lora 32 V2](https://heltec.org/project/wifi-lora-32/)

[Hardware Updates Log (pinouts and schematics](https://docs.heltec.org/en/node/esp32/dev-board/hardware_update_log.html#wifi-lora-32-hardware-update-logs)

#### TP4056
The TP4056 is for charging management for the lipo. The Lora 32 has it´s own charger, but it was not possible to find a good solution to enable charging but switching off the Lora 32, so we chose the tp4056 for this job.

#### LDO SOT23-5
The low-dropout regulator is regulating the fluctuating voltage from the lipo down to 3.3V for the input of the Lora 32.

#### TTL to RS485
The TTL to RS485 module is connected to the Lora 32 via serial. It offers a second way to communicate with the Open Shot Clock Controller. A wire connection with RS485 is much more stable and reliable as the wireless Lora connection. In theory the maximal distance which is reliably covered is about 1200m. This is more than enough for our use case. Because we have so much buffer we do not daisy-chane the receivers like it is normally done in Modbus-networks, we connect them in star-formation. To send an receive messages via RS485 this module is connected via RX2/TX2 to the Lora 32 board. In the code it is integrated like a normal serial communication. In the RS485 junction the TTL to RS485 modules are mainly used to send commands to the displays. We have three possible RS485 outputs so we can connect max 3 Displays via wire.

#### Ethernet Sockets and Wires
We use Ethernet sockets and wires because they are very suitable to transmit RS485 messages, easily available and there are many matching accessories like cable-pull-reliefs.



### LEDs

<img src="https://ae01.alicdn.com/kf/H7a00392f404e4280b536b4d8a7e250c4s/4-Teile-los-10-Zoll-7-Segment-Digital-Display-LED-Modul-Gr-e-150-260mm-f.jpg_Q90.jpg_.webp" width=60% height=60%>

As LEDs we use pre-manufactured single-color 12V [10" 7-segment LED-modules from Aliexpress](https://de.aliexpress.com/item/1005002126565517.html?spm=a2g0o.cart.0.0.202b4ae4v7MJnQ&mp=1&gatewayAdapt=glo2deu). We have tested several LED options for 5, 12 and 24V like WS2812B/WS2815-stripes, SK6812-striepes, SMD-5054-LED-stripes, P5 Full Color LED-Modul Matrix and the pre-mmanufactred 7-segment LED-modules. The  LED-modules from Aliexpress won the comparison. They are bright but also highly efficient and also very durable/resistible. They are coming with a 2-pin plug so we have chosen matching sockets for easy installation on the pcb. They are available in a wide range of different heights and colors. The 10" white LED-modules seem to be the best compromise between cost, brightness/visibility, handling and consumption. White ones are the brightest ones, they are perfectly visible outdoor in sunny conditions. We also tested red LED-modules, they could be a good option, too. We also tested the orange ones, they are less bright than the white and the red ones, but eventually they could work too, but they are not recommended by us because we don´t really know. Please let us know if you can gain experience with them. Other colors seem to be less bright so they are also not recommended by us. The white LED-modules are 13W max consumption for a two digit display resulting in 1.1A current. This mean displaying a '88' in full brightness. For the average consumption we calcualte with a factor of 0.6 resualting in a consumption of 7.8W or 0.66A at around 12V.

You could also choose bigger modules, but be aware you have to handle the higher consumption (electronics capability and battery discharge) and the cases need to be redesigned. This would result in a cost increase.

#### Attention!!

At all LED-modules delivered the colors for ground and 12V where interchanged, be aware to solder the sockets accordingly to your LED-modules onto the pcb! You can test the polarity with the help of a 12v supply, just try both options


## 3D Printing

The 3d printing files you can find in the documentation folder. We used different printers for prototyping parts eg. Prusa i3 MK3S, Prusa Mini. When using filament with carbon additives you should use a hardened steel nozzle with a proper diameter. I used a 0.6mm [Nozzle X](https://www.amazon.de/gp/product/B07WX479Z2/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) by Genuine with no issues up to date. For slicing I used PrusaSlicer 2.5.0.

### Structural Parts

For most structural parts we used the [extrudr® BDP ø1.75mm Greentec PRO CARBON](https://www.amazon.de/extrudr%C2%AE-%C3%B81-75mm-0-8kg-Greentec-Carbon/dp/B07R6TDJ1L?pd_rd_w=HgGCa&content-id=amzn1.sym.995b3ade-87fd-4685-9950-c7995e7b483c&pf_rd_p=995b3ade-87fd-4685-9950-c7995e7b483c&pf_rd_r=T7D9C822Z4E1YM986XE0&pd_rd_wg=YbhJX&pd_rd_r=ada2d944-da36-4d1b-bc0a-382866a7fe6d&pd_rd_i=B07R6TDJ1L&psc=1&ref_=pd_bap_d_grid_rp_0_1_t) filament. It is specified as durable against heat and also impact resistant due to the carbon additive. Also it is nearly easy printable as PLA. Nevertheless you can use any other material which meets the above mentioned requirements. Please let us know, if you tested other materials positively. Following I will sum up some of my printing settings for exemplary structural parts. 

#### Lower and Upper Corner Joints

I put one upper and one lower corner joint each on the plater for one print.

- Printer settings: 0.3mm QUALITY @0.6  nozzle MK3 (modified)
- Layer height: 0.3
- First layer height: 0.2
- Perimeters: 6
- Avoid crossing perimeters: yes
- Fill density: 30%
- Fill pattern: Gyroid

#### Tripod Flange

#### Ventilation Grid

### Sealings

For most sealings we used ...

Following you can find some examples of settings we used to print prototype parts:

to be continued...


## Accessories

### Batteries

to be filled soon 

