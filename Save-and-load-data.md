### Save a object data
ObjectData can be saved in the following way.
```Java
ObjectData objectData; //Created ObjectData

objectData.saveFile(); //And save as yml file.
```
ObjectData is saved in yml format.
The yml file will be outputted to /plugins/BlockStudio/Objects/.

*It will be saved as object "data's name + .yml".

***

### Load data
All yml files in /plugins/BlockStudio/Objects/ can be load and converted to ObjectData.

You can get the converted data with the specified name.
```Java
BlockStudioAPI api = BlockStudio.getBlockStudioAPI(); //Get api instance.

api.loadAllObjectData(); //Load and convert all yml files.

//For example, if you want to retrieve the ObjectData loaded from the file named "object.yml", 
//specify "object" as the argument.
ObjectData objectData = api.getObjectData("dataName");

//Write your own codes here.
```