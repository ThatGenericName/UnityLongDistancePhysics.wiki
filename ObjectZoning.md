This folder contains the code used for testing setting up object zoning.

This game uses 2 separate zoning systems
* Globally Aligned Bounding Volumes
* * Spacially Subdivided volumes. 
* * Not directly used by the physics system, instead is setup for the Object Aligned Bounding Volumes along with other proximity detection purposes.
* Axis Aligned Bounding Volumes
* * Used for physics system. Each leaf is a physics cluster.

