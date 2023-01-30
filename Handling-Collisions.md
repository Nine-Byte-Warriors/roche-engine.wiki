## Overview
Detects and responds to intersections between gameobjects
The Collision Handler is a system which makes finding intersetions between game obejcts and responding to them easy.
The collision system handles two types of colliders Circles and AABBs (Box Colliders).

in order for the collision system to mange collisions hte end-user manually add each collider they eant the system to track.

## Triggers
If on a collider trigger is toggled on the handler will allow game-objects to pass through or stay inside Colliders. However the collision handler will still recognise any intersections with other colliders as collisions.

## Responding to Collisions
Collision Events
An interface for responding to collisions of a particular collider.
### OnEnter
### OnLeave
### How to use

Collision Handler Update
## Filtering Collisions
Blacklisting
CollisionMask
CollisionMatrix



_Page Author: Alvin Aggrey_