# Welcome to the DottyTheClock wiki!

Here you can find all the information and geek-stuff you need to develop new functions on Dotty, and that were too geeky for the kickstarter page.
Please refere to the kickstarter page for knowing more about the project!  

## Electronics - A look inside

As said in the Kick page, here we can explore more in depth the electronics inside Dotty. First of all, let me list all the components soldered on the PCB and how to access them:

* **Atmega 32u4**: the "brain" of dotty. This little AVR microcontroller is the center of all the calcs that Dotty have to do: it controls the display, the sensors and all the I/O pins availlable in the back. The chip can be programmed both via USB and ISP. 
* **MCP23017s**: there are two, they control the display, with a total of 16+16 outputs. Those I/O expanders work on i2c bus and have 0x20 and 0x21 addresses.
* **LM358**: is the pre-amplifier of the microphone. Amplyfing the microphone is needed to make the clapper work, and you can access to the mic's amplyfied values by analog pin #3. You can use it for lots of new application, like a noise detector or extend the clapper function to other devices, or you can read the values of the mic to trim the noise level.
* **LM35**: that one is one of the most famous analog temperature sensors. You can read it on analog pin #2, with an average accuracy of 0.5°C from -40° to +80°.

### Focus on Atmega 32u4.
Here we're going to look through the programmation options of the Atmega 32u4:
* USB: If you choose USB, you'll need a bootloader (also Optiboot from Arduino works well). For more information about this, I advice you to look at [Ardiono toutorial](https://www.arduino.cc/en/Tutorial/ArduinoISP), or if you prefere to use the Atmel One, look [here](http://www.atmel.com/devices/atmega32u4.aspx)!.
* ISP: If you choose ISP you should have an AVR programmer (also Arduino has this funcion, just look at the ArduinoISP sketch in the "exemples" folders of the IDE) and some software. I advice to use [http://www.nongnu.org/avrdude/](AVRDude) for flashing, I feel comfortable with this tool and it is quite easy to use. After installing, lauch the prompt and type `avrdude` for help and a list of his funcions. In particular, you'll need to paste this in the cmd: `-c arduino -p atmega32u4 -P COMPORT -b 19200 -U flash:w:filetoburn.hex`. Let's briefly analyze it: `-c` selects the compiler, `-p` selects the chip you'll using, `-P` selects the COM port you use, `-b` selects the bitrate (19200 is the standard for Arduino as ISP), `-U` to finally write on the chip, followed by the name of the file you're flashing. You should not be concerned about the fuses, Dott comes alredy set!


### Focus on MPCs. 
Since display's current values are inside the range of those ICs, I  decided to use a MCP to power the anode of the leds, and the other to put the cathod at ground. So to light up a dot you will have to turn at 5V the 0x20 MCP, and put the other addressed 0x21 at a GND state. I also used a very simple multiplex scheme, in order to have only 32 pins instead of the 256 that shuold be needed to control every single led. I diveded the display in rows and columns, and I connected all the row pins, which are the anode of the leds, to the MCP addressed 0x20, and the coloumn, which is the cathode, to the MPC addressed 0x21.
About how to communicate with MCPs, I advice you to look at the Microchip Datasheet, accessible [http://ww1.microchip.com/downloads/en/DeviceDoc/21952b.pdf](here). Generally, you can open the i2c connection with the 
address (0x20 or 0x21), then do a Wire.write with the number of the register to write or read and then write or read from this register before closing the communication. On this point I'll be more clear in the code, that I tryed to fully comment. I hope you'll find all the answares both on the datasheet and the code!

**DANGER!!**
Due to avoid short circuits, I put a 100Ω resistor on every the anode pin of very row. If you want a brighter display you could bypass those resistors, but **BE CAREFUL**! Leds ALWAYS needs resistors, you do it at your own risk. Let me explain more in depth more in depth this point. The multiplex is inteded to work sequentially on rows, creating a PWM effects on LEDs. It should be about a 65.5%, but this result only came form calcs, and I cannot guarantee this value. So, concluding, If you carefully set this duty cycle to the right amount you can have a brighter dislay bypassing the reisteros, but, again, be careful: a continous current on every led will burn your display and kill the electronics!!

### Focus on LM358
This IC is connected to pin #3, and amplyfies the input of the microphone. Read this and you'll read the microphone values moltiplicated by about 100 times. This is needed to make the noises readable from the Arduino with a good accuracy, and also to have more freedom about the use of the mic. 
You can use the serial monitor to read the mic and modify the offset of the noise: for example, if you use Dotty in a quite noisy environment, you can trim the mic to turn on the display with a louder sound. 
The LM358 gives an analog output, that is divided by 1024 step by the internal Atemga ADC. You want use the mic for something else? Of course you can! Making a noise detector? A registrator (yeah! It's possible, but requires a bit of external elecronics)? You can, just program your Dotty to do whatever you want!

### Focus on LM35.
Another analog input. It's one of the most common temperature sensors in DIY electronics, and you find tons of materials online about this little guy. It is accessible by analog pin #0, and the the accuracy of 0.5°C theoretically from -40° to +80°. In order to read negative values, I had to raise the Vo with two diodes, and now it'a 1.4V higer than minimum. That means that all the scale is shifetd by this value: for instance 0°C is now @1.4V, and this is good for the whole scale. The conversion formula is set to 10mV/C° as always. A simple conversion to F or K (for the real scientists) is still easy to implement it in the code. 

##Software
In order to make the software of easy-access to everyone I chose to develop this project in the Arduino IDE enviroment. However, someone might like more using a native C languange environment, like AvrStudio by Atmel. That's why I put all the raw software, fully commented, in addiction to the Library, that is much more user-friendly, but more complicated to fully understand. 

###Raw Sketches
As I said, you might dislike the arduino environment, preferring a more direct way of coding. If you enter in this class, you'll like the raw sketches, where I explain the basis of the code, like the array of bits used to store numbers and letters and the bitmath applyed to display them. 
I think that the code is quite self-explaining, so I won't add anything else below this chapter. For every question, however, please ask!

###Library
In case you want to use the library, just unzip the folder and copy it into the "libraries" path in your Arduino Folder. Open again the IDE and you will find the library accessible by the `#include`command and in the "file->examples" menu you'll find some commentated example to get familiar with the method and classes of the libray.
Here I explain some methods:
* 

Thank you for reading up to here! I hope to have been the clearest possible. Please add commment and notify changes or erros, I know for sure it can be bettered  ;)

Marco Giordano.