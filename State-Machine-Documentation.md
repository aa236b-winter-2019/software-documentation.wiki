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
  * The State Machine initializes PandaSat in the Detumble state. This state turns on the magnetorquer for for 60 seconds and then switches PandaSat into the BatteryBeaconCheck state.
* BatteryBeaconCheck
  * The BatteryBeaconCheck state shuts off the magnetorquer, and then compares the current battery voltage against a preset beaconing threshold. If the battery voltage exceeds the threshold, PandaSat is switched into the Beacon state. Otherwise, PandaSat is switched into the Sleep state.
* Sleep
  * The Sleep state waits 60 seconds and then switches PandaSat back into the BatteryBeaconCheck state. During this time, the battery should be charging via the solar panels.
* Beacon
  * The Beacon state sends a health data beacon signal for 10 seconds and then switches PandaSat into the Listen state.
* Listen
  * The Listen state listens for a ground signal for 15 seconds and then switches PandaSat into the UplinkCheck state.
* UplinkCheck
  * The UplinkCheck state checks to see if an uplink was made in the Listen state. If an uplink was request, PandaSat is switched into the ProcessUplink state. Otherwise, PandaSat is switched into the PayloadScheduleCheck state.
* ProcessUplink
* PayloadScheduleCheck
* Hold
* DeployAntenna
* TumbleCheck
* BatteryTumbleCheck
* DownlinkCheck
* Downlink
* BatteryPayloadCheck
* PayloadOn
