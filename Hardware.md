This section cover the [hardware](#Description) to use and how to do the [setup](#Hardware-Setup)

# Description
To recreate a PKE system we will need the following hardware:
- Raspberry Pi 2 or 3 (3 of them)
  - https://www.raspberrypi.org/products/
  - https://www.amazon.com/s?k=raspberry+pi
  <img src="https://github.com/arianapaz/rf_transceiver_experiment/blob/master/images/raspberry_pi.jpg" width="360">
- 4 Amp Power Adapter (3 of them)
  - https://www.amazon.com/s?k=4A+power+adapter+raspberry+pi
  <img src="https://github.com/arianapaz/rf_transceiver_experiment/blob/master/images/adapter.jpg" width="360">
- Micro SD (3 of them with at least 16GB)
  - https://www.amazon.com/s?k=micro+sd+card
  <img src="https://github.com/arianapaz/rf_transceiver_experiment/blob/master/images/sd_card.jpg" width="360">
- Female to Female jumper cables (18 cables total)
  - https://www.amazon.com/s?k=female+to+female+cables
  <img src="https://github.com/arianapaz/rf_transceiver_experiment/blob/master/images/cables.jpg" width="360">
- 433 MHz Transceiver (3 of them)
  - https://www.amazon.com/s?k=433mhz+transceiver+raspberry+pi
  <img src="https://github.com/arianapaz/rf_transceiver_experiment/blob/master/images/transceiver.png" width="360">
- Antennas (6 of them)

  <img src="https://github.com/arianapaz/rf_transceiver_experiment/blob/master/images/cable.jpg" width="360">

# Hardware Setup
To set up the hardware follow the instructions 
* Setup your Raspberry Pi using Raspbian (if you know how to do this you can skip this step):
    - Download Raspbian on the SD card. The software can be found here https://www.raspberrypi.org/downloads/
    - Unzip the downloaded file. You will get a disk image file
    - You will need to copy the disk image to the SD card. To do this you might need an external tool. I use Win32DiskImager. Here is how Raspberry Pi does it https://www.raspberrypi.org/documentation/installation/installing-images/
    - Lasty inster the SD card into the Raspberry Pi and the Operating System will start running. Chose the desired configurations.

* Attach antennas to the Transmitters and Receivers:
    - Solder an antenna to each transmitter and receiver to amplify the reception and transmition signals.

* You will need to get wire the transmitter and receiver to the Raspberry Pi
    - **Raspberry Pi pin locations**:
    ![image](https://github.com/arianapaz/rf_transceiver_experiment/blob/master/images/gpio_pins.png)
    - **Wiring** (Transmitter is on the left and receiver is on the right):
    <img src="https://github.com/arianapaz/rf_transceiver_experiment/blob/master/images/wiring.png" width="480">
    
    - Use Female  to Female cables to connect Transmitter and Receiver to the Raspberry Pi. The Device NEEDS to be turned off for this step.
* Next step will be to setup the sotfware. This can be found in the [next section](https://github.com/arianapaz/rf_transceiver_experiment/wiki/Software).