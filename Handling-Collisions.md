## Overview
Detects and responds to collisions between game-objects. The collision handler can handle to shapes of colliders, a circle and a box (the box is Axis Aligned). 

In order for the collision handler to monitor collisions between colliders, it must be stated by using the function _AddCollider_.

## Triggers
If on a collider trigger is toggled on the handler will allow game-objects to pass through or stay inside Colliders. However the collision handler will still recognise any intersections with other colliders as collisions.

## Responding to Collisions
Collision Events are an interface for responding to collisions of a particular collider. This is seperate from the preexisting event system in the game engine. There are two events that every collider has _OnEnter_ and _OnLeave_, as their names state they are triggered when a collider enters/collides with the target collider or stops colliding with the target collider. 
### How to use

Collision Handler Update
## Filtering Collisions
Blacklisting
CollisionMask
CollisionMatrix



_Page Author: Alvin Aggrey_