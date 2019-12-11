# Exploring Vulnerabilities of PKE Systems with Simulated RF Devices

## Description
This project aims to replicate vulnerabilities of modern RFID security systems, more specifically, those used for passive keyless entry (PKE) in modern vehicles. The goal is to conduct several experiments to demonstrate the existing flaws of PKE systems. Hence, we will emulate PKE systems by building RFID devices using: Raspberry Pis, RF-433-MHZ, F/F cables, and code in Python and C++ for creating the encryption protocol.

## Disclaimer
This project used [433Utils](https://github.com/ninjablocks/433Utils) to help with the implementation of the communication protocol. Also, [rpi-rf](https://github.com/milaq/rpi-rf) was also used to test the hardware without having to run any of the experiment scripts.

## Table of Contents
Below you can find a list of the experiments that will be performed and documented here.

|Task | Description|
|--|--|
|[Hardware](https://github.com/arianapaz/rf_transceiver_experiment/wiki/Hardware)| Description of the hardware to be used|
|[Hardware Setup](https://github.com/arianapaz/rf_transceiver_experiment/wiki/Hardware) | Description of how the hardware components will be put together|
|[Software](https://github.com/arianapaz/rf_transceiver_experiment/wiki/Software) | Description of the software needed and how to install it |
|[Experiments](https://github.com/arianapaz/rf_transceiver_experiment/wiki/Experiments) | <li> Sanity check. Prove that we can put the hardware together and recreate an RFID </li> <li>Simulation of an replay attack</li><li>Simulation of a relay attack (with basic  encryption)</li><li>Simulation of a relay attack (with more advanced encryption)</li>|
|[Problems Encountered](https://github.com/arianapaz/rf_transceiver_experiment/wiki/Problems-Encountered) | List of modifications to hardware and software encountered |

## Credits
This project was developed by Ariana Paz, Cameron Bost, and Cody Standridge.
