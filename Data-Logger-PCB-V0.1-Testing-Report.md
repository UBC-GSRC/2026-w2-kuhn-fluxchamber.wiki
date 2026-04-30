# Results

The PCB designed for the data logger V0.1 had a few issues with it that were resolved in a couple of days. 

1. ADS1115 module footprint was incorrect for pins 6-10. They were mirrored. 
2. SD card module footprint used an incorrect net for ground. It was GND instead of GND1, meaning the SD card didn't have a path to ground on the PCB and did not function.

# Solutions

There will be a new PCB redesign under V0.2 which flips the footprint of ADS1115 and makes sure the SD card module is connected to the correct GND net. The protoboard portion of the PCB and extra connections to power was quite handy for debugging. To make these PCB's work, there are two minor changes that can be done. 

1. Do not add the header to the ADS1115 portion of the PCB which contains the SDA and SCL pins. Instead, use the QWIIC wire to connect to the RTC module and leave those pins hanging. Luckily the analog pins into the ADS1115 were correct and the QWIIC wire fulfills the I2C functionality through daisy chaining. 
2. The SD card will work if you connect the GND pin to any of the exposed ground pads of the PCB. The easiest one to access seems to be the QWIIC adapter pads that were included just in case of situations like these. 

## ADS1115 Connected via QWIIC
<img width="600" alt="ADS1115 Connected via QWIIC" src="https://github.com/user-attachments/assets/66e1f828-c1a1-456b-ab15-cde32b39cf34" />


## ADS1115 Header Socket Not Soldered
<img width="600" alt="ADS1115 Header Socket Not Soldered" src="https://github.com/user-attachments/assets/b49a8566-83e7-40db-9e04-78269c2ff913" />

## SD GND Pin Wired to GND Pad
<img width="600" alt="SD GND Pin Wired to GND Pad" src="https://github.com/user-attachments/assets/a5f69621-86a8-425d-9dcc-8431614a9c29" />


