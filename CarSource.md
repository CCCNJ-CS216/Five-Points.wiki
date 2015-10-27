# CarSource
**Owner:** Jason Dawson

### Responsibilities 
Creates cars, decides on the route they will take, and places them in appropriate Lanes.

### Collaborators

* Controller
* Car
* Lane
* Route

### Principal Attributes 
* A reference to the controller
* A data structure to store references to all of the lanes
* The total number of cars generated during the simulation

### Required Methods 
* constructor -- Initializes the main data structures. Pre-builds the route's the cars will take.  Requires The Controller be passed. Must be constructed AFTER the lanes.
* constructor -- Initializes the main data structures.  Requires four parameters: a reference to the controller and to each of the three lanes. Discreateded
* act -- Generates a new car (with the corresponding route) every time it is called.
* toString -- Returns the total number of cars generated as a string.
* getTotalCars --  Returns the total number of cars generated during the simulation.