# Welcome to the DottyTheClock wiki!

Here you can find all the information and geek-stuff you need and that were too geeky for the kickstarter page.
Please refere to the kickstarter page for knowing more about the project: 

## Electronics - A look inside

As said in the page, here we can explore more in depth the electronics around Dotty. First of all, let me list all the components soldered on the PCB and how to access them:

* **Atmega 32u4**: the "brain" of dotty. This little AVR microcontroller is the center of all the calcs that Dotty have to make: it controls the display, the sensors. and the I/O pins availlable in the back. The chip can be programmed both via USB and ISP.
* **MCP23017s**: there are two, they control the display, with a total of 16+16 outputs. Those I/O expanders work on i2c bus and have 0x20 and 0x21 addresses.
* **LM358**: is the pre-amplifier of the microphone. Amplyfing the micropfone is needed to make the clapper work, . You can access it by analog pin #3, and, if you accept come hint, think about a remote noise detector, or even a registrator
* **DS18b20**: that one is one of the most famous analog temperature sensors. You can read it on analog pin #2, with the accuracy of 0.1°C from -40° to +80°.

### Focus on MPCs. 
Since display's current consumption values are inside the range of this ICs, to light up a dot one will have to be 5V and the other off, at a GND state. I also used a very simple multiplex scheme, in order to have only 32 pins instead of the 512 that shuold be needed to control every single led. Doing so, I connected all the row pins, which are the anode of the leds, to the 0x20 MCP, and the coloumn, which is the cathode, to the 0x21 MPC.
Due to avoid short circuits, I put a 100Ω resistor on every the anode pin of very row. If you want a brighter display you could bypass those resisters, but BE CAREFUL! Leds ALWAYS needs resistors, you can do so at your own risk. I'm sayng that because the multiple is inteded to work sequentially on rows, and so that creates a PWM duty cycle. If you carefully set this duty cycle to the right amount you can have a brighter dislay bypassing the reisteros, but, again, be careful: a continous current on every led will burn your display!

### Focus on LM358
This IC is connected to pin #3, and amplyfies the input of the microphone. Here you can use the serial monitor to set the  values that fits to you: for example, if you use Dotty in a quite noisy environment, you can trim the offset of the mic to turn on the dslay to an higher value. The LM gives an analog output, that is dived by 1024 step by the internal Atemga ADC. Read it by the serial monitor and trim the values on the library. You want use the mic for something more? Of course you can! Making a noise detector? A registrator (yeah! It's possible, but requires a bit of external elecronics)? You can, just program your Dotty to do whatever you want!

### Focus on DS18b20
Another analog input. It's one of the most common temperature sensors in DIY electronics, and you find tons of materials online about this. It is accessible by pin #1, and the the accuracy of 0.1°C from -40° to +80°.



* **LTC3426**: This step-up converter boosts-up the 3.7V of the lipo battery to 5V, accessble from the 5V of ISP or the expansion pins.
* **MAX1555**: Tis little IC from Maxim charges the lipo battery with a maximum rate of 150mAh.

##Software
In order to make the software of easy-access to everyone I chose to develop this project in the Arduino IDE enviroment. However, someone might like mre use a native C languange environment, like AveStudio by Atmel. That's why I put all the raw software, fully commented, in addiction to the Library, that is of course much more user-friendly, but also more complicated to fully undrstand. 
###Library
In case you want to use the library, just unzip the folder and copy it into the "libraries" path in your Arduino Folder. Open again the IDE and you will find the library accessible by the `#include`command and in the "file->examples" menu you'll find some commentated example to get familiar with the method and classes of the libray.
###Raw Sketches
As I said, you might dislike the arduino environment, preferring a more direct way of coding. If you enter in this class, you'll like the raw sketches, where I explain the basis of the cose: an array of bits for numbers and letters and the bitmath applyed to display the 
Even if I tried to make all clear with the comments, let me explain some more here, pasting the code you'll find in the Software Branch.