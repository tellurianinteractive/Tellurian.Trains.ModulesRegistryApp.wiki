### Distance
Distance is the first factor for calculate run time between stations.
Distance can be defined on several levels:
* As an *estimated distance* for a stretch between two adjacent stations in a particular *layout*.
* As the *sum of the track lengths of all modules* between two adjacent stations in a particular *layout*, plus 50% of the length of the two stations.

### Speed
Speed is the second factor for calculate run time between stations.
Speed can be defined on several levels:
* A *default speed* in the planning system.
* A *default speed* for the *layout*
* An *average speed* for a stretch between two adjacent stations in a particular *layout*.
* As *max speed* per *module*
* As an overridden *max speed* for modules in a particular *layout*.
* As a *max speed* for an engine without load.
* As a *max speed* for a train.

### Time
Calculation of run times will use some formula where the *distance* and *speed* are the inputs. 
Especially these factors come into play:
* The *scale* of the *layout*.
* The expected *clock speed* to use for the fast clock.
* Expected *acceleration* and *deacceleration* (braking) at departures and arrivals.