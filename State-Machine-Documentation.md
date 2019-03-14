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
  * The State Machine initializes in this state. The detumble state maintains for 60 seconds, and then switches into BatteryBeaconCheck.
* BatteryBeaconCheck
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
