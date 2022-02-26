[[Back|Unreal Topics]]

## C++

### FindComponent

If you are trying to find a child component of an object it cannot be done within the object's constructor.  Instead put it in _BeginPlay()_ or _PostInitializeComponents()_.