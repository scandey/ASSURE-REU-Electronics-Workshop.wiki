## Background
Many space physics instruments (like those developed at SSL) go through a long lifecycle before even being proposed as a satellite instrument. 

Often this includes testing with sounding rockets or high altitude balloons 

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d6/Black_Brant.jpg/382px-Black_Brant.jpg" alt="NASA Wallops Sounding Rocket By NASA/Wallops - http://sites.wff.nasa.gov/code840/multimedia.html (direct link), Public Domain, https://commons.wikimedia.org/w/index.php?curid=464438" width=200> <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/6a/NASA%E2%80%99s_BARREL_Mission_Launches_20_Balloons_%288759445992%29.jpg/640px-NASA%E2%80%99s_BARREL_Mission_Launches_20_Balloons_%288759445992%29.jpg" alt="NASA BARREL Mission from NASA Goddard Space Flight Center from Greenbelt, MD, USA, Public domain, via Wikimedia Commons" width=380>


But today we're going to be using much smaller balloons to study pressure, humidity, and temperature in the air just above the lab. 

<img src="uploads/94f595b2eebdd0edf0a146e030a629e3/Image_from_iOS__1_.jpg" alt="Foil balloon in the shape of a unicorn" width=200>

In the process of getting to an actual scientific instrument for our balloon flight this afternoon, we'll learn about how electronics are tested and developed using a microcontroller and sensors. We're going to start off in pairs and then recombine groups for the actual balloon testing later. 

## Microcontroller basics

In this workshop we'll be using an RP2040 Feather microcontroller, programmed using CircuitPython. If you plug in your microcontrollers to your computers now, you should see a flashing LED. This microcontroller has a single processor that is executing an infinite loop to:
- turn on the LED
- wait half a second
- turn off the LED
- wait half a second

The code that is currently running is originally from the website of the manufacturer of the board, Adafruit. Adafruit's tutorials are a great resource for any of the microcontroller programming you'll be doing today. For instance, [here is the page](https://learn.adafruit.com/adafruit-feather-rp2040-pico/blink) for this "blinky" program. In electronics development with microcontrollers, an LED blinking is comparable to the "Hello World" of programming languages. 

```
import time
import board
import digitalio

led = digitalio.DigitalInOut(board.LED)
led.direction = digitalio.Direction.OUTPUT

while True:
    led.value = True
    time.sleep(0.5)
    led.value = False
    time.sleep(0.5)
```

Hopefully this looks somewhat familiar. We import libraries at the top, set up some variables, and do something with them. The big jump from general programming to microcontroller programming is that we don't do something once and return it. We almost always want to interact with the world in a continuous manner, so the main logic of a program occurs in an infinite loop. In this case, the LED is turned on and off forever, as long as the microcontroller is powered on. 

Before we get too deep into CircuitPython though, I want to introduce the tools for debugging in case something doesn't work. 

## Electronics Development Debugging

<img src="uploads/49900c63c4eee9c0ce26303b332a165b/IMG_4706.jpg" alt="Digital multimeter" width=200> <img src="uploads/461e1e1480c6d017242a51641067ad0c/IMG_4712.jpg" alt="Oscilloscope" width=370>

While developing anything electronic, it is really handy to be able to debug it. In python, that involves print statements. Once we're talking about physical hardware though, we need additional tools. A digital multimeter can measure voltage, current, resistance, and diode drops, but today all we need is the instantaneous voltage measurement. An oscilloscope measures voltage over time, letting us look at how our microcontroller's signals change as a program executes.

### Multimeter

If we pretend there is an issue with the microcontroller we're going to use for our balloon, the first place to look is always "is it on". To check that, we'll measure the voltage between the USB input power pin and the ground pin using the multimeter. We'll then also plug in the battery and look at the voltage between the battery input power pin and the ground pin. 

![RP2040 pinout](https://cdn-learn.adafruit.com/assets/assets/000/107/203/original/adafruit_products_feather-rp2040-pins.png?1639162603)

Turn on your multimeter by pressing the power button if it exists or just turn the knob to indicate V with a straight line over it for DC voltage measuring. The black probe is the "common" which is compared to the red probe's voltage to get the voltage on the screen. We have a variety of multimeters at the lab, so the system for setting up the measurement may vary slightly.

Gently touch the black probe to the GND pin on the RP2040 and touch the red probe to the USB pin. Hopefully, you should measure 5V on the multimeter. If that worked, go ahead and gently plug in the battery to the connector on the side of the RP2040 board (it only fits in one way). If you measure the BAT pin relative to the GND pin, you'll get something between 2V and 4V. That value will probably vary between pairs because each battery is slightly different. Also note that the voltage on the battery will increase as it charges via the USB cable. 

### Oscilloscope

![Oscilloscope wide image](uploads/29d427cb93b2540878b85ac21c314b14/Picture1.jpg)![Oscilloscope focused image with labeled knobs](uploads/3907fdc438e4862386feb2c3b31e1d67/Picture2.png)

Once we are sure that the microcontroller is functioning, we'll take a look at the signals it is producing with the oscilloscope. The "scope" has a lot more settings, so we'll take a second to go through them together. Once again, we have a variety of scopes so ask if something doesn't match up.

![RP2040 pinout](https://cdn-learn.adafruit.com/assets/assets/000/107/203/original/adafruit_products_feather-rp2040-pins.png?1639162603)

Once your scope is setup, clip the alligator clip dangling off the side of the probe to the ground pin of the RP2040 and touch the tip of the probe to D13. You should see some square waves with varying frequencies. Since this is all digital, all the voltages should be either 0V (ish) or 3.3V (ish) which correspond to a logic 0 and a logic 1.

## Going forward
Once you've had time to play around with the oscilloscope, we'll switch gears and start programming the RP2040!