# Meeting 1/15
### Questions:
* Do all the simulations in python?
* How many computers are actually there? ARM controller,  Module 3?
* Will the payload team be programming it?  Where is the dividing line?
* What all do we need to control ?
* Ay of the components chosen already come with sensors? 
* List of possible components that should be monitored, components that could  ? Like battery temperature? 
* Is the Adafruit chip the final one to be used onboard or is it just for development
  
### Needs to be modeled:
* Magnetic field 
* Sun sensor?
* Spacecraft dynamics
* Solar panels ?
* IMU?
* Antennas : TT&C Science

### Things to do soon:
* What parts do we want to monitor to check ‘health’? – list of sensor data needed
* Operation diagram
* Lab64 access for everyone

# Meeting 2/15

### CONops diagram:
Wake up every min – do stuff pack info into beacon pack do commands from ground- sleep
Early op same
No green part
deployment(Early op)- – standby ( has check on gyro)- check threshold - detumble mode
-	(Don’t do anything else while payloads on)
### Aim:
 From uplink – could be a schedule- Turn on talk and get data back from payload
Maybe sent payload data with beacon
Transmit fo ~15 min ~ground pass time
After that save it  till next time – microcontroller has to do it (save in flash?)
Payload ecordings: gps data from tags- but what exactly? Talk to payload people
### To do:
bdot sim – with realist numbers ( nnominal ISS orbit)
State machine – keeps track of time , listens for uplinks
Block diagram of all code  bits and psedo code 
Dynamic sim
Magnetic field model (IGRF model – Matlab)
Specs on coil
Mass properties – cube of 1kg
Separate repos for doc, sim and actual code

### Next week:
Attitude- quaternion, pos- km , normalize everything by orb radius and time period; try to keep everything in same order magnitude
Python -Orb and attitude sim
IGRF – plot of b vec 
General:
Torque coils will probably have just on/off control , not continuous
Subteam meet every thu 4:30

# Meeting 1/22
### Questions:
* Does payload output downlink request?
* Order of detumble and antenna deployment
* Placement of health beacon in diagram
** before or after detumble?


# Meeting 2/6
## Attendees Cameron, Kevin
## Topics
* Debugged ADCS.py
* Found multiple errors in OE2ECI that were fixed
* Verified against Kevin's 279a code
* Need to verify whole orbit propagator 

# Meeting 2/7 - Weekly meeting w/ Zac
## Attendees - Rory, Kevin, Neethu, Cameron
## Topics
### Questions
* How to interact with our microcontrollers for simulation? How do we feed it fake data?
* Do we need a not permanent breadboard? Or should we just start soldering? 
* What is the CircuitPython version of numpy that Zac mentioned?
* Do we have a non-permanent breadboard and/or jumper wires?

### Discussion
* Can use velato to check OE2ECI? 
* Invert J matrix outside of HST dynamics call and pass it in
* Need to get plot of magnetic field in body frame
* Use pyserial to connect with Arduino board and fake the sensor data


# Meeting 3/4 - Monday class
## Attendees
## Topics
### Questions
* Is our detumble power consumption correct? It seems low but we've rechecked math multiple times
* Double check all math with Zac
* Will magnetometer/maqnetorquer interfere with each other? If so, how do you stage this to avoid inference?
* need to add 100ms pause between magnetorquer & magnetometer
* Add hysterisis to battery voltages & angles
* Bang bang controller is showing detumbling in ~10 min. This feels too short