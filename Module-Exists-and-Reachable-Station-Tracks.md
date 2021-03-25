The idea behind this comes from Jürgen Riedl, who hand suggestions of how to structure this.

### Module Exit
Corresponds to a gable, and can have 1 (single-track), 2 (double-track) or several tracks for entering/exiting the module.
Each of these tracks can be entry-only, exit-only or entry/exit.

From an entry-track you can only traverse to possible station tracks.
A possible station track is a track
- that have a switchable route from the entry-track to a station-track, 
- and that permits running in the trains travel direction.

To an exit-track you can only traverse from possible station tracks.
A possible station track is a track
- that have a switchable route to the exit-track, 
- and that permits running in the trains travel direction.

Therefore you also need to know if a station-track is bi-directional or one-way and in what direction.

#### East/West Orientation
By visually orientate the station so the most (or average) track direction becomes horisontal, 
the ends of the station will either be on the *west* or *east* side. 
At station exit on the west side, *eastbound* trains will enter and *westbound* trains will exit.
One-way tracks at both *module exits* and *station tracks* could be either *eastbound* or *westbund*. 

