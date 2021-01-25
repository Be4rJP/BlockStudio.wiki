### yml file rules
This api allows you to export the object data to a yml file, but in addition you can edit it.

This section introduces the rules for saving the yml file.

```yml
#/plugins/BlockStudio/Objects/example.yml

version: 1
cube-data:
- Material{STONE} ItemName{} Relative{0, 0, 0} Angle{90.0, 0.0, 0.0}
- Material{WHITE_WOOL} ItemName{} Relative{0, 1, 0} Angle{45.0, 0.0, 0.0}
- Material{WHITE_WOOL} ItemName{} Relative{0, 2, 0} Angle{0.0, 0.0, 0.0}
- Material{WHITE_WOOL} ItemName{} Relative{0, -1, 0} Angle{0.0, 0.0, 0.0}
- Material{WHITE_WOOL} ItemName{} Relative{0, -2, 0} Angle{0.0, 0.0, 0.0}
```

#### version: 1
This represents the version of the object data.
#### cube-data:
The line below this is the data for each block that makes up the object.
#### Material{STONE}
This represents the material of this block.
#### ItemName{}
This is the item name of the block to be spawned.
Setting this name will allow Optifine's CIT to be used.
#### Relative{0, 0, 0}
This is the relative coordinate from the center of the object to which this block belongs.
#### Angle{0.0, 0.0, 0.0}
This is the tilt of the object to which this block belongs, relative to the reference axis, in Euler angles of the armor stand.

![Example of creating an object by loading example.yml.](https://i.imgur.com/G2yC8N1.png)
