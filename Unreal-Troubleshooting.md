[[Back|Unreal Topics]]

## C++

### FindComponent

If you are trying to find a child component of an object it cannot be done within the object's constructor.  Instead put it in _BeginPlay()_ or _PostInitializeComponents()_.

## Materials

### [SM5] Errror x4510: maximum ps_5_0 sampler register index (16) exceeded

This is a legacy error for the max number of texture samplers allowed which is actually 14 due to 2 being used by default.  The solution: 

* Select each texture sampler node.
* Under _Material Expression Texture Sample->Sampler Source_ change from _From texture asset_ to one of the shared options.  
* Repeat for to free up as many as you need. 