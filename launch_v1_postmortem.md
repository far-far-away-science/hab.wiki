**Recommendations for next launch**:
* Payload should be easy to attach to the balloon and boards should be easy to install there as well.
* Raspberry PI was quite hot on the ground
* All parts of the system should have status lights or displays which are visible from outside so we can make a go no go decision
* Everybody should wear hiking boots
* We need to have maybe 2 cameras, turn on cameras before releasing the balloon
* Might be a good idea to have a quadcopter which can detect radio signal so we can find payload better
* Pack food/lunch/dinner so we can it in the car or immediately after recovering payload
* Send one car in advance in a direction of predicted balloon movement
* Bring spares of everything, including SD cards
* Have APRS setup in car ahead of time
    * Decide on carpools ahead of time so the above can happen
* Electron backup? Lora? SSTV/ATV xmit?
* SSID per gps or pick the best GPS in software...
* Fix message/alt format
* Fly a plane?
* Write the contact info on it
* Weight/volume measurement for helium
* Bring more water bottles to hold tarp
* Develop or choose best APRS or other radio software to all cars (share best practices, etc)
* Do more formal stages completion reviews (to make sure things can be fixed sooner and before the launch)
* Need to code all boards so in case of the failure things will restart or reboot/restart
* If possible use longer cables for GPS antennas so we can mount GPS inside or even solder them on the same board as MCU.
* Having 2 GPS is a good thing as we have 2 antennas and higher chance of a fix on the ground (as package can get damaged).
* Assign person to take photos and videos of the event
* People who take anything which has data related to launch (telemetry, videos, photos) should agree to publish it within 24 hours to all other members

Please add you thoughts here:

**Failure analysis**:

1) P0: GoPro did not record video. Potential issues (analysis ongoing): 
- Improper foam case. SD card "stop" button could have been pressed by the foam case
- Untested 64 GB SD card swapped last-minute as original SD card failed (no other spares available?). Not sure if our GoPro supports 64 GB cards (documentation on the web implies no). Should be easy to test post-mortem with the same exact card (after saving all the data of course :-) ).
- Potential SD card corruption later on caused the loss of data. (investigation TBD).

Lessons learned: 
- Never fly something untested. 
- Always have tested spares available for everything (tested spare SD cards)
- Design for recoverability/redundancy on all critical parts. Use two GoPros or more. Different models even better. 
- add telemetry for GoPro running (LED "light on" detection, etc) and transmit/log it it as part of regular telemetry. Do not launch if GoPro does not work. 
- Block possibility that "off" button is pressed (cap on top of it?)

2) P0: Raspberry Pi failed to log after 8 km. Final altitude not captured. Potential issues (analysis ongoing): 
- missing watchdog-initiated reboot procedure? (feature identified during design but not implemented) 
- I2C driver bug (unclear if it was fully fixed in our build?)
- old/improper Windows version on the SD card? (to be verified)
- temperature stress? (no thermal sensor on the Raspberry Pi CPU). Equipment not yet tested in vacuum prior to flight. Easy to test post-mortem though (we have a vacuum chamber)

Lessons learned:
- Never fly something untested. Try testing for near-vacuum conditions on ground prior to flight
- Design for recoverability/redundancy on all parts. Everything needs to be actively restartable (by a watchdog, etc) if it enters in a bad state. 
- Add more redundant telemetry to figure out what's going on (separate log storage in Flash?) 

3) P1 - unclear Helium measurement procedure (that said, it turned out that the amount of Helium was exactly right, but we were lucky). Root causes:
- We did not have accurate weight measurement device
- Weight of the Helium adapter unknown

Lessons learned:
- we need to have a clear idea about the exact weight of the balloon, adapters and the water bottle counterbalance (water bottle sizing). Precision should be grams.  
- prepare pre-measured water bottle using weight number above. This can be done well before launch.
- just as a backup, bring an additional water bottle and accurate digital scale for weight measurement