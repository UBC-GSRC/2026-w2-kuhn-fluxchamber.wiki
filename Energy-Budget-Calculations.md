# Energy Budget

The flux chamber electronics will be deployed for up to a few months at once. We need to know that the power draw of the electronics, with the power addition of a solar panel, will never deplete all the energy from the battery. The power balance in and out of the system will be referred to as the 'energy budget'. The budget varies on the number of days without sunlight, the frequency of measurements, the battery size, solar panel wattage, etc.
To better evaluate these variables, a python script has been made to help interpret the data.

## Comparing L4931 LDO to LM2596 Buck Converter

Switching regulators such as a buck converter are known to be more efficient at converting large voltage spans. The problem with switching regulators is that they do not perform well when there is no draw, such as when the system enters low power mode. Linear regulators such as an LDO do a good job at having a low quiescent current, but have proportional power losses to current draw and the change in voltage. Because we need to go from 12V to 3.3V, my first instinct was that a switching regulator would be best, and I have done all my developing around this idea. But the cheap switching regulators that I bought draw almost 8 mA Iq which defeats the whole purpose of a low power mode on a microcontroller (on the scale of micro amps). 

Getting efficient low power buck converters are not really possible off the shelf as modules and we are already running a bit late on terms of putting in new PCB orders and doing revisions. This got me thinking that if we are just doing one measurement an hour, the less efficient linear regulators might be better as the system will be sleeping 80% of the time or something like that. 

I prepared a test which had the arduino hold an LED high for 10 seconds, then sleep for 10 seconds. I recorded the current draw of a few of these cycles using an INA228 module. As expected, the sleeping current was significantly less on the LDO than the buck converter but the efficiency while running was much higher on the buck converter. Ideally we have a mix of these but I'm not sure we can get everything by the time we need it. 
