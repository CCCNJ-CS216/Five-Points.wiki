# TickManager
**owner:** Nate and Anthony
### Responsibilities 
Manages the ticks for each actor.
### Collaborators
* Every actor receives a TickManager upon creation.

### Principal Attributes 
* Manages the ticks for each actor
* Allows for each actor to act after a different number of ticks
* For skeleton project, each actor is initialized to act every tick

### Required Methods 
* tick() - increments the master tick and each actor's tick.  If the actor should act, this method will call its act method
* forceTick() - forces an actor to act, even if the actor's internal count does not indicate it should act.