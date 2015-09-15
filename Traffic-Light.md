# Class
## trafficLight

Owners: Jason / Reno / Nancy
## Responsibilities

* Changes color; Red or Green. Could potentially be be yellow but that doesn't matter for now.
* When constructed is given a timing that determines when it changes color.

## Collaborators

* Controller Class
* Lane

### Principal Attributes

* Int 1 = Green, Int 2 = Yellow, Int 3 = Red //tells what the current status of the light is.
* Int cycleTime; //passed during construction, counts down every tick

### Required Methods 
 
 * .toString()

 * .getLight() *Returns the status of the light

 * .setLight(int newLight) *Changes the status of the light

The future: When we move from a single road to multiple roads intersecting lights will have to account for going in different direction than straight forward.  At that point more variable and/or classes will be used to account for the different lights.

Page reformatted by Jason Dawson 9/10/2015

