## Controller class
**Owner:**  Anthony and Nate 

### Responsibilities:  
* Kick-off method starts the simulation; controls main "loop"

* Instantiate objects passing appopriate references to constructors as needed for messaging
* maintain List of all Actors created

* Loop for simulation: (maintain "tick" count)
* initiate calls to act() method of each Actor object in List  

### Collaborators:  
* Clock: Controllers owns Clock, and passes it to every object's .act() method.


### Principal Attributes:
       a List of "actors" instantiated  [this List traversed at every "tick" as actorObj.act(tick) ]

### Methods required
* .start()
* .toString()
* .count()
* .add()
* .remove()