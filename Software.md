This section explain what [software](#Description) is used, how to [set it up](#Software-Setup), and how to [run it](#Running-the-Programs).

# Description
This project uses the following libraries to help with the implementation of the communication protocol (433Utils) and to test the hardware without having to run any of the experiment scripts (rpi-rf):
- [rpi-rf](https://pypi.org/project/rpi-rf/): Python module for sending and receiving signals with Raspberry Pi.
- [433Utils](https://github.com/ninjablocks/433Utils): C++ module for sending and receiving signals with Raspberry Pi.
- **NOTE**: you do not need to download this libraries, when you clone the repository this will be automatically added for you.
- Our repo contains scripts that use the Raspberry Pi's to simulate a PKe system. For more information on them read the [experiment section](https://github.com/arianapaz/rf_transceiver_experiment/wiki/Experiments)

# Software Setup
From the command line on the Raspberry Pi:
- Clone this repo: `git clone https://github.com/arianapaz/rf_transceiver_experiment.git`
- Go into the `sample` folder: `cd sample`
- Run a make all command: `make all`
- Go back to the original folder: `cd ..`
- Run a make all command: `make all`


# Running the Programs
Now you can do one of two things: 
* Test our scripts by running the experiment executables:
  - To simulate the car or the key (without rolling codes) `./experiment2 [car or key]`
  - To simulate an attacker that copies/sends the car/key codes `./experiment2_2`
  - To simulate the car (with rolling codes) `./experiment3_car`
  - To simulate the key (with rolling codes) `./experiment3_key`
  - To simulate the person trying to crack the rolling codes`./experiment3_THIEF`
  - To understand the experiments better go to the software section in the [wiki page](../../wiki)

* You can test your hardware using the more simple libraries under the `sample` folder
  - Send codes with the C++ library `./codesend [decimalcode]`
  - Sniff codes with the C++ library `./RFSniffer`
  - Send codes with the Python library `python3 send.py [decimalcode]`
  - Sniff codes with the Python library `python3 receive.py`