## Controller class
**Owner:**  Anthony and Nate 

### Responsibilities:  
* Kick-off method starts the simulation; controls main "loop"

* Instantiate objects passing appopriate references to constructors as needed for messaging
* maintain List of all Actors created

* Loop for simulation: (maintain "tick" count)
* initiate calls to act() method of each Actor object in List  

### Collaborators:  
* Every actor in the project is a collaborator.  The controller will instantiate all actors and will update their states every "tick."

### Principal Attributes:
a List of "actors" instantiated  [this List traversed at every "tick" as actorObj.act(tick) ]

### Methods required
* .start()
* .toString()
* .count()
* .add()
* .remove()