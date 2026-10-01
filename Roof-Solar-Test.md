To test the reliability of the system in constant deployment, we put a full setup chamber on the staff patio of the Museum of Anthropology. The only gated patio that we were allowed to get access to that doesn't have complete public access. In retrospect maybe we could have just asked the Totem field if we could leave it there. And they definitely don't have the view that this staff patio has. 

The system was put out on August 17, 2026 with full battery charged in the lab (roughly 13.4V). The solar charge controller maps this to mean 3 of 4 led's are illuminated. My dream is that this solar panel is enough to run the current firmware indefinitely which is a hard thing to expect to happen without real world testing. 

## August 21, 2026

- Battery Voltage: 13.55V
- 3 LED's illuminated on charge controller \
- Notes: Bring a laptop and LoRa sniffer next time to make sure that's working.

## August 25, 2026

- Battery Voltage: 13.5V
- Realized I didn't block the holes for the tube ports. We should fill these.
- It survived the biggest thunderstorm in Vancouver at least in the last 7 years. 
- Read the data from the SD card and it records every 2 hours for 10 minutes. Readings every 30s in this window. 

## September 1, 2026

- Battery Voltage: 13.81V
- Highest voltage on the battery which is interesting. 

## September 15, 2026

- Battery Voltage: (forgot multimeter) 4 bars on charge controller (highest you can charge in the lab is 3, so this is beyond sufficient)
- Data seemed good. The fan might be broken, I didn't feel it spinning when restarting the system
- Data: [DATALOG_sep-15-26.CSV](https://github.com/user-attachments/files/32296490/DATALOG_sep-15-26.CSV)

## September 22, 2026

- Battery Voltage: 14.28V. 
- Replaced the entire data logging case with another one that has a battery voltage monitor soldered on. The datalog was updated in the lab and the actuator turned on when I powered on the system so I think it should be working. 
- Battery Voltage new: 13.24V. 

## September 29, 2026

- Battery Voltage: 13.25V
- The new data logger made measurements every hour instead of two hours which resulted in a lower overall battery. The voltage monitor was working fine. 
- Weirdly though, the CO2 sensor seemed to go haywire. CO2 readings in multiple tens of thousands and temperature / rh at 327.7. This indicates some error occurring. Possible that there is rain damage. But eventually the sensor snaps out of it and reads reasonable values. I'm going to run the system in the lab to see if it continues to give very odd data.