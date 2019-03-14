# Table of Contents 
### Introduction 
### Packages Used
### Initial Conditions
### Main Loop 
### ODE Function 
### Plotting 

# Introduction
This wiki page describes how the orbital and attitude simulator included in software simulation works. It will detail the inputs, initial conditions, methods used for solving, and plotting options. The software simulation takes a spacecraft in earth orbit, and simulates its position and attitude as it detumbles with a B dot controller. An ODE solver numerical integrates position and velocity in Earth Centered Inertial reference frame, body centered angular velocities ![f4],![f5], and ![f6], and quaternions describing rotation from ECI to body centered. The B dot controller uses magnetorquers to detumble the spacecraft to below 3 degrees per second. The main python file where the simulation is run and plotted is <b.py>. The equations of motion are solved by an ODE solver, and propagated at 1 second intervals, between which the control law and torque are calculated. 

# Packages Used

* numpy
* matplotlib
* pickle
* scipy
* julian
* datetime
* pdb
* pyIGRF
* pymap3d
* navpy
* astropy
* decimal

# Initial Conditions

The orbital initial conditions are described using classical orbital elements. These orbital elements are converted to position and velocity in Earth Centered Inertial. The initial position and velocity, as well as initial angular velocities and attitude (described by a quaternion), are described on lines 40-42 as displaced below. 

![](https://raw.githubusercontent.com/aa236b-winter-2019/software-documentation/master/Images/Screen%20Shot%202019-03-14%20at%2012.53.54%20PM.png)

The magnetorquer max values are calculated with areas of the coils, max voltage available and resistance of each cell. This are used to calculate the max magnetic moment possible from each axis of the magnetorquer series. 

The simulation runs for as long as specified in line 65. The units for max time are in seconds, and the simulation will run every second. While max time is described as [1,infinitiy], the main time in the simulation is in modified Julian date. This does not require any unique input on the users end, it is just a method for accurately calculating sun location, and the rotation matrix from Earth Centered Earth Fixed to Earth Centered Inertial reference frames. 

# Main Loop

Within the main loop, the magnetic field, magnetic torque, sun location, sun flux, and main ODE integration happens. First, the magnetic field vector is calculated from IGRF12 using location and time. The function <igrffx.py> calcultes the magnetic field vector, and uses the inputted time to return the magnetic field vector in Earth Centered Inertial.






[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\omega_x
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=\omega_y
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=\omega_z