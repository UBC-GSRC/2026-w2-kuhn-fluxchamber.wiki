# Energy Budget

The flux chamber electronics will be deployed for up to a few months at once. We need to know that the power draw of the electronics, with the power addition of a solar panel, will never deplete all the energy from the battery. The power balance in and out of the system will be referred to as the 'energy budget'. The budget varies on the number of days without sunlight, the frequency of measurements, the battery size, solar panel wattage, etc.
To better evaluate these variables, a python script has been made to help interpret the data.

## Comparing L4931 LDO to LM2596 Buck Converter

Switching regulators such as a buck converter are known to be more efficient at converting large voltage spans. The problem with switching regulators is that they do not perform well when there is no draw, such as when the system enters low power mode. Linear regulators such as an LDO do a good job at having a low quiescent current, but have proportional power losses to current draw and the change in voltage. Because we need to go from 12V to 3.3V, my first instinct was that a switching regulator would be best, and I have done all my developing around this idea. But the cheap switching regulators that I bought draw almost 8 mA Iq which defeats the whole purpose of a low power mode on a microcontroller (on the scale of micro amps). 

Getting efficient low power buck converters are not really possible off the shelf as modules and we are already running a bit late on terms of putting in new PCB orders and doing revisions. This got me thinking that if we are just doing one measurement an hour, the less efficient linear regulators might be better as the system will be sleeping 80% of the time or something like that. 

I prepared a test which had the arduino hold an LED high for 10 seconds, then sleep for 10 seconds. I recorded the current draw of a few of these cycles using an INA228 module. As expected, the sleeping current was significantly less on the LDO than the buck converter but the efficiency while running was much higher on the buck converter. Ideally we have a mix of these but I'm not sure we can get everything by the time we need it. 

## Prioritizing Reliable Deployment for July

Instead of trying to minimize all the power draw, it's much cheaper when you consider engineering time to just buy a bigger solar panel... So instead of fretting too hard, I recorded some data on the current setup and used some rough calculations to see how effective the power savings might be. 

- I recorded a full cycle required to get one piece of data which can be summarized as 
    1. Vent opening (10s)
    2. Fan only (30s)
    3. Vent closing (10s)
    4. Sensor reading (300s)
    5. Sleep (3250s)

> [!NOTE]
> The sum of the time in each state is an hour.

The results of the current setup are below 

<img width="556" height="268" alt="Buck converter results" src="https://github.com/user-attachments/assets/4792e352-93c0-49cf-b20e-8284af2629b0" />

For every 10 mA average saved, you get another day of battery without sunlight. So optimizing at this point does not really add much beyond helping with the robustness of the system if there's a weird weather pattern of over a week of no sunlight. While optimizing does help us reduce costs on needing a big battery, we need to do much more testing. And for now, there are other higher priorities it seems. 

## Energy Budget Bench Testing

I've been burned slightly by trying to predict the battery life on other projects. As this will be deployed in an inaccessible place for me to reach, I want to test it for a decent amount of time on the bench before I'm happy with it. I currently have all the peripherals hooked up to the battery it will be connected to in the field and I'm recording power draw for every second that it's running. I plan to leave this on for a few days to see if my results are meeting my expectations. 

> [!NOTE]
> The timing of each of the states in the firmware is different but it won't be hard to convert. This is ideal as we can get more cycles than we would in the field.

<img width="600" alt="Bench Test Setup" src="https://github.com/user-attachments/assets/00d4bffd-f713-4883-b28e-ca1792c51b38" />