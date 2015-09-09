## Controller class
Owner:  Anthony and Nate 
                                   [sbw revised 9/9 am for Actor O-O model]

### Responsibilities:  
     * Kick-off method starts the simulation; controls main "loop"

     * 1. Instantiate objects passing appopriate references to constructors as needed for messaging
     *    maintain List of all Actors created

     * Loop for simulation: (maintain "tick" count)
     * 2.  initiate calls to act() method of each Actor object in List  

### Collaborators:  
     [begin to list classes of objects and how they will message with controller]


### Principal Attributes:
       a List of "actors" instantiated  [this List traversed at every "tick" as actorObj.act(tick) ]

### Methods required
    "main()" kicked off to start project simulation