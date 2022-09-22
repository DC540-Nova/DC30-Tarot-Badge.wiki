Symptom | Might be...
---|---
Green light at boot, never completes booting|(1) Make sure SD card is seated (2) Try updating to the latest firmware. Early releases had trouble with some cards. (3) Did you make changes to the SD? Follow instructions to create a clean one. Nothing but green usually indicates a failure to mount the SD card.
Goes to menu without touching it|(1) the header pins on the left near the top of the board (front and back) carry the signals for the capacitive touch sensors. Make sure you're not holding it near there. It's best to hold the unit by the bottom half. (2) Did you take the two boards apart? Make sure the header pins are lined up correctly on the left and right, and completely connected. (3) it's always possible a solder joint has come loose. It's more likely to be one of the six connections at the Pico than the header joints. Look near the 1M resistors next to the Pico (underneath the display).

[[Connection Validation with Multimeter]]

We'll add more as we come across new bugs.