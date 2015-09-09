**class Lane**
owner: Reno Levari

Responsibilities:  maintain "list" (possibly a Queue) of Car objects traversing a lane on a segment of a road, going in one direction.   

Collaborators:  
   TBD.  Possibly, the lane object acts() to return next car to exit from lane segment.  Alternatively, "next" lane segment acts to "pull" a car from "feeder" segment.  OR, perhaps a Traffic Lite pulls and feeds cars to apropriate segments...

Attributes:
  * Lane is probably maintains a Queue. [dequeue() feeds next car ... when the light turns green]
  * count of cars in the lane 
  * ?? info on prior lane(s) that feed, next lane(s)
  * ?congestion or speed "factor" to determine time to traverse from origin to end of segmwent

Methods:
* will need method(s) to return status


