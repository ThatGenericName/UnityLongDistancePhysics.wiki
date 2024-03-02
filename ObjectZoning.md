This folder contains the code used for testing setting up object zoning.

This system uses 2 separate zoning systems
* Static Bounding Volumes
* Dynamic Bounding Volumes

# Static Bounding Volumes

The world is subdivided into fixed, equally sized bounding volumes or "chunks". This system is primarily used for proximity detection and object searching.

Chunks are stored in a dictionary using a 3 integer key and are updated every `FixedUpdate`.

# Dynamic Bounding Volumes

These bounding volumes are attached to each object and represents a physics instance. Once leaf nodes are established and updated, a BSP tree is established for the purposes of ray-casting between physics partitions.

## Leaf Nodes

Objects are sorted by 2 categories, Priority 0, 1.

Priority 0 objects always need their own node. Although they can belong in other nodes they will always have their own node.

Priority 1 objects, only have their own node if there are no other nodes they can be inserted into. 

To setup these leaf nodes, nodes are created for all priority 0 objects. Next, Priority 1 objects are inserted into these nodes. Remaining uninserted "free objects" are then organized into spatially aligned Octatrees to determine node centers.

### Leaf Node Occlusion.

To reduce duplicate physics simulations, an "occlusion" system exists for inserting objects into nodes. If there is another node between an object and the node center, it will not be added into the node. Essentially as a Node will always simulate objects around itself, for another node in some direction, it does not need to worry about simulating objects that are on the opposite side of the node.

# Update Logs

## March 1st, 2024
I resumed working on this over the last 2 weeks and have completed an initial version of the data structures above. I 

Within the project they are called `SpatialHashGrid`(named that because [I was watching SimonDev's video on the same concept when I had resumed this project](https://youtu.be/sx4IIQL0x7c?si=FmosRpXU6RMsLqwC)), and `FloatingSpatialTree`.

## November 12th, 2023

Begun work on a more polished version of the code. Uses [Bounds](https://docs.unity3d.com/ScriptReference/Bounds.html) for intersection tests instead of my own solution. A few extension methods are created in /LongDistancePhysics/ for this struct.

## November 11th, 2023

The folders `/ObjectZoning1/` and `/ObjectZoning2/` contains initial test and demo code, they're very unorganized. ObjectZoning3 will contain the organized code meant to be much closer to what the final result should be. 