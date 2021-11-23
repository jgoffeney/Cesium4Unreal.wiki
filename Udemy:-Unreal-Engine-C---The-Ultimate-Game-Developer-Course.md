[[Back|Reference Links]]

## Section 2

### Creating Blueprints

Creating a Blueprint is analogous to creating a game object + template in Unity but in one step.  

When creating a new _Actor_ blueprint object it has a single component as a _DefaultSceneRoot_.  This is a required component derived from a _Scene_ component which is an object that has spatial behavior without a physical representation.   

If you add a static mesh to the _Actor_ it will be parented to  _DefaultSceneRoot_.  When you look at the Details->Transform->Mobility there are options of Static, Stationary and Movable.  These affect how light and shadow is calculated.  If a model is static then the shadow is prebaked while if it is movable then the light is updated dynamically.   The stationary value is for lights which are fixed in the world (but may still have varying intensity, color, etc.).

By default when opening the event graph for the Blueprint object is has the default events for _BeginPlay_ (when the game starts), _ActorBeginOverlap_ (when one actor begins to overlap another) and _Tick_ (each frame update).

## [[Section 3: Intro to Unreal Engine C++|Udemy: Unreal Engine C The Ultimate Game Developer Course: Section 3]]

## [[Section 4: The Actor Class|Udemy: Unreal Engine C The Ultimate Game Developer Course: Section 4]]

## [[Section 5: The Pawn Class|Udemy: Unreal Engine C The Ultimate Game Developer Course: Section 5]]

## [[Section 6: The Character Class|Udemy: Unreal Engine C The Ultimate Game Developer Course: Section 6]]

## [[Section 7: Gameplay Mechanics|Udemy: Unreal Engine C The Ultimate Game Developer Course: Section 7]]

## [[Section 8: Combat|Udemy: Unreal Engine C The Ultimate Game Developer Course: Section 8]]

## [[Section 9: Level Changing and Saving the Game|Udemy: Unreal Engine C The Ultimate Game Developer Course: Section 9]]

