# CarSource
**owner: Jason Dawson
### Responsibilities 

*Creates cars, decides on the route they will take, and places them in appropriate LaneSegments

### Collaborators

* Controller
* Car
* Lane Segment
* Route

### Principal Attributes 
private int totalCars // total amount of cars generated for the life of the simulation

private Car newCar  //used to make the cars

private Controller controller //a reference to the controller. used to find the lanes might not need to store this

private Route newRoute //gotta make routes for the cars

private ArrayList<Lane> lanes // An arraylist with all of the lanes in the project

### Required Methods 
* .toString()// returns the totalCars as a string
* .act(int Tick) //implements Actor interface. Generates the carts and puts them in their place
* public getTotalCars() //Gives the total amount of cars created during the objects lifetime. for stats.