Welcome to the RaspberryPiSOSBlink wiki!

Code for an SOS blinking light on Raspberry Pi

The setup uses two wires, an LED and a resistor. Resistor size is not extremely important but will affect the brightness of your LED.

Connect the short side of the LED to the ground pin of your raspberry Pi using a wire. The other side of the led is connected to one side of your resistor. The other side of your resistor is connected to PIN 8 on your Raspberry Pi. If you have an extension board this is labelled as TXD0.

Once the circuit is connected you can run the program by either copying and pasting the code into an IDE or downloading the code to your computer and run it from the command line using $python blink.py. 

YouTube Video:

https://www.youtube.com/watch?v=Gax4TAZ0t_8