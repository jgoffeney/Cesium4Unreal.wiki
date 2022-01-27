[[Back|Unreal Minimaps]]

## Reference 

* [Minimap (Advanced) Part 2, Ryan Laley](https://www.youtube.com/watch?v=ur6qPtr1wwM)

## Description

This part adds a player icon to match the player rotation.

### Adding an Overlay

We need to create an overlap to allow for image layers to be rendered in the Minimap. 

* Under the Minimap Widget Designer view:
  * Go to the Minimap Widget Hierarchy and delete the Map _Image _component. 
  * Add an _Overlay_ component as a child called Map Overlay and set _Is Variable_.
  * Add an _Image_ component as a child to the _Overlay_ as Map and set _Is Variable_. 
    * Set the _Appearance->Brush->Image_ as the material instance we used previously.  For me _BlueMarbleWithBars_Mat_Inst_.
    * Under _Slot(Overlay Slot)->Padding_ set the horizontal and vertical alignments to fill. 
* Under the Minimap Widget Graph view:
  * The input to the _GetDynamicMaterial_ node is broken so drag in the map variable and connect it. 

### Creating User Icon Widget

The user icon will exist in it own widget layer. 

* Import in the image you will use for the user icon. 
* Create a new blueprint via _User Interface->Widget Blueprint_ (named PlayerIcon_BP). 
  * Open its editor
    * Delete the _Canvas_ component.
    * Add an _Overlay_ component.
    * Add an _Image_ component as a child of the overlay and name it _PlayerIcon_. 
      * Set it _Slot(Overlay Slot)->Padding_ alignment buttons to center. 
      * Under _Appearance->Brush_ set the Image to the user icon file you added.
        * Set _Image Size_ to 32 x 32
  * Switch to the graph
    * Make sure the _PlayerIcon_ variable is exposed
    * Drag on the _PlayerIcon_ variable, create a _SetBrush_ node from it and connects its input exec pin to the _Event Pre Construct_ exec pin.
    * From the _SetBrush_ node's _In Brush_ input create a _MakeSlateBrush_ node. 
      * Set the _MakeSlateBrush->Image_ to your player icon image.
* Open the Minimap widget graph.
  * Add a new function to the graph named _AddPlayerIcon_.
  * Create a node _Create Widget_ and under _Class_ choose the player icon widget _PlayerIconBP_ to construct it at start up. 
  * From the return of _Create Widget_ drag out and _Promote To Variable_ and name the variable _PlayerIcon_.
  * Drag in the _Map Overlay_ variable and create an _AddChildToOverlay_ node.
  * From the _PlayerIcon_ _SET_ node connect the exec pin to _AddChildToOverlay_'s pin and the return to _AddChildToOverlay->Content_ 
    * Child widgets are rendered over their parents.
  * From _AddChildToOverlay_'s return create _SetHorizonalAlignment_ and _SetVerticalAlignment_ nodes with the values set to _Center_.
    * Hook up the exec pins in serial. 

## Rotating the Player Icon (Geospatial Version)

This is similar to the video but for my world map use case.

![CreatePlayerIconFunction](https://user-images.githubusercontent.com/10659547/151186545-2286a1e2-b4f4-4e3e-a072-67cccf1a5403.png)

* Go back to the Minimap event graph and add the _AddPlayerIcon_ function to the end of the Event Construct graph.

![MinimapConstructEventWithIcon](https://user-images.githubusercontent.com/10659547/151187677-40569dcb-6972-4492-abca-4e6b50520a2a.png)

To get the geospatial rotation of the player the _DynamicPawn_ object is grabbed and then the location and rotation of its camera component are grabbed.  The rotation of the Pawn object does not get updated so it has to come from the camera.  Then the Cesium Georeference function _InaccurateTransformRotatorUnrealToEastNorthUp_ is used to transform from Unreal to ENU angles of which the east component provides the icon rotation.

To avoid fiddling with the angle then have your icon in your source image point to the right original.    
     
![PlayerIconRotationGraph](https://user-images.githubusercontent.com/10659547/151383038-b5a179b1-63ca-4a82-8f93-25e89b0d86c1.png)

As the player looks around the arrow updates in the correct direction.  

![AppRotatePlayerIcon](https://user-images.githubusercontent.com/10659547/151384694-90322c94-5fc2-4f01-a179-872139cfe13a.png)