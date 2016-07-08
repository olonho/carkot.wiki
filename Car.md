Car platform: DFRobot Pirate 4wd. It includes body, wheels, engines, reduction drives.

Motor drivers: ST L293D

Controlling MCU board: STM32F407G-DISC1

Now we'll look at different parts of the car.
***
Assembled car frontal view.
![](https://pp.vk.me/c626423/v626423598/15acf/FszVKnGY0jk.jpg)

1 - USB connector to PC. Use this to power the board from PC/flash MCU/debug MCU.

2 - enable wheel engines power supply. Power supplies are common for MCU and motor driver IC but wheel engines have separate power supply because the require different voltage and high current.
***
Assembled car top view.
![](https://pp.vk.me/c626423/v626423598/15aea/r1AUd-STfPA.jpg)

1 - MCU and engine driver IC power supply. It is usual USB charger for Phones/Tablets/etc. In order to power up the car you need to connect power supply connector to MCU board 5V and GND pins. I haven't checked but it is probably ok to connect the charger to PC USB port (2) too.

2 - USB port for connecting to PC. Use it to power up MCU, debug, flash it.

3 - SB10 solder bridge connectors. Connect them when you power up MCU from (1). Disconnect when you power up MCU from PC. This is needed because when MCU board debug processor doesn't power up MCU until it finds some intelligent USB host connected on (2). If we connect this two connectors then we disable board debug processor. Look here for details: [http://electronics.stackexchange.com/questions/236040/external-power-to-stm32f4-discovery-board](http://electronics.stackexchange.com/questions/236040/external-power-to-stm32f4-discovery-board)

4 - Car engine control connector. This wire connects MCU GPIOS with engine driver IC input pins. So this wire delivers MCU logical commands to engines. Look into car_fmw/src/car_engine.h to find out semantic of signals on each connected GPIO pin.

5 - Car engine driver IC power supply connector. This IC needs 5V that we get from MCU board.

***