# Cutting Power Pad

For the PCB's to work on the Arduino MKR WAN 1310 without needing to put in a clunky micro USB cable, you need to cut the solder pad on the bottom of the board. 

## Implications for Bootloading

Cutting this pad makes it so that the USB cable cannot power the Arduino, making it annoying when you want to flash new firmware to it. It helps if you wire two small wires to either side of the cut and use a switch / wago / some connection that you can connect and disconnect.

[!IMPORTANT] 
When you are flashing the board, you may need to have it connected if you don't have access to power the arduino without the usb cable.

- Arduino with wires soldered and WAGO separated
<img width="600" alt="Arduino with wires soldered and WAGO separated" src="https://github.com/user-attachments/assets/99d02c52-56e4-4f3e-88f2-7ab46c216d60" />

- pad cut circled in red
<img width="600" alt="Pad Cut and Soldered Wire" src="https://github.com/user-attachments/assets/bb4d3c3e-acdc-461b-9cf9-e9e0d8e5af40" />
tachments/assets/2e8b6bc0-bc3a-4d87-a6bd-9b47e37c6a86" />
