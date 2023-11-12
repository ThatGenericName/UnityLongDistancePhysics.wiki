# Overview

[Working Branch for CrossSceneInteraction](https://github.com/ThatGenericName/UnityLongDistancePhysics/tree/Cross-Scene-Interaction)

This folder contains the code used for testing passing information across gameobjects between different physics scenes.

A physics scene controller class, `CrossSceneInteractionController` contains the different scene and object references.

The `FixedUpdate()` call makes the `PhysicsScene.Simulate()` call to each physics scene. 



# Update Logs

## October 21st, 2023

### 16:34 EST

#### Collision Synchronization

Completed the logic for collision synchronization.
 
### 14:39 EST

#### Collision Synchronization
Started progress on some more advanced collision synchronization logic.

For the demo from [yesterday](#october-20th-2023) [(code)](https://github.com/ThatGenericName/UnityLongDistancePhysics/tree/dc974fbdd179b3cdc3f4f1c012c1abff19ae9d2e), a rudimentary collision synchronization system was used, a simple first-come first-served logic was used and other collision synchronization requests for a single object was ignored. Obviously this is not usable for more complex collisions involving multiple objects.

Currently, each `CSI_PhysicsObject` has an ID and a SubID. A 'CSI_CollisionSyncData' struct is used containing some collision data, that being the request object id, request object sub id, and the other collision object ID. I will add pre and post collision kinematic data into the struct.

If 2 sub-objects requests collision synchronization at the same time, if the "other" object for both requests are the same, they will be considered duplicates and the extra will be discarded. If not, it will be kept. Next if there are more than one synchronization request remaining, the pre and post collision data Is used to obtain a difference, which will be averaged to apply to the objects.

There's also the case where a single object makes multiple synchronization requests.


## October 20th, 2023

### 22:10 EST

Upon implementing the jobs based system described in the [last update](#2135-est), I discovered that Unity does not allow physics calls outside of the the main thread, meaning running each PhysicsScene on it's own thread is not possible. However after discovering this I wrote some debug logging to check when script execution occurs. 

The `OnCollision` methods for a GameObject occurs after the physics simulation occurs whilst still being in the physics block. I took advantage of this to test when script execution occurs, and it indicates that the main thread is indeed blocked until the physics simulations are complete, meaning that as long as `CrossSceneInteractionController` runs before other scripts (which can be easily done by setting it's script execution order to be earlier), we will not have to worry about the script execution timings.

### 21:35 EST

Initial test implementation of such a system. Currently the preview scene in the folder demonstrates a single ball interacting with 2 different surfaces each belong to separate scenes.

#### Script Execution Order

[Order of execution for event functions](https://docs.unity3d.com/Manual/ExecutionOrder.html#UpdateOrder) shows a useful flowchart for script execution order (including the engine's subsystems). One issue however is that Unity's `FixedUpdate()` occurs within the same block in the script execution order regardless of which PhysicsScene they belong to. As seen in this [issue on stackoverflow](https://stackoverflow.com/questions/74643902/manual-update-in-physics-scene-doesnt-work-properly-in-unity3d), a GameObject's script records the velocity of the object during a 'FixedUpdate()' call, and that velocity is used during a collision to compute a resulting velocity. However because `PhysicsScene.Simulate()` doesn't make a call to 'FixedUpdate()', that velocity is never even recorded and defaults to the zero vector, leaving the object stuck at a collision point.

For our purposes, this might not be an issue as long as `PhysicsScene.Simulate()` can be complete before the `FixedUpdate()` call occurs in any of the script because we only call for a physics scene to be simulated once per loop. This might be the case as according to the response to [this question](https://forum.unity.com/threads/are-physics-scenes-multithreaded.1405525/), while the physics simulation occurs on another thread, the main thread (where script execution occurs) is blocked until all physics computations are complete.

This does bring up potentially another problem: We loop through all the PhysicsScenes and call `Simulate()` on them individually. Based on the description above it's possible that because the main thread is blocked until simulations are completed, the simulation process end up being sequential. While this is fine on a performance level as this project is meant to overcome floating point precision and not improve performance, it is still undesirable as we could in theory improve performance on devices that has the extra threads to handle multi-threading.

A solution to this problem could be to queue a simulation call for each physics-scene using Unity's Jobs system. 