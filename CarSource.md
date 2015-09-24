# CarSource
**owner: Jason Dawson
### Responsibilities 

*Creates cars, decides on the route they will take, and places them in appropriate LaneSegments

### Collaborators

* Controller
* Car
* Lane Segment

### Principal Attributes 
private int totalCars // total amount of cars generated for the life of the simulation
private Car newCar  //used to make the cars
private Controller laneFinder  //a reference to the controller. used to find the lanes
private Route newRoute //gotta make routes for the cars

### Required Methods 
* .toString()// returns the totalCars as a string
* .act(int Tick) //implements Actor interface. Uses the mod method to generate cars on certain multiples of tick
* public getTotalCars() //Gives the total amount of cars created during the objects lifetime. for stats.