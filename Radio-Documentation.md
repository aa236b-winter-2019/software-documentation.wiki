## Hardware : 
We used the following :
* 2 Micro-controllers (Adafruit Feather M4 Express and Adafruit Feather M0 Basic Proto  were used)
* 2 radios (RFM9x model was used as the libraries in circuitpython were readily available)
Tips: 
* Using a soldered- on wire as antenna worked quite well for the purposes of testing.
* The frequency of these radios are 433MHz, so the antennas should be 16.5cm long.
* Make sure the soldered end of the antennae does not touch any of the grounding plates.
* The feather M0 did not come with circuitpython bootloader pre-loaded, so Bossac tool was used to load it. This did not work with Windows but works with apple. 

## Software : 
#Libraries : 
All the required libraries must be kept in a file titled lib on the micro-controller board. These libraries have been uploaded to git : hitl branch> Software simulation> Python> Radio folder  
# Code : 
The code required has been uploaded to the same folder :code.py
Sending and receiving modules are also present separately in the folder.
The code has been well commented at each step.

## Useful links:
Wiring and sample code:
https://learn.adafruit.com/adafruit-rfm69hcw-and-rfm96-rfm95-rfm98-lora-packet-padio-breakouts/circuitpython-for-rfm9x-lora

Libraries (only need two of these files to send and receive signals, these have been uploaded on git. All the library files together will take up too much space on the board):
https://github.com/adafruit/Adafruit_CircuitPython_Bundle

Bossac: 
https://learn.adafruit.com/welcome-to-circuitpython/non-uf2-installation