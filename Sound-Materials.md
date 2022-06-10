[[Back|Unreal Topics]]

## Reference

* [UE4 Tutorial: Footstep Sounds on Different Materials](https://www.youtube.com/watch?v=LPtDqsMFFys)

## Setup

Create a level using the _Third Person Template_.  This does not require C++ for a new project. I am using UE5 and will make the appropriate updates.

### Sounds

You will need audio files for your footsteps.  They are fairly cheap on the Unreal marketplace. 

### Setup Base Surface Materials

For each different surface create a _Physical Material_ under _Physics_ (not _Materials_) and give it an appropriate name.    

#### Add Physical Surfaces

The project settings allows you to reserve a surface type for each physical material.

* Under _Project Settings->Engine->Physics->Physical Surfaces_:
  * For each _Physical Material_ pick an available _SurfaceType_ and enter a name similar to the matching  
  * I am using grass and gravel sounds so I used those names

#### Assigning Surface Types To Physical Materials

Open each physical material you created and under _Physical Properties->Surface Type_ menu select one you just set up in the above section. 

![Grass](https://user-images.githubusercontent.com/10659547/173097092-4a6aade1-bc3e-4f0d-855e-1b11e2cb0cf8.png) 

### Update Level

#### Add a Floor

In the level editor duplicate the floor and position it so the character can walk on the different materials that will be applied to them. I made a copy of the floor, butted it up to the original and removed the separating wall.

#### Edit and Apply Material

* Under _Content->StartContent->Materials_ drag the texture materials matching your desired sounds to each floor (you may want to duplicate them).  I picked _M_Ground_Grass_ and _M_Ground_Gravel_.

* Open each texture material for editing. 
  * In the details under _Physical Material->PhysMaterial_ select the _Physical Material_ matching it.  
  * In the video the author adds a UV material parameter which seems to be mainly for visual effect and thus optional. 

### Update Character

#### Add Animation Notifications

Animation notifications are like tags you can add to an animation's timeline and when you are reached they fire an event. When you create a new tag name Unreal will automatically generate a new blueprint event for it.  

* Open up the character run animation.
  * For Manny it is _Characters->Mannequins->Animation->Manny->MM_Run_Fwd_.  You will also have to do this for other animations like walk.
* Add Footstep Notifications
  * When you open the animation editor in UE5 you will see green _L_ and _R_ tags are already present on the timeline. These are apparently Sync Markers which are used differently. So I added a new track and then added a _Footstep_ notify for each. 
  * Add a new track.
    * Select the pulldown next to _Notifies_ and select _Add Notify Track_.  
  * Add notifications
    * At each location of the track you want to add a notification then right click and select _Add Notify->New Notify_ and give it a name. At this point I used _Footstep_.  You can use a different tag each time if you want to fire different events but I only want to track one event.  

![FootstepTrack](https://user-images.githubusercontent.com/10659547/173112243-045ebb3c-63fc-4860-8123-e7c9299d0f47.png)

### Edit Animation Blueprint

The general idea is on each foot step we will query the location of the character and check what material it is standing on.  Then the appropriate sound will fire.  Not that the _LineTraceByChannel_ node is used for these tasks.

* Open up the character's animation's blueprint.
  * For Manny it is _Characters->Mannequins->Animation->ABP_Manny_. 
* Open up the Event Graph and add a new event for footsteps. 
  * Add the event to the graph under _Add Anim Notify Event_.  For the notify _Footstep_ the event is _AnimNotify_Footstep_.  If you want to test if it is working then attach a _Print String_ node to it.
    * Add a _LineChannelByTrace_ node
      * Connect the exec pin from the event. 
      * _Start_ and _End_
        * _Start_ is from the character location
          * Add a _GetPlayerCharacter_ node attached to _GetActorLocation_ to get the current Unreal location. 
        * _End_ is from a point below the character location.
          * From _GetActorLocation_ output create _Subtract_ node and set the _Z_ value to something arbitrary (but positive) like 100.
    * The outputs are the boolean _Return Value_ which is true on a hit and the _Out Hit_ which is the hit object.
      *  Using a _Branch_ node on the _Return Value_ makes the event graph continue only on a hit.    
      * The _Out Hit_ is connected to two nodes:
        * _BreakHitResult_ supplies the hit location to spawn a sound.
        * _GetSurfaceType_ to _SwitchOnEPhysicalSurface_ selects which physical material was hit. 
        *  Using these pieces of information it determines which sound should play and where to play it.
    * Using _FlipFlop_ nodes allows a couple of sound files to swap for each surface type.          
![StepSoundGraph](https://user-images.githubusercontent.com/10659547/173128979-36b2353e-16e5-4407-8a68-b9ac23cf85da.png)