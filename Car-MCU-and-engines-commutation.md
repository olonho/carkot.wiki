Car engine activation, rotation speed and direction are controlled by MCU GPIO pins.
I've chosen to use GPIO port B for controlling engines.
Its pins has the following responsibilities:
* PB4 - enables engine on logical level 1. Disables engine on logical level 0.
* PB5 - sets rotation direction to forward on logical level 1.
* PB6 - sets rotation direction to backward on logical level 1.
If PB5 and PB6 have the same logical level at the same time then engine doesn't rotate.
To control speed of engines rotation do PWM on PB4.

We can control all the logical things using MCU GPIO pins but this pins can't supply enough power for our engines. I guess MCU would just burn if we connect GPIO pins to the engines. So we need some power source that can be controlled by GPIO pins. This kind of source is called engine driver.
We use [ST L293D](http://www.st.com/content/ccc/resource/technical/document/datasheet/04/ac/22/f9/20/5d/43/a1/CD00000059.pdf/files/CD00000059.pdf/jcr:content/translations/en.CD00000059.pdf) engine driver.

Here is a MCU+L293D+engine commutation scheme. I use this scheme for our cars.
* [paper scheme](https://drive.google.com/open?id=0B-KXDlig5kwVNjJvWXJEV25BZ3M)
* [scheme photo](https://drive.google.com/open?id=0B-KXDlig5kwVN2xOOGtNVDJCUHM)

Second engine is added quite easily. You just need to attach controlling GPIO pins to ENABLE2, INPUT3, INPUT4 pins of L293D (right IC on the pic below). L293D pins and MCU GPIO pins are directly connected together so you can easily understand how L293D pins behave if you remember about spec on GPIO pins behavior up here.

![](http://api.ning.com/files/2JurkTHbQdyEJc0Us*C9I5BgklPg596Okj8IKIsIa8WQR3T3KTnIIyLYDn9llE4Hao3cvc2vNy2S8ytKUmseZB*S5uMsuuwT/l293dpin.jpeg?width=500)

Here is how to connect the 2nd engine controlled the same way as the 1st:
* Connect PB4 to L293D pin 9
* Connect L293D pin 7 to L293D pin 15
* Connect L293D pin 2 to L293D pin 10
* Connect engine 2 + pin to L239D pin 11
* Connect engine 2 - pin to L293D pin 14

Also you can add one more battery in serial to the current one. This allows to supply more voltage to the engines and speed them up. Also L293D doesn't apply all the Vs voltage to its outputs. For example if I apply 7.5 Vs then I get 5.6 V on each of 2 engines connected to outputs.

Tutorials about our engine driver commutation that I found helpful. Find additional information here.
* [https://learn.adafruit.com/assets/2488](https://learn.adafruit.com/assets/2488)
* [http://www.robotplatform.com/howto/L293/motor_driver_1.html](http://www.robotplatform.com/howto/L293/motor_driver_1.html)
* [http://www.instructables.com/id/Control-your-motors-with-L293D-and-Arduino/step2/Advanced-implementation/](http://www.instructables.com/id/Control-your-motors-with-L293D-and-Arduino/step2/Advanced-implementation/)
* [http://garagelab.com/profiles/blogs/tutorial-l293d-h-bridge-dc-motor-controller-with-arduino](http://garagelab.com/profiles/blogs/tutorial-l293d-h-bridge-dc-motor-controller-with-arduino)