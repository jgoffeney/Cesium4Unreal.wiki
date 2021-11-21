[[Back|Udemy: Unreal Engine C   The Ultimate Game Developer Course]]

## Character Assets

### Mixamo

* [Mixamo](https://www.mixamo.com/) : a site for downloading free skeletonized character models with animations.

### Character Imports  

The file type to download is _.fbx_ for Unreal.  To import the model in Unreal right click a content folder and select the top import option which will then bring up an _FBX Import Options_ dialog.  It provides options such as overriding the import skeleton or material, importing animations and performing transforms. For the example everything is left as a default and _Import All_ is pressed. 

**Note**: the imported model will have a "no smoothing group" error. It can be ignored. 

After importing the character model will have several different components in its folder and they are color coded as follows:

* Pink bar: skeletal mesh
* Yellow bar: physics asset
  * The physics assets consists of collider capsules around the models parts to handle internal movement and external collisions when it ragdolls. 
* Aqua bar: skeleton
  * It is the hierarchy of bones and the skeleton essentially morphs the mesh to follow the bones. 
* Green bar: material asset
* Orange bar: texture sample

### Animation Imports

The Maximo browser allows you to browse animations as applied to a given model. It has several options and the _In Place_ option should be selected to have the character perform the animation without actually moving forward automatically.  Our game will control the movement. 

After downloading an animation for our model it is imported as above. The _FBX Import Options_ open again with fewer options.  To add the animation our character the under _Mesh->Skeleton_ select our character model's skeleton from the drop down.  

A dark green bar will denote an animation asset.   

To import several animations at once just select them all within the import browser and then in the options set the skeleton and it will be applied to all of them.

## The Character Class

## The Animation Blueprint

