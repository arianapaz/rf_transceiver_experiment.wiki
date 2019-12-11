# Exploring Vulnerabilities of PKE Systems with Simulated RF Devices

## Description
This project aims to replicate vulnerabilities of modern RFID security systems, more specifically, those used for passive keyless entry (PKE) in modern vehicles. The goal is to conduct several experiments to demonstrate the existing flaws of PKE systems. Hence, we will emulate PKE systems by building RFID devices using: Raspberry Pis, RF-433-MHZ, F/F cables, and code in Python and C++ for creating the encryption protocol.

## Disclaimer
This project used [433Utils](https://github.com/ninjablocks/433Utils) to help with the implementation of the communication protocol. Also, [rpi-rf](https://github.com/milaq/rpi-rf) was also used to test the hardware without having to run any of the experiment scripts.

## Table of Contents
Below you can find a list of the experiments that will be performed and documented here.

|Task | Description|
|--|--|
|[Hardware](https://github.com/arianapaz/rf_transceiver_experiment/wiki/Hardware)| <li>**Description:** Description of the hardware to be used</li> <li>**Hardware Setup:** Description of how the hardware components will be put together</li>|
|[Software](https://github.com/arianapaz/rf_transceiver_experiment/wiki/Software) | <li>**Description:** Description of the software</li> <li>**Software Setup:** How to install it</li><li>**Running the Code:** How to run the code</li> |
|[Experiments](https://github.com/arianapaz/rf_transceiver_experiment/wiki/Experiments) | <li>**Experiment1:** Sanity check. Prove that we can put the hardware together and recreate an RFID </li> <li>**Experiment2:** Simulation of an replay attack</li><li>**Experiment3:** Simulation of a relay attack (with basic  encryption)</li><li>**Experiment4:** Simulation of a relay attack (with more advanced encryption)</li>|
|[Problems Encountered](https://github.com/arianapaz/rf_transceiver_experiment/wiki/Problems-Encountered) | List of modifications to hardware and software encountered |

## Credits
This project was developed by Ariana Paz, Cameron Bost, and Cody Standridge.
