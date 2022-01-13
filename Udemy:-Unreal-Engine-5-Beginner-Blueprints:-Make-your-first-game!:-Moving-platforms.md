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