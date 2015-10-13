# Skeleton Scenerio 
**Owner:**
Josue Gomez, Brandon Hasher

**Description**
 Cars, three lanes, and a traffic light that alternates from red to green at an intersection will be created.
The number of cars in a lane, the rate at which cars appear in a lane, the time it takes for a car to reach the intersection, and the time it takes for it to travel the total distance of a lane will be recorded.

## Current Classes
* [**TickManager**](https://github.com/CCCNJ-CS216/Five-Points/wiki/TickManager)   
 * Manages the ticks for each actor.

* [**Car**](https://github.com/CCCNJ-CS216/Five-Points/wiki/Car)
 * Simulates a car in this project. Each car will know the lane it is currently in and the routes it must traverse during its lifetime. The car also moves itself out of one lane and into the next whenever its act() method is called.

* [**CarSource**](https://github.com/CCCNJ-CS216/Five-Points/wiki/CarSource)
 * Creates cars, decides on the route they will take, and places them in appropriate Lanes.

* [**Controller**](https://github.com/CCCNJ-CS216/Five-Points/wiki/Controller)
 * Kick-off method starts the simulation; controls main "loop"

* [**Lane**](https://github.com/CCCNJ-CS216/Five-Points/wiki/Lane)
 * Maintain "list" (possibly a Queue) of Car objects traversing a lane on a segment of a road, going in one direction. 

* [**Queue**](https://github.com/CCCNJ-CS216/Five-Points/wiki/Queue)
 * Queue will be responsible for keeping a collection of cars that will hold places in lane. 

* [**Stack**](https://github.com/CCCNJ-CS216/Five-Points/wiki/Stack)
 * The Stack class will have two main operations: push and pop.
 * These two functions will control the elements that will be added or removed from the list of objects.
 * The Stack class will also return the number of elements in the collection.

* **Actor**

* **Node**

* [**TrafficLight**](https://github.com/CCCNJ-CS216/Five-Points/wiki/Traffic-Light)


 * Changes color; Red or Green. Could potentially be be yellow but that doesn't matter for now.
 * When constructed is given a timing that determines when it changes color.


  * (Traffic light has a team for [Core act process](https://github.com/CCCNJ-CS216/Five-Points/wiki/TrafficLite-act%28%29-Process))

* **Main**

* **Direction**

* **Pair**

* **Stats**

* **SimnplePair**

* **Picky**

* **Route**

* **LightColors**
