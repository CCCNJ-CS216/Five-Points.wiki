# Class
## TrafficLight

Owners: Jason / Reno / Nancy
## Responsibilities

* Changes color; Red or Green. Could potentially be be yellow but that doesn't matter for now.
* When constructed is given a timing that determines when it changes color.

## Collaborators

* Controller Class
* Lane

### Principal Attributes

* int color //tells what the current status of the light is.
* final int GREEN = 1
* final int YELLOW = 2
* final int RED = 3;
* Int cycleTime; //passed during construction, counts down every tick

### Required Methods 
 
 * .toString()

 * .getLight() *Returns the status of the light

The future: When we move from a single road to multiple  intersecting roads lights will have to account for going in different direction than straight forward.  At that point more variable and/or classes will be used to account for the different lights.

Page reformatted by Jason Dawson 9/10/2015

