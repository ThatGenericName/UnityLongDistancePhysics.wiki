# Overview

This folder contains the code used for testing passing information across gameobjects between different physics scenes.

A physics scene controller class, `CrossSceneInteractionController` contains the different scene and object references.

The `FixedUpdate()` call makes the `PhysicsScene.Simulate()` call to each physics scene. 



# Update Logs

## October 20th, 2023

### 22:10 EST

Upon implementing the jobs based system described in the [last update](#2135-est-1), 

### 21:35 EST (1)

Initial test implementation of such a system. Currently the preview scene in the folder demonstrates a single ball interacting with 2 different surfaces each belong to separate scenes.

#### Script Execution Order

[Order of execution for event functions](https://docs.unity3d.com/Manual/ExecutionOrder.html#UpdateOrder) shows a useful flowchart for script execution order (including the engine's subsystems). One issue however is that Unity's `FixedUpdate()` occurs within the same block in the script execution order regardless of which PhysicsScene they belong to. As seen in this [issue on stackoverflow](https://stackoverflow.com/questions/74643902/manual-update-in-physics-scene-doesnt-work-properly-in-unity3d), a GameObject's script records the velocity of the object during a 'FixedUpdate()' call, and that velocity is used during a collision to compute a resulting velocity. However because `PhysicsScene.Simulate()` doesn't make a call to 'FixedUpdate()', that velocity is never even recorded and defaults to the zero vector, leaving the object stuck at a collision point.

For our purposes, this might not be an issue as long as `PhysicsScene.Simulate()` can be complete before the `FixedUpdate()` call occurs in any of the script because we only call for a physics scene to be simulated once per loop. This might be the case as according to the response to [this question](https://forum.unity.com/threads/are-physics-scenes-multithreaded.1405525/), while the physics simulation occurs on another thread, the main thread (where script execution occurs) is blocked until all physics computations are complete.

This does bring up potentially another problem: We loop through all the PhysicsScenes and call `Simulate()` on them individually. Based on the description above it's possible that because the main thread is blocked until simulations are completed, the simulation process end up being sequential. While this is fine on a performance level as this project is meant to overcome floating point precision and not improve performance, it is still undesirable as we could in theory improve performance on devices that has the extra threads to handle multi-threading.

A solution to this problem could be to queue a simulation call for each physics-scene using Unity's Jobs system. 