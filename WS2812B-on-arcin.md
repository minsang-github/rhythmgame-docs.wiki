Some arcin firmwares (mine included) allows WS2812B to be controlled over button 9 pins.

Wiring:

![](https://raw.githubusercontent.com/minsang-github/rhythmgame-docs/master/res/arcin_wiring.png)

(image credit: https://rhythm-cons.wiki/w/Connector_Pinouts)

* Connect pin #1 to data in of the light strip.
* Connect pin #2 to ground of the light strip.
* Connect pin #3 to 5V power to the light strip.
* Leave pin #4 not connected.

Additional notes:

* If it doesn't power on, try switching around power and ground.
* WS2812B is directional! Make sure you're connecting to data-in, not data-out.
* You only really need 10-12 lights to have a good & smooth looking "rainbow", as long you have a good way to diffuse them. The one in Dao controllers are perfectly fine.
* In addition to LED strips, you can also by LEDs arranged in a ring.
* There is a limit to how much current the board can supply. Only the first few dozen will light up if you have to many.
* You can also experiment with supplying additional power via a power supply.

Additional references:

* https://github.com/FastLED/FastLED/wiki/Wiring-leds