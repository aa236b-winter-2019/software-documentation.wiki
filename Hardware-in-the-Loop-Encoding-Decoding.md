## Context

In order to spoof sensor data and simulate the dynamics of our spacecraft, the computer and flight board have to communicate. This communication is done through a serial port, and is configured to communicate in strings. Because of the limited package support for Circuit Python, we wrote our own encoder and decoder for communication. This also meant that there shouldn't be any external packages used in the encoding/decoding, because Circuit Python isn't as featured as Python 3 is.   

## Information to be Communicated 

The board needs to get magnetometer and gyroscope data from the simulation, and the simulation needs magnetic moment, battery percentage, and a time stamp. Because of this, the encoding method going to the board, and going from the board to the computer, could be identical. 

## Encoding Format 

The encoder takes 3, 1x3 vectors, and 2 scalar values, and communicates them both ways. These vectors are broken up and delimited by colons, and the vectors and scalars are delimited from one another by semi colons. The whole series in then put into a string, and sent across serial. The number of desired decimal place is specified, so that the string isn't too long. This allows the level of accuracy to be efficient, while still maintaining robustness in the case of irrational numbers/infinite floats. 

## Decoding Format 

The incoming string is split first based on the semi colons, to get 3 vectors and 2 scalars. From here, the scalars are ready to go and put in the output list. The individual vectors are split once again, this time on colons, and the numbers are arranged back into 3 vectors. 