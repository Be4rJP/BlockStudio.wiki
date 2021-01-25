### Set direction and move
Spawned objects can be moved freely. The way to move it is as follows.
```Java
BSObject bsObject; //Spawned BSObject

Vector direction; //Direction vector.

Location location; //Location where you want to move the object.


bsObject.setDirection(direction);

bsObject.setBaseLocation(location);

bsObject.move(); //You did it!!

```
There are several other ways to specify the orientation of an object.

You can find alternative ways [here](https://be4rjp.github.io/BlockStudio/javadoc/be4rjp/blockstudio/api/BSObject.html).