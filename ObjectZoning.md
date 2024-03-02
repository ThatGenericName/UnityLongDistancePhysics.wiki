This folder contains the code used for testing setting up object zoning.

This system uses 2 separate zoning systems
* Static Bounding Volumes
* Dynamic Bounding Volumes

# Static Bounding Volumes (`SpatialHashGrid`)

The world is subdivided into fixed, equally sized bounding volumes or "chunks". This system is primarily used for proximity detection and object searching.

Chunks are stored in a dictionary using a Vector3Int and are updated every `FixedUpdate`.

# Dynamic Bounding Volumes (`FloatingSpatialTree`)

These bounding volumes are attached to each object and represents a physics instance. Once leaf nodes are established and updated, a BSP tree is established for the purposes of ray-casting between physics partitions.

While the positioning and contents of each leaf node in the FST is not updated every tick, the tree itself is rebuilt every tick. It seems to be performant enough at the moment but in the future I will be looking into a tree structure that does not rebuild every tick, and also possible multi-threaded implementation of the tree building process. As building the tree has only consisted of a small portion of the runtime I have skipped this portion.

For future reference, some ideas I've come up with so far is:
* Infrequent Rebuilds: reduce the frequency of the tree rebuilds. Simple basic solution.
* Partial Rebuilds: When there's lots of leaf nodes, the top few layers of the tree is unlikely to change much, instead of a full rebuild of the tree every tick, leave that to a certain frequency and only a portion of the tree is rebuilt every tick, and possible at offset frequencies.
* Change threshold: create an algorithm to determine how much the tree from a certain node has changed. Once the amount changed has passed a certain threshold, rebuild the tree from that point.


## Leaf Nodes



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