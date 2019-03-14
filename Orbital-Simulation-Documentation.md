# Table of Contents 
### Introduction 
### Packages Used
### Initial Conditions
### Main Loop 
### ODE Function 
### Plotting 

# Introduction
The software simulation takes a spacecraft in earth orbit, and simulates its position and attitude as it detumbles with a B dot controller. An ODE solver numerical integrates position and velocity in Earth Centered Inertial reference frame, body centered angular velocities ![f4],![f5], and ![f6], and quaternions describing rotation from ECI to body centered. The B dot controller uses magnetorquers to detumble the spacecraft to below 3 degrees per second. The main python file where the simulation is run and plotted is <b.py>.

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







[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\omega_x
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=\omega_y
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=\omega_z