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

### _If_ node fails to compile for branch inputs

I encountered this when trying to pass Material nodes as the _A < B_ or _A > B_ inputs of the _If_ node.  I do not know the cause and instead had to make multiple _If_ nodes to do the same value check for each parameter like _BaseColor_ and _Normals_.  