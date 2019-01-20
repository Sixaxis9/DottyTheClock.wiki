# Welcome to the DottyTheClock wiki!

Here you can find all the information and the geeky-stuff you need to develop new functions on Dotty.
Please refer to the Kickstarter page for knowing more about the project!  

## Electronics - A look inside

As said in the Kickstarter page, here we'll explore more in-depth the electronics inside Dotty. First of all, let me list all the components soldered on the PCB and how to access them:

* **Atmega 32u4**: the "brain" of dotty. This little AVR microcontroller is the centre of all the tasks that Dotty have to complete: it controls the display, the sensors and all the I/O pins available in the back. The chip can be programmed both via USB and ISP. 
* **MCP23017s**: there are two, they control the display, with a total of 16+16 outputs. Those I/O expanders work on an i2c bus and have 0x20 and 0x21 addresses.
* **LM358**: is the microphone amplifier. Amplifying the microphone is needed to make the clapper working. You can access to the mic's amplified values on the equivalent analogue pin 3. You can use it for lots of new application, like a noise detector or extend the clapper function to other devices! You can also place an offset for the clapping functionality in noisy environments.
* **LM35**: this is one of the most famous analogue temperature sensors. You can read it on the equivalent analogue pin 2, with an accuracy of 0.5°C and a range from -40° to +80°.

### Focus on Atmega 32u4.
Here we're going to look through the programming options of the Atmega 32u4:
* USB: you can program your Dotty via USB just out of the box! If something goes wrong, you can refresh a bootloader and go back on track in minutes. Optiboot from Arduino is fully supported (for more information about this, I advise you to look at [Ardiono toutorial](https://www.arduino.cc/en/Tutorial/ArduinoISP)), or if you prefer, you can use the Atmel bootloader (look [here](http://www.atmel.com/devices/atmega32u4.aspx)).
* ISP: the programming connectors are easily accessible on the back of Dotty. If you choose to program your Dotty via ISP, you should have an AVR programmer (Arduino has this function, just look at the ArduinoISP sketch in the "examples" folders of the IDE) and also some essential software. I advise using [http://www.nongnu.org/avrdude/](AVRDude) for flashing your compiled projects, as I feel comfortable with this tool and it is quite easy to use. After installing, launch the prompt and type `avrdude` for help and a list of functions. In particular, you'll need to paste this in the cmd: `-c "programmer" -p atmega32u4 -P COMPORT -b 19200 -U flash:w:filetoburn.hex`. Let's briefly analyze it: `-c` selects the programmer (if you're using Arduino, type "Arduino"), `-p` selects the chip you'll use, `-P` selects the COM port you use, `-b` selects the bitrate (19200 is the standard for Arduino as ISP), `-U` finally writes on the chip, followed by the type of memory you are accessing and the name of the file you're flashing. You should not be concerned about fuses, Dott comes already set!


### Focus on MPCs. 
Since display's current consumption is inside the driving range of those ICs, I  decided to directly use MCPs to power the LEDs. I used a very simple multiplexing scheme, in order to drive only 32 pins instead of the 256 that should be needed to control every single led. I divided the display into rows and columns, and I connected the row pins to the MCP addressed 0x20, and the columns to the MPC addressed 0x21.
To communicate with MPCs you have to open the i2c connection with the corresponding address (0x20 or 0x21) with the `Wire.beginTransmission(address);`. The, you have to call a `Wire.write` with the number of the register to be written or read, and then write or read the actual value to or from the register called before. The last step is closing the communication with a `Wire.endTransmission();`. You can see this in action in the code, that I tried to fully comment. A full description of the protocol as well as a register map can be found in the [http://ww1.microchip.com/downloads/en/DeviceDoc/21952b.pdf](datasheet).

**DANGER!!**
Due to avoid short circuits, I put a 100Ω resistor on every anode pin. If you want a brighter display you could bypass those resistors, but **BE CAREFUL**! LEDs ALWAYS need resistors, you are doing it at your own risk. So why is this possible? Multiplexing is intended to work sequentially on rows, creating a PWM effect on LEDs. According to my calculations, the duty cycle should be about 65.5%, including delays between different instructions. So, concluding, If you carefully set this duty cycle to the right amount you can have a brighter display bypassing the registers, but, again, be careful: a continuous current on every led will burn your display and kill the electronics!!

### Focus on LM358
This IC is connected to pin 3 and amplifies the microphone. Reading this pin will give you the microphone values multiplied by about 100 times. This is needed to make the clap readable from the Arduino with good accuracy, and also to have more freedom about the use of the mic. A low pass filter is used to limit noise rushing into the measurements.
You can use the serial monitor to read the mic and set an offset for the noise. For instance, if you use Dotty in a quite noisy environment, you can trim the mic to turn on the display with a louder sound. 
The LM358 gives an analogue output, that is divided by 1024 step by the internal Atemga32u4 ADC. Do you want to use the mic for something else? Of course you can! Making a noise detector? A recorder (yeah! It is possible, but requires a few external electronics)? You can, just program your Dotty to do whatever you want!

### Focus on LM35.
Another analogue output, the temperature sensor. It's one of the most common temperature sensors in DIY electronics, and you can find tons of material online about this little guy. It is accessible on analogue pin #0, and the accuracy is about 0.5°C with a range from -40° to +80°. In order to read negative values, I had to raise the Vo with two diodes. So when reading please keep in mind a 1.4V offset. All the scale is shifted by this value: for instance, 0°C is now read as 1.4V. The sensitivity of the sensor is 10mV/C°, as reported in the datasheet. A simple conversion to F or K (for the real scientists) is quite easy to implement it in the code.

## Software
In order to make the software of easy-access to everyone, I chose to develop this project in the Arduino IDE environment. However, someone might like more using a native C language environment, like AvrStudio by Atmel. That's why I put all the raw software, fully commented, in addition to the Library, that is more easy to use for the end user, but can be less clear to understand. 

### Raw Sketches
As I said, you might dislike the Arduino environment, preferring a more direct way of coding. Raw sketches are fully commented and include the encoding of bits used to store numbers and letters and the bit-math applied to display them. 
I think that the code is quite self-explaining, so I won't add anything else in this chapter. For every question, however, please ask! You are an email away from me!

## Thanks!

Thank you for reading up to here! I hope I have been the clearest possible. Please add comments and notify any errors, I always have lots to learn ;)

Marco Giordano.