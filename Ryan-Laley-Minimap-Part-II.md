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