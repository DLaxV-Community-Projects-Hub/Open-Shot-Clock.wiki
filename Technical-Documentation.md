# Electronics

## Functional Overview - Display

![functional overview display](https://github.com/Shot-Clock-DLaxV/Open-Shot-Clock/blob/main/assets/functional_overview_display.svg)

### Micro Controller
We take a Heltec Lora 32 v2.3 (ESP32 with  Lora Module) as the brain and wireless communicator. It also runs a local Wifi network to make changes in the settings by smart phone or laptop and offers also the possibility to do firmware updates OTA (over the air).

### TTL to RS485
The TTL to RS485 module is connected to the Lora 32 via serial. It offers a second way to communicate with the Open Shot Clock Controller. A wire connection with RS485 is a much more stable and reliable as the wireless Lora connection.

### PCA9685
The PCA9685 is connected with the controller over I2C and has 16 PWM outputs. We need the PWM signal for the mosfet driver.

### Mosfet Modules
The Mosfet Modules are used to switch on and off the LED Modules and the horn. Mosfets are also capable to dimm the LED so we can adjust the brightness when we use the LEDs indoor.


## Functional Overview - Controller


## LEDs

