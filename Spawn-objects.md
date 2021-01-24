## Create objects

### Get API instance
Rather than creating an instance for each plugin, it is recommended to get them as shown below.
```Java
BlockStudioAPI api = BlockStudio.getBlockStudioAPI();
```
***

#### Create a object
First, create ObjectData, and then use it to create a BSObject.

You can create the object data from blocks in as follows.
```Java
Location baseLocation; //Object's location.
List<Block> blockList; //List of blocks to be converted to ObjectData.

ObjectData objectData = api.createObjectDataFromBlocks("dataName", baseLocation, blockList);
```

