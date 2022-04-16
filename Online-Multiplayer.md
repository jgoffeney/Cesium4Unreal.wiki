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
  * Then select _new Editor Window (PIE)_ which will immediately launch new windows for each player view.  

![SetEditorPlayers](https://user-images.githubusercontent.com/10659547/163678120-2cadaef4-ce6a-44ff-b437-88e251650c44.png)

### Player Replication

Within the _ThirdPartyCharacter_ is a _Replication_ section with all the parameters for replicating player movement between clients. 

![ThirdPartyReplication](https://user-images.githubusercontent.com/10659547/163678655-2bdace3e-6d2b-4784-b12d-f2a8bfc0f6e4.png)

A few parameters (UE5) that by default are set:

* _Replicate Movement_: check to replicate movement across clients via a multicast.
* _Net Load on Client_: the actor is loaded on the clients during map loading.
* _Replicates_:  the master checkbox to enable/disable replication for the _ThirdParryCharacter_.

#### Events

Games are event driven where an event is a cause which runs a function for the effect. Below is a sample event added to _ThirdPartyCharacter_ that causes the player to run while the left shift key is depressed. 

![RunEvent](https://user-images.githubusercontent.com/10659547/163682681-a498bfc0-2a86-4b79-9e36-6e59999886f8.png) 

When playing from the host instance both players will see the server player speed up and slow down.  But when playing as the client player the run event is not fired on the server.  But on the client the movement stutters because the client is running but the server is forcing its location in the non-running state.    

The problem is input events (like key presses) are local events and do not replicate. But custom events have a replication property so can just create custom events that do the same thing as the input event but have the key press event then fire the custom events with replication (_Run on Server_) enabled.

![CustomEvents](https://user-images.githubusercontent.com/10659547/163683316-47d61cd1-1aab-4e6d-8130-a1180df7c89f.png) 

However it is now possible that the client will still stutter because the events are being executed on the server and then pushed back to the client.  By  having both the original and custom graphs the events will fire on both server and clients.      

![CustomEvents2](https://user-images.githubusercontent.com/10659547/163683831-88adc21f-b967-4297-b6ae-1ab1c0cd1e32.png)

## Relevancy

Relevancy is the measure of important to optimize network traffic.  Not every client needs to be aware of every operation in the game.  

There are three built in levels of relevancy under the _Replication_ section:

* Always Relevant : the server will replicate the actor for all the clients
  * Important for things that globally affect a game, such as, the position of a ball in a sports game.
* Only Relevant to Owner : 
  * Only the owner of the event gets the update.  In the video example only the client that opens the door (client 1) with this setting will see the door open.  
  * But if client 2 opens the door, the door itself will be unloaded from client 1 as it loses ownership (but the server still has the door and prevents client 1 from moving through the apparently empty space).    
* Net Use Owner Relevancy : only players within a given distance need to get the update so in the door example all clients near the door will get the replication of the door.
  * Net Cull Distance : the distance setting for the radius of relevancy

