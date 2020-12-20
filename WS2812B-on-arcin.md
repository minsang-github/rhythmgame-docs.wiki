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
* Each LED takes about 30 microseconds to update. If you have 60 of them, then it's taking up 1.8 milliseconds of CPU time just to update the LED. If you are using 1000hz polling mode, the processor can miss or delay an input report by a few milliseconds. You should limit to 30 LEDs or so (=0.9ms), maybe even <=24 just to be on the safe side.
* That being said, you only really need 10-12 lights to have a good & smooth looking "rainbow", as long you have a good way to diffuse them. The one in Dao controllers are perfectly fine. You can just cut your LED strip to have 10-12 lights. See my demo video here with just 10 lights: https://www.youtube.com/watch?v=y9fGt4nZhUo
* There is a limit to how much current the board can supply. Only the first few dozen will light up if you have to many.

Additional references:

* https://github.com/FastLED/FastLED/wiki/Interrupt-problems
* https://github.com/FastLED/FastLED/wiki/Wiring-leds