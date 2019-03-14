# Table of Contents 
### Introduction 
### Packages Used
### States

# Introduction
This wiki page describes how the state machine works. It will detail the various states of the satellite and the necessary conditions for the flight software to switch modes. (To Be Continued)

# Packages Used (To Be Updated)

* math

# States (To Be Completed)

* Detumble
  * The State Machine initializes PandaSat in the Detumble state. This state turns on the magnetorquer for for 60 seconds, and then switches PandaSat into the BatteryBeaconCheck state.
* BatteryBeaconCheck
  * The BatteryBeaconCheck state shuts off the magnetorquer, and then compares the current battery voltage against a preset beaconing threshold. If the battery voltage exceeds the threshold, PandaSat is switched into the Beacon state. Otherwise, PandaSat is switched into the Sleep state.
* Hold
* DeployAntenna
* TumbleCheck
* Sleep
* BatteryTumbleCheck
* Beacon
* Listen
* UplinkCheck
* ProcessUplink
* DownlinkCheck
* Downlink
* PayloadScheduleCheck
* BatteryPayloadCheck
* PayloadOn
