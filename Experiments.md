# Experiments
We covered [several experiments](#Experiment-1), each with increasing comlexity in the proposed PKE system. The aim is to demonstrate how the attacks work and [propose improvements](#Proposed-Solution) for the PKE system.

## Setup
To test a PKE system we need to first have some RFID device(s). One RFID devices will consist of a Raspberry Pi for on-board computation, a RF433Mhz RFID transmitter and receiver, several female-female jumper cable(s). For the communication protocol we wrote several C++ scripts that utilize publicly available GPIO and RF433 libraries to effectively simulate each of the entities involved in an attack on a PKE system.
The Raspberry Pi will be used to power the RF433 reader to utilize its read/write capabilities. We will be referring to the combination of a Raspberry Pi and the two RF433 chips as a “transceiver.” The two entities (Pi’s) in the PKE interaction will be referred to as the “car” and the “key”, to stay true to the actual problem space.

## Experiment 1
The first experiment serves as a sanity check. The hypothesis is that we can simulate a PKE system and make sure the communication protocol works as expected. In this case, the communication protocol just consists of actively have the "car" and the "key fob" receiving and transmitting messages to eachother.
Notice that no script was create for this experiment since we were just testing the communication between the devices.

- **Setup:** two Raspberry Pis each one with a transmitter and a receiver. They will be acting as the "car" and the "key fob". We will proceed to active the receivers for both of them and then send messages while increasing the distance. We will start with a 50 centimeter distance between the devices.
- **Goal:** check communication protocol and check the reach of devices.
- **Results**: successfully simulated the PKE communication. However, the devices were only able to communicate up to 3.5 meters apart. The specifications state that they should work up to 10 meter apart. We suspect that the hardware is very unstable and if we could get better chips the reach of the devices would be increased.

## Experiment 2
This experiment aims to replicate a **replay attack**. This attack is very simple yet very impactful. An attacker obtains a RFID signal amplifying device, which is used to carry the key fob’s signal to the car over a much greater distance than it was originally intended; for example, from inside a person’s house.

* **Setup:**  Just in like the previous experiment there will be 2 Raspberry Pis with their respective receivers and transmitters acting as the "car" and the "key". Additionally we will add a third Raspberry Pi with a receiver and a transmitter that will act as a "thief". This one will actively listening for codes from the car and key and then it will use them to "unlock" the car.
    - The executable files used are `experiment2`, `experiment2_2`. The first can act as the key or the car by adding the work `key` or `car` afte the executable command. The second executable acts as the thief and will replay RFID messages received.
* **Goal:** replicate a replay attack.
* **Results:** successfully replicated a replay attack. The time taken to successfully perform a replay attack was directly dependent on the distance between the devices. We believe this can be remedied by using higher
quality hardware that is resilient to RF noise, and we recommend doing so as future work.

## Experiment 3
This experiment aims to replicate a **relay attack** (or cloning). The best solution for combatting replay attacks is a software technology known as rolling codes. Therefore, this were implemented for the newer PKE systems. However, attackers found a way to crack this system as well. This attacks are much like the relay attack, except they have the added benefit of generating a copy of the PKE transceiver (i.e. car key). An attacker could clone the RFID signal of an unencrypted or poorly encrypted key fob.
In this experiment we fully implement the PKE interaction between a car and key by implementing rolling codes into our programs, which prevents the use of replay attacks. However, this does not prevent relay attacks; we hypothesize that we will successfully intercept and utilize codes sent by the car and key to unlawfully unlock the vehicle in an amount of time comparable to that of a person walking to their vehicle.

* **Setup:** To simulate this interaction, a challenge message is continuously transmitted from the car transceiver, requesting a response from the key. First, the key is placed in range of the reader to verify that it successfully answers the challenge message. Using our 3rd transceiver “Eve”, we intercepted the signal being broadcast by the car and broadcast it openly to evoke a response from the key. Once the key response, we intercept its transmission and begin openly transmitting it until the car unlocks. This experiment was run at several distances with different challenge message/responses, where the distance is the length of one of two sides of an equilateral triangle comprised of the three entities.
    - The executable files used are `experiment3_car`, `experiment3_key`, and `experiment2_2`. The first two will act as the car and key and the last one is from experiment 2 but can replicate the thief system for this experiement.
* **Goal:** replicate a relay attack.
* **Results:** successfully implemented a relay attack. The time taken to perform a relay attack is comparable to that of a replay attack. Since the major time bottleneck is receiver communication accuracy, we experienced results very similar to the replay attack. However, it appears that our relay attacks were consistently slower than their corresponding entries in our former experiment. Given that the major changes made to our architecture were software, and none of our algorithms were CPU-intensive, we believe this is coincidental and not indicative of the efficacy of a relay attack.

## Experiment 4
Implementation of rolling codes shifts our problem from guessing a code or deriving a cryptographic key to instead reverse-engineering a pseudo-random number generator (PRNG). A common PRNG type is a linear congruential
generator (LCG). This can easily be done after obtaining a certain number of codes which will help to get the unknown variables and then obtain the next codes that will be used by the car/key. Hence, allowing us to duplicate the random number generator used by the PKE system, thereby spoofing the LCG and cracking the code system.
Unknown variables: *m*, *a*, *b*
Formula:<img src="https://github.com/arianapaz/rf_transceiver_experiment/blob/master/images/lcg.png">

- **Setup:** 3 Raspberry Pis. Same set up as that of experiment3. As mentioned before, a common method of random number generation is via a linear congruential generator, which can be reverse-engineered with relative ease by having access to consecutive car/key communications, typically around 5.
- **Goal:** For this experiment we hypothesize that we will be able to crack rolling codes for all possible unknown variables using a system similar to that used for the relay attacks.
- **Results:** We were able to successfully decode all possible a-values with a 23-bit m in just a few seconds. Our frequency analysis shows that the most common number of required examples is typically between 5 and 9. With the increased send rate of actual car/key transceivers, this can be expected to be breached within 60 seconds. However, we discovered that there are several values for which over
100 (and even up to 600) examples are required to crack the mod value of the LCG. In the worst case, this would require upward of an hour of intercepting constant PKE signals for the thief to successfully crack the rolling codes; while feasible, this is unlikely to work.

## Proposed Solution
While we believe the results indicate that the experiments were successful, we also uncovered some very helpful insight into the security of LCG’s. We believe that this outcome is two-fold: that a randomly chosen value will likely require fewer than 10 car/key signal interceptions to crack the LCG, and that a chosen value can require a ludicrous number of examples to crack. Since these examples must be consecutive, and most PKE systems are set to desynchronize after the car/key become separate by more than 250 codes, we propose LCG’s with chosen a-values as a particularly robust solution to the rolling codes problem and recommend further validation of this as future work.
Replay and relay attacks are still very valid attacks, for that reason **we propose two solutions** for this vulnerabilities. First, the **addition of a physical switch** to PKE devices would provide resistance to relay attacks, preventing thieves from relaying key signals from within an individual’s home to their vehicle by disabling the key all-together. Finally, we proposed the **intelligent choosing of LCG a-values** as preventive of replay attacks, since the number of required examples would desynchronize the car/key and disable any thief from accessing the vehicle with a previous code.