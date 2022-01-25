[[Back|Unreal Minimaps]]

## Reference 

* [Minimap (Advanced) Part 2, Ryan Laley](https://www.youtube.com/watch?v=ur6qPtr1wwM)

## Description

This part adds a player icon to match the player rotation.

### Adding an Overlay

We need to create an overlap to allow for image layers to be rendered in the Minimap. 

* Go to the Minimap Widget Hierarchy and delete the Map _Image _component. 
* Add an _Overlay_ component as a child.
* Add an _Image_ component as a child to the _Overlay_. 