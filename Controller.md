## Controller class
**Owner:**  Anthony and Nate 

### Responsibilities:  
* Kick off the entire simulation (.run(long) or .simpleRun())  
* Adjust the timing of the Actors based on their preferences
* Access the information of running objects within the simulation 

### Collaborators:  
* Everything in the project should be an Actor. TickManager wraps Actors. 

### Principal Attributes:
None are public.

### Methods required
* .run()
* .simpleRun()
* .initialize()
* .addActor()
* .getManagers(Class)
* .getActors(Class)
* .adjustManagers()
* .removeActor(Actor)