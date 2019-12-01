[Page1: General description. Installation. Use.](https://github.com/filln/UE4-TargetSelectionPlugin/wiki/Page1:-General-description.-Installation.-Use.)
# Description of methods and variables
## Methods.

All methods check input data for validity, input arrays for filling. The contents of the array are also checked for validity.

* **WatchActors**

![watch_actors](https://user-images.githubusercontent.com/40821615/69904408-2f327400-13b7-11ea-86ae-485584da70b1.jpg)

Watching the new actors. Must be triggered by pressing the observation key.

ClassesFilter - An array of references to the actor classes to be observed.

ClassesFilterException - An array of references to the classes to be excluded from observation.

InterfaceFilter - Link to the interface class that inherits the actors to be observed.

IputKey - Key pressed when enabling observation. Allows you to set up monitoring of different actors by pressing different keys.

***

* **WatchActors_OneFilter_Interface**

![watch_actors_interface](https://user-images.githubusercontent.com/40821615/69904410-2f327400-13b7-11ea-8a33-05cbe28e98ba.jpg)

Watching the new actors. Version with one filter by interface.

Must be triggered by pressing the observation key.

InterfaceFilter - Reference to the interface class that inherits the actors to be observed.

IputKey - Key pressed when switching on the observation. Allows you to set up observation of different actors by pressing different keys.

***

* **WatchActors_CustomArray**

![watch_actors_custom](https://user-images.githubusercontent.com/40821615/69904409-2f327400-13b7-11ea-964e-6121a5a8bd49.jpg)

Watching the new actors. Version with outside array. The component works with a copy of the input array.

CustomArray is an outside array. The array is checked for filling. Array actors are checked for validity.

IputKey - Key that is pressed when observation is enabled. Allows you to set up observation of different actors by pressing different keys.

***

* **OffWatchingActors**

![off_watching](https://user-images.githubusercontent.com/40821615/69904404-2e99dd80-13b7-11ea-9c11-abd2cea889b7.jpg)

Turn off the observation. Must be triggered by pressing the disable observation key.

***

* **RemoveAndSwitchActors**

![remove_and_switch](https://user-images.githubusercontent.com/40821615/69904405-2e99dd80-13b7-11ea-9d2b-8e6e277b72cf.jpg)

Remove the observed actor from the array and switch to the next one. Must be triggered when the observed actor leaves the component collision.

RemovingActor - The actor that left the collision and will be removed.

***

* **AddActor**

![add_actor](https://user-images.githubusercontent.com/40821615/69904394-2cd01a00-13b7-11ea-856d-a825ca753e5e.jpg)

Add an actor to the array. Must be triggered when an actor enters a component collision.
When using manually and without collision, make sure to set **bIsCheckAddingActorsForDuplicates** = true. Keep in mind that when adding an actor, the method uses the filter specified the last time you turned on the observation. The method does not work if observation is disabled.

NewActor - Actor that came into collision.

***

* **SetObservedActorByPointer**

![set_by_pointer](https://user-images.githubusercontent.com/40821615/69904407-2e99dd80-13b7-11ea-98fc-cff24b66e865.jpg)

Specify the observed actor by the pointer. The actor must be in the ObservedActorsArr array. If it is not there, add it first using the AddActor method.

NewObservedActor - The actor to be observed. It is checked by the method for validity and presence in the array.

***

* **SetObservedActorByIndex**

![set_by_index](https://user-images.githubusercontent.com/40821615/69904406-2e99dd80-13b7-11ea-973c-9fe2e33ade14.jpg)

Set the observed actor by the index in the ObservedActorsArr array.

IndexOfNewObservedActor - index of the actor, which will be observed. It is checked by the method for validity.

***

* **OnStateOfTargetSelection**

![dispatcher_on_state](https://user-images.githubusercontent.com/40821615/69904396-2cd01a00-13b7-11ea-9252-46957892d503.jpg)

A dispatcher that is called up when you enable or disable observation. 

IsEnableTargetSelection - Returns the observation state: True - Enabled, False - Disabled.

***

* **OnSwitchActor**

![dispatcher_on_switch](https://user-images.githubusercontent.com/40821615/69904397-2d68b080-13b7-11ea-97d6-0303c44f37cc.jpg)

A dispatcher called when switching to another observed actor.

ObservedActorNow - The actor that started to be observed.

***

* **IsObserved**

![event_is_observed](https://user-images.githubusercontent.com/40821615/69904692-7d954200-13ba-11ea-9bbd-bb7d775ae62c.jpg)

Interface method **TargetSelectionInterface**. Must be called from the actor when it is observed.

***

* **IsNotObserved**

![event_isnot_observed](https://user-images.githubusercontent.com/40821615/69904693-7e2dd880-13ba-11ea-93ee-2f04effb382e.jpg)

Interface method **TargetSelectionInterface**. Must be called from the actor when it is no longer observed.

***

### Getters.

* **GetObservedActor**

![get_observed_actor](https://user-images.githubusercontent.com/40821615/69904402-2e014700-13b7-11ea-9c5c-ea4a00a858df.jpg)

Get a pointer to the observed actor.

***

* **GetObservedActorsArr**

![get_observed_actors_arr](https://user-images.githubusercontent.com/40821615/69904403-2e014700-13b7-11ea-8dc9-3a78e17fde16.jpg)

Get an array of actors to observe.

***

* **GetTargetSelectionCollision**

![get_collision](https://user-images.githubusercontent.com/40821615/69904398-2d68b080-13b7-11ea-8a71-38f1070a7225.jpg)

Get a pointer to the collision.

***

* **GetIndexOfCurrentObservedActor**

![get_index](https://user-images.githubusercontent.com/40821615/69904399-2d68b080-13b7-11ea-98fe-b35924469ae2.jpg)

Get the index of the observed actor in the array.

***

* **GetIsWatchingNow**

![get_is_watching](https://user-images.githubusercontent.com/40821615/69904401-2e014700-13b7-11ea-91ba-9d7922b4d5c7.jpg)

Get the current state - is it being observed now?

![get_is_custom](https://user-images.githubusercontent.com/40821615/69904400-2e014700-13b7-11ea-9277-41ba91e3aeee.jpg)

* **GetIsCustomArray**

Get current state - is an outside array used?

***

# Variables

Variables located on the Details panel of the TargetSelectionComponent component. They can be used to configure the operation of the component before or during the game. The TargetSelectionCollision collision parameters are also set up. For example, the sphere radius and collision channels. 
Quick sorting is used for sorting.

![variables](https://user-images.githubusercontent.com/40821615/69904783-dfa27700-13bb-11ea-9d38-d2677e0c5947.jpg)

* **bool IsSortArrayOfActors_WhenBegin**

Do you want to sort the array of actors when you enable observation?
***

* **bool IsSortArrayOfActors_WhenSwitch**

Do you want to sort the array of actors each time they are switched?
***

* **bool IsSortArrayOfActors_WhenRemove**

Do you want to sort the actor array when you remove an actor from the array?
***

* **bool IsSortArrayOfActors_WhenAddNew**

Sort the actor array when adding an actor to the array?
***

* **bool IsSwitchToFirstActor_WhenRemoveObservedActor**

Do we switch to the first actor in the array if the currently observed actor has been removed? By default, True. If False, the component will switch to the previous actor.
***

* **bool IsDebugMode**

Do you want to activate the debug mode? In the debug mode, the Output Log displays the observation event messages.
***

* **bool IsShowCollision**

Do you want to show a collision in the game? Needed for debugging.
***

* **bool IsCheckAddingActorsForDuplicates**

Does the actor being added check for its presence in the ObservedActorsArr array? By default, False. You may not check if AddActor and RemoveAndSwitchActor methods work together with the collision. Since an actor cannot enter the collision more than once. If this is still possible, or you add actors manually, set True and then the check will be performed in the AddActor method.


