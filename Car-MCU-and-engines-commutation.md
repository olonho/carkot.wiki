Car engine activation, rotation speed and direction are controlled by MCU GPIO pins.
I've chosen to use GPIO port B for controlling engines.
Its pins has the following responsibilities:
* PB4 - enables engine on logical level 1. Disables engine on logical level 0.
* PB5 - sets rotation direction to forward on logical level 1.
* PB6 - sets rotation direction to backward on logical level 1.
If PB5 and PB6 have the same logical level at the same time then engine doesn't rotate.

We can control all the logical things using MCU GPIO pins but this pins can't supply enough power for our engines. I guess MCU would just burn if we connect GPIO pins to the engines. So we need some power source that can be controlled by GPIO pins. This kind of source is called engine driver.
We use [engine driver IC Datasheet](http://www.st.com/content/ccc/resource/technical/document/datasheet/04/ac/22/f9/20/5d/43/a1/CD00000059.pdf/files/CD00000059.pdf/jcr:content/translations/en.CD00000059.pdf) IC.



Tutorials our engine driver commutation that I found helpful:
* [https://learn.adafruit.com/assets/2488](https://learn.adafruit.com/assets/2488)
* [http://www.robotplatform.com/howto/L293/motor_driver_1.html](http://www.robotplatform.com/howto/L293/motor_driver_1.html)
* [http://www.instructables.com/id/Control-your-motors-with-L293D-and-Arduino/step2/Advanced-implementation/](http://www.instructables.com/id/Control-your-motors-with-L293D-and-Arduino/step2/Advanced-implementation/)
* [http://garagelab.com/profiles/blogs/tutorial-l293d-h-bridge-dc-motor-controller-with-arduino](http://garagelab.com/profiles/blogs/tutorial-l293d-h-bridge-dc-motor-controller-with-arduino)