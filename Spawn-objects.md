## Create objects

### Get API instance
Rather than creating an instance for each plugin, it is recommended to get them as shown below.
```Java
BlockStudioAPI api = BlockStudio.getBlockStudioAPI();
```

***

### Create a object data
First, create ObjectData, and then use it to create a BSObject.

You can create the object data from blocks in as follows.
```Java
String dataName; //Object data's name.
Location baseLocation; //Location of center.
List<Block> blockList; //List of blocks to be converted to ObjectData.

ObjectData objectData = api.createObjectDataFromBlocks(dataName, baseLocation, blockList);
```
How to create ObjectData can be found [here](https://be4rjp.github.io/BlockStudio/javadoc/be4rjp/blockstudio/api/BlockStudioAPI.html).

***

### Create and spawn object
You can create a BSObject from the created ObjectData and spawn it.
```Java
String objectName;
Location baseLocation; //Object's center location.
ObjectData objectData; //Created object data.
double viewDistance; //Object drawing distance.
boolean useBukkitArmorStand; //Whether to use BukkitArmorStand. If you specify true for this, you will not be able to move the object asynchronously.

//If you specified true for useBukkitArmorStand, then it will spawn when the BSObject is created.
BSObject bsObject = api.createObjectFromObjectData(objectName, baseLocation, objectData, viewDistance, useBukkitArmorStand);

//If you specified false for useBukkitArmorStand, then it will spawn when call this method.
bsObject.startTaskAsync(40);
```