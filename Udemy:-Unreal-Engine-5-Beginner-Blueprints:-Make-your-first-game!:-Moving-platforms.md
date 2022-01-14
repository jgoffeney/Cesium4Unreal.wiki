[[Back|Udemy: Unreal Engine 5 Beginner Blueprints: Make your first game!]]

This section adds platforms to the game.

## Create Materials

* Create two new material components to make red and green platforms.  
* Click on the component to open the materials editor. You will start with a component of pins to the various material properties.  The goal is to make a green and glowing material (and then do the same for the red material).
* To set the base color create a _VectorParameter_ node and click on its body to open the color menu and select a green. It has 5 output pins with the top being the RGBA color vector and the other's being the values of the individual color channels.  Connect the top pin to the material _Base Color_.  
* To remove any specular highlights create a _Constant_ node (with a default value of 0) and connect it to the material _Specular_. 
* To create the glow, create a _Multiply_ node and connect input A to the RGBA pin of the _VectorParameter_.  Then create a _Constant_ node, set its value to 10 in the Details panel, and connect it to the input B.  Then connect the output to the _Emissive Color_ pin. 

![GreenGlow](https://user-images.githubusercontent.com/10659547/149346211-ed46d483-f8b6-4560-b4bc-ac5406ba070d.png)

## Building Platforms

* Make a hole in the bottom of the level by making 3 copies of the floor and moving them around until there is an rectangular opening in the center. 

### Creating the Geometry 

* The goal is to create a pair of post objects which the platform will move between. This way you can drop and instance into the scene, move the posts to where you want and the behavior will just work. 
* Create a blueprint class based on an Actor and call it _MovingPlatform_.  
  * Open its editor and add two arrow components pointing upwards.  These are the post objects for the platform to move between. Name them _Point1_ and _Point2_.  
  * Then create a cube (named Platform) and scale it to about 2.0, 2.0 and 0.2.
  * Create a second cube (named Edge Glow) and scale it to 2.1, 2.1 and 0.18 and assign it the Green Glow material.  In the components tab parent this cube to the main cube so they will move together. 
  * The result is a square platform with a glowing lip.  

### Creating the Graph

Switch to the graph for the Platform.  

#### Adding Variables

Add four variables via the _Variables_ section to provide configuration for the platforms.  As you add them click to the Eye icon at the right to open to make them publicly accessible and editable.  After you compile the blueprint you can set the variable default values in their _Details_.

* _Ease In_ as Boolean : Does it slow when approaching a post or is it constant speed? (Default: False)
* _Move Time_ as Float : How fast does the platform move? (Default: 3)
* _Pause Time_ as Float : How long does the platform pause at a post? (Default: 1)
* _Activate_ as Boolean : Is the platform active for movement? (Default: True)

#### Programming the Graph

##### Event BeginPlay

The graph from this node is responsible for initializing the platform to start at the first arrow and set its edge to red if it is not active. 

* From the event exec pin create a _Branch_ node with the condition being the _Activate_ variable. 
  * From the False pin:
    * Create a _SetMaterial_ node with its Target connected to the _Edge Glow_ cube and its material as the RedGlow material we created.  So if the platform is set to inactive it stays where it was placed and its edge is red.
  * From the True pin: 
    * Create a _SetWorldLocation_ pin and set up its inputs as:
      * Target: connect to an instance of the _Platform_ cube
      * New Location:  Drag in _Point1_ and connect its output to a _GetWorldLocation_ node and, then, connect its Return Value to the New Location pin of _SetWorldLocation_.
   * As a result an active platform will start at the location of _Point1_.     
   * From the output pin of _SetWorldLocation_ create a _MoveComponentTo_ node and set up its inputs to make the platform move to Point2
     * Target: connect to an instance of the _Platform_ cube
     * TargetRelativeLocation: connect an instance of _Point2_ to a _GetRelativeLocation_ node to input
     * Ease Out and Ease In: connect to our _Ease In_ variable
     * Over Time: connect to our _Move Time_ variable. 
   * Repeat (or copy) the above node and its inputs but then replace _Point2_ with _Point1_ for the _TargetRelativeLocation_ input.  This moves the platform from _Point2_ back to _Point1_
   * From the output of the first _MoveComponentTo_ create a _Delay_ node with its input Duration set to our variable _Pause Time_ so the platform waits at Point2 for the duration. 
   * From the output of _Delay_ create a _FlipFlop_ node. This node swaps between its A and B output pins each time it is called.  Functionally this will move the platform from Point1 to Point2 and then move it back the next iteration. 
   * Now do some wiring:
     * The outputs of both of the _MoveComponentTo_ nodes should go to the input of _Delay_ so both will pause when movement is complete.
     * The output of _Delay_ should be the input of _FlipFlop_ so after the pause the platform will start moving back.
     * The A output of _FlipFlop_ should go to the input of the _MoveComponentTo_ that moves toward Point1.
     * The B output of _FlipFlop_ should go to the input of the _MoveComponentTo_ that moves toward Point2.

![Platform](https://user-images.githubusercontent.com/10659547/149397972-f2502674-bc04-43f5-8ce2-7d207fa11bdb.png)

## Adding Pressure Plates

Create a new blueprint Actor called PressurePlate. It is composed of a cube (named _Plate_) scaled to (2.0, 2.0, 0.1) with a slightly smaller cube (named _Glow_ and parented to _Plate_) protruding from it with the Red Glow material so it appears there is a button on top. It is red by default but turns green when it is ready to be stepped on. Then add a _Box Collision_ as _Box_ (parented to _Plate_)and size it to just contain the pressure plate cubes. 

### Creating the Graph

Switch to the graph for the PressurePlate.  

#### Adding Variables

* _Platform Ref_ as _Moving Platform_: a reference to a specific platform object

#### Programming the Graph

* Select _Box_ and from its _Details->Events_ select _On Component Begin Overlap_. An event will be fired whenever anything collides with _Box_. 
* From the  _On Component Begin Overlap_ drag out a _Cast To FirstPersonCharacter_ node.  This is a check to see if the collider with the _Box_ is a _FirstPersonCharacter_.
* From the  _Cast To FirstPersonCharacter_ node output create a _Do Once_ node.
* From the _Do Once_ node create a _Set Material_ node with the _Glow_ cube as the Target and the Material set to the _Green Glow_.  
* We will return to this below...

* Switch To the _MovingPlatform_ blueprint to create an event dispatcher. 
  * For the blueprint add a new entry for _EVENT DISPATCHERS_ and give it the name _Activate Platform_.
    * Drag it onto the _MovingPlatform_ blueprint and select _Bind_ when it asks and then insert it between the _Event BeginPlay_ node and the _Branch_ node. 
    * From the newly added node drag from the _Event_ pin and create a _Custom Event_ named _Active_.
      * This custom event is now callable from other blueprints to activate the platform. 
    * From the event pin create a new _Set Material_ node for the _Edge Glow_ platform and set the material as the _Green Glow_.  
    * Connect the  _Set Material_ node exec pin to the existing _Move Component To_ node that targets _Point2_.  
 
**NOTE:** for the blueprint below the _Branch_ node was moved after the _SetWorldLocation_ to make sure all platforms will begin at their _Point1_ location. 

![PlatformWithCustomEvent](https://user-images.githubusercontent.com/10659547/149408329-e3caed54-a184-46bf-8479-6feb69faa6ac.png) 

* Go back to the _Pressure Plate_ graph.
* Drag in the _Platform Ref_ variable and from its output create a _Call Activate Platform_ node and connect its input to the _Set Material_ node output.
* When the character collides (steps on) the pressure plate then it turns to green and activates the platform.

![PressurePlateActivate](https://user-images.githubusercontent.com/10659547/149415665-a7ce6473-4cab-49ca-99ab-0e7bf32f68b1.png)

## Adding Sounds

### Pressure Plate

The pressure plate will make a sound the first time it is stepped on.

#### Audio Details

* In the viewport for the _Pressure Plate_ blueprint add an _Audio_ component and parent it to the _Plate_ component.   
* Within the _Audio_ details:
  * Set the _Sound_ to the _PressurePlateSound.wav_.
  * Under _Attenuation_ set _Override Attenuation_.
  * Under _Attenuation Volume_ reduce the _Inner Radius_ to about 200 to encompass the object but also the player's head when standing on it, then set the _Falloff Distance_ to about 2000 and set the _Attenuation Function to _Natural Sound_.
  * Under _Attenuation (Spatialization)_ set to the _Spatialization Method_ to _Binaural_.
  * Under _Activation_ uncheck _Auto Activate_.

#### Event Graph

* The graph from the _On Component Begin Overlap_ event is extended.   
* Drag in the _ActivationSound_ component and create an _Activate_ node and connect its input to the output of _Call Activate Platform_.

![PressurePlateActivateWithSound](https://user-images.githubusercontent.com/10659547/149535887-6d623433-0823-44a1-9a5b-12e216aeaa7b.png)

### Platform

The platform will make a continuous hum unless it is deactivated.

#### Audio Details

* Mostly repeat the steps for the _Pressure Plate_ with _Audio_ component (_PlatformHum_) parented to the _Platform_ and the _PlatformHum.wav_ sound being used.
  * Under _Sound_ after setting the file open the sound material and check _Sound->Looping_.
  * Under _Attenuation Volume_ reduce the _Inner Radius_ to just encompass the object, then set the _Falloff Distance_ to about 1500
  * Under _Activation_ leave _Auto Activate_ checked.

#### Event Graph

* Turning off the sound
  * Drag in an instance of the _PlatformHum_ object and create a _SetVolumeMultiplier_ node.  
  * Connect its input to the output exec pin of the _SetMaterial_ that is part of the False output path of the _Branch_ node.
* Turning on the sound
  * Drag in an instance of the _PlatformHum_ object and create a _SetVolumeMultiplier_ node with the parameter _New Volume Multiplier_ set to 2.0.  
  * Find the _SetMaterial_ node coming off of the _Active_ event node and insert the _SetVolumeMultiplier_ node between its output and the _MoveComponentTo_ node it is originally connected to.

![PlatformWithCustomEventAndSound](https://user-images.githubusercontent.com/10659547/149536212-82bd414f-f7f6-46ed-99ed-2d991f6664db.png)