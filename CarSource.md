# CarSource
**Owner:** Jason Dawson
### Responsibilities 

*Creates cars, decides on the route they will take, and places them in appropriate Lanes.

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
* .toString()// returns the totalCars as a string
* .act(int Tick) //implements Actor interface. Generates the carts and puts them in their place
* public getTotalCars() //Gives the total amount of cars created during the objects lifetime. for stats.