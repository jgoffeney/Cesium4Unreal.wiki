[[Back|Vehicles]]


## Description

Notes from the YouTube video from LeafBranchGames.  It takes a military vehicle by _Vigilante_, converts it to UE5 and makes it player drivable.  

## References

* [Setup drivable vigilante chaos vehicle - Tutorial Unreal Engine 5](https://www.youtube.com/watch?v=tR3sSMD-D0E)

## Notes

### Importing Vigilante Vehicles to UE5_

_Vigilante_ has a series of detailed military vehicles in the Unreal Marketplace which support UE 4.26-4.27. The first step is to add the vehicle to a supported UE4 project (using the ThirdParty template will automatically provide movement controls the project _Input_ settings).  The just launch UE5 and select the UE4 project you created.  Open it as a copy when prompted and the content will be converted to UE5.

This may not be necessary as you can import UE4 assets directly into UE5 if you disable the version checking.  But I have not confirmed this.

### Setting Up the Chaos Vehicle

* Enable the _ChaosVehiclesPlugin_ which handle vehicle integration with the Chaos Physics system.
* Create a new Blueprint based on class WheeledVehiclePawn to represent the vehicle.
  * The original vehicle Blueprint does not inherit from _Pawn_ so the player can not possess it.  It also contains extra elements that would have to be updated.
* Open the Blueprint
  * Add the Skeletal Mesh
    * Select the _Mesh_ component and then under _Mesh->Skeletal Mesh_ select the existing _Skeletal Mesh_ for the Vigilante vehicle. 
  * Add the Throttle and Steering
    * Open the _event Graph_ and drag the _Vehicle Movement Component_ onto it.
    * From the node's output drag and add _Set Throttle Input_ and _Set Steering Input_ nodes in parallel. 
    * Add an _InputAxis MoveForward_ event and wire it to the _Set Throttle Input_ execution pin and _Throttle_ input.
    * Add an _InputAxis MoveRight_ event and wire it to the _Set Steering Input_ execution pin and _Steering_ input.

