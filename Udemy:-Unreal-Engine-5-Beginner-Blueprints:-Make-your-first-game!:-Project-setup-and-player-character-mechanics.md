[[Back|Udemy: Unreal Engine 5 Beginner Blueprints: Make your first game!]]

The game project is using the _First Person_ template with blueprints and starter content.

## Intro to Blueprints

Hovering over a link and pressing _Alt_ will delete the link which using _Crtl_ will grab the link at which ever end it closer to the mouse click.

By selecting several node you can right click and choose _Alignment_ to automatically clean up the layout by picking an option. You can also choose _Create Comment From Selection_ to group the selected nodes in a box and add a comment label to it to specify the functionality or whatever you like.

_Cntl-W_ is the Unreal specific hotkey for duplicating a selection. 

### Hello World

The level blueprint is opened and a simple graph is created by using a _1_ key event with it _Pressed_ pin going to a _Print String_ node. 

## Cleaning Up

The example game being created is not a shooter so it does not need the default objects like a gun and a cross hair. In the viewport for the _FirstPersonCharacter_ everything was deleted except the camera and capsule. Then the camera is moved so the front is about in the middle of the capsule width.  

Then within the event graph for the same object we need to delete the gun related (as shown by the blueprint compiler) _Spawn projectile_ and _If HMD and Motion Controllers..._ (the latter is actually for VR so removing the whole thing would be a problem if the game was still VR). Then in the construction script graph remove the _AttachCompononentToComponent_ node which attached the gun to the character on start up.

To remove the crosshair go to the _FirstPersonHUD_ blueprint and open it. Within the event graph immediately a graph for _Draw crosshair in center of screen_.  Delete it. 
 
## Adding Sprint

To add a run button we need to update _FirstPersonCharacter_.  But first we need to add a new _Action Mapping_ in _Project Settings->Engine->Input_, name it _Sprint_ and set it to the left shift key. Go to the _FirstPersonCharacter_ event graph and add the _Sprint_ node.  From the components tab drag in _Character Movement_ to the event graph to make a reference node to access its variables. For to run the key press sets the _MaxWalkSpeed_ to 1000.0 and on release resets it to 600.0. 

![Sprint](https://user-images.githubusercontent.com/10659547/149200652-6315ba95-4adc-4fb1-9e16-539997a439d2.png)

## Tuning Player Movement

The default character motion can feel floaty.  To adjust it go to the _FirstPersonCharacter->Character Movement_. 

* _CHARACTER MOVEMENT (GENERAL SETTINGS)_ 
  * Adjust the _Gravity Scale_ to 2.8 for a better feel 
  * Increase _Max Acceleration_ to 10000 for faster transition from walking to running.
* _CHARACTER MOVEMENT (JUMPING/FALLING)_ 
  * For _Jump Z Velocity_ set to 900 to compensate for the increase in _Gravity Scale_ for jump height. 
  * Set _Air Control_ to 0.3 to allow for a little movement control while in the air for a gamey feeling.

## Adding Head Bobbing

Create a new blueprint with the _MatineeCameraShake_ base class (and name it WalkShake) and open it. We are not creating any new graphs for it but adjusting its variables. 

* _OSCILLATION_
  * Set _Oscillation Duration_ to a very high value to ensure it lasts for the entire time someone is walking.  
  * Set _Oscillation Blend In Time_ and _Oscillation Blend Out Time_ to 0.3.
  * _Loc Oscillation_
    * _Y_
      * Set _Amplitude_ to 5.0 and _Frequency_ to 7.0 
    * _Z_
      * Set _Amplitude_ to 5.0 and _Frequency_ to 15.0, and _Initial Offset_ to Zero

Open _FirstPersonCharacter_ blueprint and create a graph. 

* Add event _Tick_.  We will come back to it.
* Add _GetVelocity_ node and on its output pin right click and select _Split Struct Pin_ will which take the Vector output pin and convert it into separate X, Y and Z outputs. 
* For both of the X and Y outputs create _Greater_ and _Less_ nodes with comparison values of 50 and -50 respectively.  This checks if the player velocity in the ground plane is moving fast enough to trigger the head shake in the forward or backward direction. 
* Add _OR Boolean_ and use the _Add Pin_ button to add 2 more input pins and hook up all the previous comparison nodes. 
* Add _IsMovingOnTheGround_ adds a reference to _CharacterMovement_ and the function _IsMovingOnTheGround_ to check if the character is indeed on the ground to ensure head shake is off when jumping or falling.
* Add _AND Boolean_ and connect the outputs of _OR_ and _IsMovingOnTheGround_ so the character has to be moving over a given velocity and in contact with the ground. 
* Off the _Event Tick_ exec pin add a _Branch_ node which acts as a programing if statement. Connect the _And_ output to the _Branch_ input. 
* From _Branch_ True pin create a _Sequence_ node.  Create a separate _Sequence_ for the False pin. A _Sequence_ executes its output pins in order.  
* From the Then 0 pins of each of the _Sequence_ nodes create a _Do Once_ node.  A _Do Once_ node will only allow the nodes from its output pin to be performed once (until it is reset).  This is a way to toggle head shake on and off for the above velocity/ground conditions instead of trying to do it every frame.  From the Then 1 pin of each _Sequence_ hook up to its opposite _Do Once_ Reset.  When one sequence completes its Then 0 / Do Once connected nodes then they are disabled but the other sequence is enabled.  When head shake starts it stays running with an option to try to keep turning it on but the option to switch it off is enabled.  
* Create a _Get Player Camera Manager_ node. This gets a reference to the player camera so we can make it shake. From the return value create the node _StartCameraShake_ and connect its exec pin to the output pin of the top _Do Once_.  Repeat this for _StopCameraShape_ and connect it to the bottom _Do Once_.  Connect the _StartCameraShake_ return pin to the _StopCameraShake_ ShakeInstance input.  The former is creating the shake instance so the latter need to have the reference to shut it off. On the _StartCameraShake_ Shake Class parameter select WalkShake (the blueprint we previously created) as the option. On _StopCameraShake_ uncheck the Immediately box to prevent the camera from instantly snapping back into place.  

![HeadShake](https://user-images.githubusercontent.com/10659547/149233288-ce299ac0-7670-409f-bd27-8ae42bdbeffc.png)

## Adding Sound Effects

* Download the sounds and drag them into a new folder called _Sounds_.  

* Open _FootstepSound_ and check _Sound->Looping_ to ensure the walking sounds repeats as long as the character is walking. 

### Landing Sounds

* Open the _FirstPersonCharacter_ Event Graph.
  * Add a new event _EventOnLanded_.
  * Add a _Switch On Int_ node from the event exec output and add another pin.  Then drag out from Selection 0 and add a _RandomInteger_ with the Max set to 2.  We have two different landing sounds so this randomly picks which one plays. From each of the output pins add a _PlaySound2d_ node and set Sound to each of the landing sounds and set Volume Multiplier to 0.4.  For Pitch Multiplier drag out from one of the _PlaySound2d_ nodes and then add a _RandomFloatInRange_ node with a Min value of 0.7 and a Max value of 1.3.  Connect the Pitch Multiplier of the other _PlaySound2d_ to the return of the same random number generator.  This varies the volume of the landing randomly each time.  

![LandingSounds](https://user-images.githubusercontent.com/10659547/149236179-8a3bfefc-66fb-40ac-b702-c75dc93c4a69.png)

### Walking Sounds

* Open the _FirstPersonCharacter_ Viewport and add an Audio components which is FootstepSound by default. Move the audio object near the base of the capsule for the player's feet. On playing it is just continuously playing the sound.   
* The walking sound will be tied to the Camera Shake from before.
  * Selecting _Attenuation->Override Attenuation_ brings up two spheres with the inner sphere volume as the space where the full sound is heard and the outer sphere is the drop off region with any point outside it being unable to hear the sound.  
  * Under _Attenuation (Volume)_ you can adjust the spheres so make the _Inner Radius_ to just contain the camera and the _Falloff Distance_ to around 400.  Then set _Attenuation Function_ to Natural Sound.  
  * Under _Attenuation (Spatialization)_ set _Spatialization Method_ to Binaural.  
* Now open the Event Graph and go to the HeadShake graph.  
  * At the end of the graph create a _GetFootstepSound_ node (or drag in the object from the Components panel).
  * From the output create two _SetVolumeMultiplier_ nodes and connect the input exec pins of each to _Start Camera Shake_ and _Stop Camera Shake_ nodes.  For the former _SetVolumeMultiplier_ node set the New Volume Multiplier variable to 1 and for the other set it to 0.  When the camera shakes you hear the sound and when it stop so does the sound.  

![HeadShakeWithSound](https://user-images.githubusercontent.com/10659547/149245588-d5badabb-d6fc-4786-afbd-b87c96ae8891.png)

* The running sound will be a sped up version of the walking sound.  
  * Go to the Sprint graph and drag in a _FootstepSound_ component and from its return pin create two _SetPitchMultiplier_ nodes.  Connect the output exec pins of the existing _Set_ nodes to each. 
  * For the _SetPitchMultiplier_ node connect to the _Set_ for speeding up the movement set the New Pitch Multiplier to 1.3 and for the other set it to 1.0.  So when the character is running it sounds a little faster and higher and the other just returns it to normal. 

![SprintWithSound](https://user-images.githubusercontent.com/10659547/149246298-d332128e-afec-460e-91c0-be28ec58b190.png)
 