# MKRF Lake Test 2026-05-29

Devin, Nikky, and I went to Malcom Knapp Research Forest to do a first field test of the auto chamber. It was a beautiful sunny day with slight winds on the lake. MKRF staff dropped canoes off for us at an earlier date so we could use them to get to the center of the lake. The test went well and a lot of lessons were learned in the process.

## TLDR: 

- JST connectors are nice to go to from wire to board, but are not friendly going through cable glands. We need a waterproof bulkhead or waterproof connectors that hang out of the boxes. Otherwise, we permanently need to carry the chamber and the data logger together on a short tether. The waterproof JST connectors we have do not work for 20 gauge wire which is all the wire that we have... I'll buy a DT Deutsch connector kit from amazon for even just the tool itself. If we need to reup, we can get genuine ones from Digikey.
- We need to test the max length that the I2C connection can reliably function as the current 1m cable is a bit short.
- The holes in the center of the foam buoys hold water and pour out a significant amount of water when the chamber is removed from the surface.
- 5 minutes in this lake had almost no obvious accumulation of CO2. 
- Splash guard is necessary for the sensors in the chamber.
- Minimizing the need for craftsmanship for assembly clearance is ideal for repeatability and consistency across multiple chambers. 
- There was water in the data logger case... it was because I forgot to tighten the cable glands enough. Another reason why it's important to have the connectors outside the case!
- Having a complete firmware test suite was confidence inspiring to confirm all peripherals were connected and functioning.
- The small button battery on the RTC died from a few months ago... it might be good to figure out a larger capacity battery for the RTC. 

## Data:

Date | Time | CO2 (ppm) | Temperature (C) | RH (%) | Analog Voltage for Methane | 
-- | -- | -- | -- | -- | --
2026-05-28 | 13:43:28 | 471 | 34.9 | 41.2 | 0.445
2026-05-28 | 13:51:40 | 465 | 35.2 | 41.2 | 0.368
2026-05-28 | 13:59:52 | 487 | 35.4 | 44.2 | 0.297
2026-05-28 | 14:08:04 | 468 | 33.3 | 42 | 0.279
2026-05-28 | 14:16:16 | 469 | 37.8 | 32.4 | 0.276
2026-05-28 | 14:24:28 | 461 | 37.6 | 39.5 | 0.292
2026-05-28 | 14:32:40 | 462 | 38 | 37.5 | 0.29

## Pictures

[Link](https://ubcca-my.sharepoint.com/:f:/r/personal/adam_fong_ubc_ca/Documents/pictures/auto_flux_chamber_mkrf_2026-05-28?csf=1&web=1&e=FmOAuZ)





