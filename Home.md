# WWU VNA v0.6 G
This version of the WWU-VNA is built off of the v0.5 WWU-VNA but with the concept of not using the Texas Instruments Launchpad. This was achieved using a Arduino Nano and a USB sound card. The project was started by Dr. Rob Frohne for the ENGR-357 class and then continued with this alteration for the ENGR-357 2019 class, which all have made different versions of the previous version as to aid learning and get a greater variety of ideas and approaches to this project. 

## Abstract
The base of this project is to develop a low cost VNA. The route I took to achieve this is by integrating an Arduino Nano, custom PCB and USB sound card to cut costs and provide a easy to use solution.

## Schematic
The base of this project was built off of the v.5 design but pcb layout is different along with the addition of buffer amplifiers between the low pass filters and sound card. Also present on the pcb is two resistors going from ground to the outputs of the buffer amps to better match impedances.
![](https://github.com/GJessopIII/WWU-VNA/blob/Gv.6/Wiki%20Pics/Schematic%202.PNG)
## PCB Design
The layout of the pcb was made with the idea of keeping the low pass filters near their respective SMA ports and also keeping its semi-symmetrical. The space inside the pins of the Arduino was not utilized because of time restraints on ordering the pcb in time to get it built within the quarter so an improvement here would be to condense the layout even more and have less wasted space on the pcb. 
![](https://github.com/GJessopIII/WWU-VNA/blob/Gv.6/Wiki%20Pics/PCB.png)
## Software
### Arduino
The software for the Arduino Nano is done through the Arduino IDE and is fairly simple. The Arduino base code was taken from the v.5 project and then re-purposed. This was done by removing most any code that dealt with the previous versions TI launchpad and then adding in a function to chance the frequency. Overall this is a very short program but currently still has the old code in the file which is just commented out so that if needed one could access it quickly. 
### Python
Python 3 in the Pycharm IDE was the means of the programming. The control of the Nano is done through sending commands through serial. Reading the data from the sound card is done by setting the desired input as your default device and then recording the signal with a certain amount of samples for a short period and then graphing them. This is accomplished with the numpy, matplotlib, sounddevice, time, serial, os, and datetime libraries. 

### Results
The build works fundamentally. There are some issues but most can be ironed out in code. The control of the oscillator functions properly.
![](https://github.com/GJessopIII/WWU-VNA/blob/Gv.6/Wiki%20Pics/Error.jpg)

The first picture is of the fft and the second is the two waves with the smaller one with an open DUT line. 
![](https://github.com/GJessopIII/WWU-VNA/blob/Gv.6/Wiki%20Pics/FFT.png)
![](https://github.com/GJessopIII/WWU-VNA/blob/Gv.6/Wiki%20Pics/Wave.png)

In the future it would be good to flesh out the software to have a sweep function and also include some reflection bridges which could lead to a smith chart. There is a lot of things that could be improved. Another example of software improvement would be a calibration program.

![](https://github.com/GJessopIII/WWU-VNA/blob/Gv.6/Wiki%20Pics/20190611_173154.jpg)
# Usage
If one were to want to use this design branch Gv.6 and acquire the Arduino, Gv.6 Analyzer Python files. The Arduino files are setup to run on an Arduino Nano using the old boot-loader, this is because of the age of my specific nano. The python files are made with Python 3 and require the libraries: numpy, matplotlib, sounddevice, time, serial, os, and datetime. The Python program arduino_testing sets the frequency, number of samples, and what com port to use. The other python program sound_testing reads the data from the sound card and then graphs it into two graphs, an fft graph and a wave graph. 

Physical setup is pretty simple just plug in your Arduino Nano to your computer, put the DUT in line with the SMA connectors and then have a 3.5mm audio cable going from the 3.5mm jack to the headphone input of your USB sound card. With this setup a simple flashing of the Arduino Nano and then running the python code should result in successfully working device.