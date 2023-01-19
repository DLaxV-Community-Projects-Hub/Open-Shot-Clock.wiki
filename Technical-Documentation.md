# Mark3

## Electronics

### Functional Overview - Display

![functional overview display](https://github.com/Shot-Clock-DLaxV/Open-Shot-Clock/blob/main/assets/functional_overview_display.svg)

#### Micro Controller
We take a Heltec Lora 32 v2.1 (ESP32 with  Lora Module) as the brain and wireless communicator. It also runs a local Wifi network to make changes in the settings by smart phone or laptop and browser. It also offers the possibility to do firmware updates OTA (over the air). Recently Heltec published an upgrade of the Heltec Lora 23 board (V3). Due to the update Pin configuration changed and the V3 is not compatible. This issue has to be tackled in the future.

[Heltec Lora 32 V2](https://heltec.org/project/wifi-lora-32/)

[Hardware Updates Log (pinouts and schematics)](https://docs.heltec.org/en/node/esp32/dev-board/hardware_update_log.html#wifi-lora-32-hardware-update-logs)


#### TTL to RS485
The TTL to RS485 module is connected to the Lora 32 via serial. It offers a second way to communicate with the Open Shot Clock Controller. A wire connection with RS485 is a much more stable and reliable as the wireless Lora connection. For the display the TTL to RS485 is mainly used to receive commands from the controller.

#### PCA9685
The PCA9685 is connected with the controller over I2C and has 16 PWM outputs. We need the PWM signal for the mosfet driver.

#### Mosfet Modules
The Mosfet Modules are used to switch on and off the 14 LED Modules and the horn. Mosfets are also capable to dimm the LED so we can adjust the brightness by changing the PWM signal from the PCA9685 when we use the LEDs indoor. Theoretically the last of the 16 outputs can be used as the supply for a fan in terms of cooling the inside of the case (if neccessary).


### Functional Overview - Controller

![functional overview controller](https://github.com/Shot-Clock-DLaxV/Open-Shot-Clock/blob/main/assets/functional_overview_controller.svg)

#### Micro Controller
We take a Heltec Lora 32 v2.1 (ESP32 with  Lora Module) as the brain and wireless communicator. It counts down and can process button inputs to control the shot clock. It also runs a local Wifi network to make changes in the settings by smart phone or laptop and browser. It also offers the possibility to do firmware updates OTA (over the air) and control the Shot Clock. Recently Heltec published an upgrade of the Heltec Lora 23 board (V3). Due to the update Pin configuration changed and the V3 is not compatible. This issue has to be tackled in the future.

[Heltec Lora 32 V2](https://heltec.org/project/wifi-lora-32/)

[Hardware Updates Log (pinouts and schematics](https://docs.heltec.org/en/node/esp32/dev-board/hardware_update_log.html#wifi-lora-32-hardware-update-logs)

#### TP4056
The TP4056 is for charging management for the lipo. The Lora 32 has it´s own charger, but it was not possible to find a good solution to enable charging but switching off the Lora 32, so we chose the tp4056 for this job.

#### LDO SOT23-5
The low-dropout regulator is regulating the fluctuating voltage from the lipo down to 3.3V for the input of the Lora 32.

#### TTL to RS485
The TTL to RS485 module is connected to the Lora 32 via serial. It offers a second way to communicate with the Open Shot Clock Controller. A wire connection with RS485 is a much more stable and reliable as the wireless Lora connection. In the RS485 junction the TTL to RS485 modules are mainly used to send commands to the displays. We have three possible RS485 outputs so we can connect max 3 Displays via wire.

#### Ethernet Sockets and Wires
We use Ethernet sockets and wires because they are very suitable to transmit RS485 messages and easy available.

### LEDs

