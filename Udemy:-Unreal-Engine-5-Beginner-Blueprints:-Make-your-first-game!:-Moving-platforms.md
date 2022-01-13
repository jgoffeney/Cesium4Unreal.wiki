[[Back|Udemy: Unreal Engine 5 Beginner Blueprints: Make your first game!]]

This section adds platforms to the game.

## Creating Platforms

### Create Materials

* Create two new material components to make red and green platforms.  
* Click on the component to open the materials editor. You will start with a component of pins to the various material properties.  The goal is to make a green and glowing material (and then do the same for the red material).
* To set the base color create a _VectorParameter_ node and click on its body to open the color menu and select a green. It has 5 output pins with the top being the RGBA color vector and the other's being the values of the individual color channels.  Connect the top pin to the material _Base Color_.  
* To remove any specular highlights create a _Constant_ node (with a default value of 0) and connect it to the material _Specular_. 
* To create the glow, create a _Multiply_ node and connect input A to the RGBA pin of the _VectorParameter_.  Then create a _Constant_ node, set its value to 10 in the Details panel, and connect it to the input B.  Then connect the output to the _Emissive Color_ pin. 

![GreenGlow](https://user-images.githubusercontent.com/10659547/149346211-ed46d483-f8b6-4560-b4bc-ac5406ba070d.png)

### Building Platforms

* Make a hole in the bottom of the level by making 3 copies of the floor and moving them around until there is an rectangular opening in the center. 
* The goal is to create a pair of post objects which the platform will move between. This way you can drop and instance into the scene, move the posts to where you want and the behavior will just work.
* Create a blueprint class based on an Actor and call it _MovingPlatform_.  
  * Open its editor and add two arrow components pointing upwards.  These are the post objects for the platform to move between.  
  * Then create a cube and scale it to about 2.0, 2.0 and 0.2.
  * Create a second cube and scale it to 2.1, 2.1 and 0.18 and assign it the Green Glow material.  In the components tab parent this cube to the main cube so they will move together. 
  * The result is a square platform with a glowing lip.  