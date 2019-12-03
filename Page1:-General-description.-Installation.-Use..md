## General description.
The plugin is intended for switching between the specified actors in the game.
Inside the plugin there is an interface TargetSelectionInterface and actor component TargetSelectionComponent. The component has a spherical collision and dispatchers.
The first time you click on a given key, the actors that are in collision are added to the component array, the interface method for the first actor (observed), the monitoring start dispatcher and the switching manager for the current actor are called up. Actors in the array are sorted by qsort in order of distance from the component owner.

 Subsequent clicks on this key call the interface method for the previous actor (not observed), for the current actor (observed) and the switching dispatcher for the current actor. And so on the cycle.

You can also set other keys to switch between other actors by changing the parameters of the observation method.

Another key is set to disable observation, then the corresponding methods and dispatchers are called up.
Observation is also disabled if all observed actors are out of collision.

## Installation.
When installing from Marketplace, select the Unreal Engine version.

If installing manually, go to [Releases](https://github.com/filln/UE4-TargetSelectionPlugin/releases), download the archive for your version of UE. Place the archive contents in the **YourProject/Plugins** folder. If the **Plugins** folder is missing, create it. Start the editor. 

Open your Character or Pawn, add "**Target Selection**" from the " **Add Component**" menu:

![Add_Component]( https://user-images.githubusercontent.com/40821615/69597445-1290e780-1017-11ea-85ba-f5e7a8b0b012.jpg)

**Target Selection** can be added and used in any actor from which you can call component methods. This depends on your imagination. 

## Usage.
See the finished project (50 Mb), where you can see and try this plugin:

[UE422_TargetSelectionPluginProjectExample.zip](https://github.com/filln/UE4-TargetSelectionPlugin/releases/download/v1.0.1/UE422_TargetSelectionPluginProjectExample.zip)

After adding a component it is necessary to specify the input keys to enable and disable the observation mode. The key to enable the observation mode can start 3 methods:
* **WatchActors**
* **WatchActors_OneFilter_Interface**
* **WatchActors_CustomArray**

You can set as many keys as you like to enable observation modes. Observation modes will differ in the input data of these three methods. When the next mode is switched on, the previous mode is switched off and all data about it is erased.
The key to disable monitoring starts the method:
* **OffWatchingActors**

![Key_input_methods](https://user-images.githubusercontent.com/40821615/69810312-a374e800-11fc-11ea-9fe0-69fb64893dd9.jpg)

If you want the observation mode to respond to the collision (add or remove actors from the observation), set  
methods to respond to the collision: 
* **AddActor**
* **RemoveAndSwitchActors**

These methods can be used outside the collision reaction, as usual nodes.

![Assign_overlap](https://user-images.githubusercontent.com/40821615/69811700-b3da9200-11ff-11ea-97ec-3364d9cf8d89.jpg)

![Collision_methods](https://user-images.githubusercontent.com/40821615/69903041-8cbdc500-13a5-11ea-8c71-43cca80ef122.jpg)

If you want to set the response to switching on, switching off the monitoring mode or switching to another actor, have the dispatchers do it:
* **OnStateOfTargetSelection**
* **OnSwitchActor**

![Assign_dispatchers_of_component](https://user-images.githubusercontent.com/40821615/69824466-e5ae2180-121c-11ea-8ccb-67b11e2467b6.jpg)

For example, you can set the response of your **Animation Blueprint** (switching animation) to enable or disable the mode.
To switch between actors, you can set the response of some actor manager. Or turn the character towards the actor you are watching.

The plugin has an interface **TargetSelectionInterface** , which can be implemented in the observed actors. The interface can be used as a filter in the **WatchActors** and **WatchActors_OneFilter_Interface** methods. You can define the interface methods that will be executed when you enable or disable the monitoring of your actor with the interface:
* **IsObserved**
* **IsNotObserved**

![Add_interface](https://user-images.githubusercontent.com/40821615/69815521-88f43c00-1207-11ea-850b-df6c983d9845.jpg)
![Add_interfaces_events](https://user-images.githubusercontent.com/40821615/69815803-26e80680-1208-11ea-8160-674490d0e408.jpg)

The plugin allows you to manually set the observed actor by methods:
* **SetObservedActorByPointer**
* **SetObserverActorByIndex**

When added using the **SetObservedActorByPointer** method the actor must be in the **ObservedActorsArr** array. If it is not there, add it using **AddActor**.

Information about the observation can be obtained using the getters:
* **GetObservedActor**
* **GetIsWatchingNow**
* **GetIsCustomArray**
* **GetObservedActorsArr**
* **GetTargetSelectionCollision**
* **GetIndexOfCurrentObservedActor**

[Page2: Description of methods and variables.](https://github.com/filln/UE4-TargetSelectionPlugin/wiki/Page2:-Description-of-methods-and-variables.)