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

Animation notifications are 

* Open up the character run animation.
  * For Manny it is _Characters->Mannequins->Animation->Manny->MM_Run_Fwd_. 
* Add Footsteps
  * In the video using UE4 footstep notifications are added manually but in UE5 they are already present as indicated by the green tabs so nothing to do.

![FootstepTrack](https://user-images.githubusercontent.com/10659547/173099853-d15c3a51-22e4-49a8-979a-c9b939c19996.png)

### Edit Animation Blueprint

* Open up the character's animation's blueprint.
  * For Manny it is _Characters->Mannequins->Animation->ABP_Manny_. 
* Open up the Event Graph and add a new event for footsteps.
  * **Note**: in UE4 there is a single built in event  _AnimNotify_Footstep_ but UE5 has four events which are split by each foot and  
  * For UE5 add the event to the graph under _Add Anim Notify Event_  