# Problems Encountered
This section describes the challenges we encountered when implementing this project.

## Hardware 
- **The chips** we bought are stipulated to be able to communicate up to 10 meters. Ours are very unstable and would not work without the antennas. We would suggest finding better chips.
- **The Chargers** we tried at first did not have enough amperage to power the Raspberry Pis, transmitter and receiver at the same time. So we had to get more that had 3 Amps in order to get enough power to the chips and the Raspberry Pi.
- **Antennas** were added to the chips since we did not have time (nor resources) to order new and better ones.

## Software
- **rpi-rf**: this library capture a lot of rf signals. Too many to be good, the communication was very noisy. Which is why we decided to try 433Utils to try and improve the noisy communications.
- **433Utils**: this library filtered every RF signals better than rpi-rf. However, if the signal was not under protocol 1 it would not register it. We tried debuggin this and were not able to find the culprit.
- In the end we decided to keep both libraries to compare results and test the hardware without having to run our scripts. Notice that we chose to use 433Utils to implement out scripts since it received RF singals without too much noise.