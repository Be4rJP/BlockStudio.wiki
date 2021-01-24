### Set direction and move
Spawned objects can be moved freely.

The way to move it is as follows.
```Java
BSObject bsObject; //Spawned BSObject

Vector direction; //Direction vector.

Location location; //Location where you want to move the object.


bsObject.setDirection(direction);

bsObject.setBaseLocation(location);

bsObject.move(); //MOVE!!

```