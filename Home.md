# Welcome to the DottyTheClock wiki!

Here you can find all the information and geek-stuff you need and that were too geeky for the kickstarter page.
Please refere to the kickstarter page for knowing more about the project: 

## Electronics - A look inside

As said in the page, here we can explore more in depth the electronics around Dotty. First of all, let me list all the components soldered on the PCB and how to access them:

* **Atmega 32u4**: the "brain" of dotty. This little AVR microcontroller is the center of all the calcs that Dotty have to make: it controls the display, the sensors. and the I/O pins availlable in the back. The chip can be programmed both via USB and ISP.
* **MCP23017s**: there are two, they control the display, with a total of 16+16 outputs. Those I/O expanders work on i2c bus and have 0x20 and 0x21 addresses.
* **LM358**: is the pre-amplifier of the microphone. Amplyfing the micropfone is needed to make the clapper work, . You can access it by analog pin #3, and, if you accept come hint, think about a remote noise detector, or even a registrator
* **LM35**: that one is one of the most famous analog temperature sensors. You can read it on analog pin #2, with the accuracy of 0.1°C from -40° to +80°.
* **LTC3426**: This step-up converter boosts-up the 3.7V of the lipo battery to 5V, accessble from the 5V of ISP or the expansion pins.
* **MAX1555**: Tis little IC from Maxim charges the lipo battery with a maximum rate of 150mAh.

