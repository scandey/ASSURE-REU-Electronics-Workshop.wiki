I won't discuss this in detail, but if you're curious about the world of hardware development: 

### Hardware words that I wish I had been taught when I joined the lab

We generally divide our electronics into three categories depending on use:
- "Flight" or "flight model" (FM)
- "Engineering model" (EM) or "engineering test unit" (ETU)
- "Ground systems equipment" (GSE) 

### Flight hardware
Flight is the fanciest, the stuff that will actually go to space. In general, if there is a sign in the lab saying "Flight" just don't go near it without permission and training. Theoretically, a single touch can cause a electrostatic discharge (ESD) of up to a few thousand volts that destroys the electronics. We also worry about keeping the flight hardware very clean. 


### Engineering hardware
Engineering models do not go to space. These are test units for the flight hardware, sometimes using different components or older designs. We still worry about ESD, but we accept more risk with EMs/ETUs and the training required is more limited. Generally you should be wearing an ESD wrist-strap plugged into the bench you are working at before touching EM hardware. Gloves are not required. 


### Ground systems equipment
Ground systems equipment is all of the electronics needed to interact with our other hardware. Like EM hardware, wearing a wrist-strap is good, but additional precautions aren't needed.


### What does this mean for us
The microcontrollers we'll be working with are even less sensitive to ESD events, so we're going to skip on the protections for now.