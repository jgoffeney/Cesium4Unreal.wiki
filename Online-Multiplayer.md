[[Back|Unreal Topics]]

## Description

Notes on how to implement online multiplayer.

## References

* [Ryan Laley Online Multiplayer Playlist](https://www.youtube.com/playlist?list=PL4G2bSPE_8umObhv-XMFueHzJWVEV3Ono)

## Replication

### Terminology

* _Replication_: sending one players actions and events to the others 
* _Dedicated Server_: an application instance that solely acts as a host. 
* _Listener Server_: an application instance that acts as both a server host and a player client

### Initial Example

* Create a new project with the _Third Person_ template.
* By default it has a player start so to test the multiplayer add another _PlayerStart_ actor and call it _NetworkPlayerStart_.
* To do network testing within the editor go to the play option (for UE5 the 3 vertical dots next to the play controls for the viewport).
  * Increase the _Number Of Players_ to 2.
  * Under _Net Mode_ set it to _Play As Listen Server_.
  * Then select _new Editor Window (PIE)_ which will immediately launch a new window for the second player view.  


![SetEditorPlayers](https://user-images.githubusercontent.com/10659547/163678120-2cadaef4-ce6a-44ff-b437-88e251650c44.png)