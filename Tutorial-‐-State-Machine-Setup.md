The Hierarchy State Machine, (or HSM for short,) centers around two scripts and an abstract script type. (Click to access the entry in the Class Guide / Usage API)

* [`StateMachine`](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-State-Machine)  
A script attached to the root of an entity that manages the entity's current `State` among a tree built using a hierarchy of child `GameObject`s, calling functionality callbacks on the currently active `State` and its `StateBehaviors`

* [`State`](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-State)  
A script attached to the child `GameObject`s of a `StateMachine`. The currently selected active `State` in a `StateMachine` will receive callbacks from the `StateMachine` and pass them along to any `StateBehavior`s attached to the object. Can hold child `State`s.

* [`StateBehavior`](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-StateBehavior)  
A script attached alongside a State or StateMachine to enact functionality when that `StateMachine` / `State` is active.


## Step 1 : Add a `StateMachine`.

Select an entity object in the scene, click the "Add Component" button in the inspector, search "State Machine," click the option with a blue rectangular icon.
  
<img src="https://github.com/user-attachments/assets/ea874d6f-4664-4041-beb6-64340469a684" width="5%"/>  
<details> <summary> Click for Gif </summary>
<img src="https://github.com/user-attachments/assets/e73c8e60-d7aa-4a37-b7e0-8b98e801f73b" width="90%"/>
</details>

Do note that when a `StateMachine` is added to an object, (when `Reset()` is run), an empty "States" child is added to the object to allow the Machine's `State`s to be hidden when not being interacted with. 

## Step 2 : Add a `State`.

It is not recommended that you add new States manually. Rather, a handy editor for both `StateMachine`s and `State`s are provided which among many things includes a blue "+" button ![image](https://github.com/user-attachments/assets/bddf0929-00e4-43d6-8ec9-50a60fae27b9) with which you can add a new child State to whichever `StateMachine` or `State` you have selected.

Upon creating the `State` it will be automatically registered as a child of the `State` or `StateMachine` selected, and the editor will automatically prompt a name for the `State`.

<details> <summary> Click for Gif </summary>
<img src="https://github.com/user-attachments/assets/6910f321-3014-4093-83d6-459bb1f59c20" width="90%"/>
</details>



<details> <summary>  

## Note 1 - State Editor Key

</summary>

This Key is the same for `State`s except where specified.

![image](https://github.com/user-attachments/assets/d647231e-ceea-48f3-b39c-f291b08662fb)

1. Script Icon. Click to access the Script file of this `StateMachine` / `State`.
2. Machine Icon. Click to jump to the `StateMachine` this `State` is found under.
3. Unbuilt Warning. A warning that appears when the `StateMachine`'s State Tree hasn't been built.
4. Number of child `State`s under this `StateMachine` / `State`.
5. Number of `StateBehavior`s attached to this `StateMachine` / `State`.
6. "Add Child State" button.
7. (Exclusive to `StateMachine`) "Build Tree" button. Shows whether the Tree of child `State`s has been built for this `StateMachine`. Press to build said Tree. Note that the StateMachine cannot detect when a State has been deleted or moved nor when a new StateBehavior or other script has been added to a State. It is always better to err on the side of caution and hit rebuild whenever finishing up changes.
8. A section that appears when in play mode.  
  8a. The Status of this `StateMachine` / `State`.  
  8b. The currently active child `State` if there exists one.  
  8c. (Exclusive to `StateMachine`) An arrow denoting, by its length, how many layers of `State`s are active, counting the first layer and the end of the Tree.  
  8d. (Exclusive to `StateMachine`) The currently active `State` of this `StateMachine` all the way down the Tree.  


</details>

Any further work is meant to be done using `StateBehavior`s.
To continue reading, see [the Tutorial on `StateBehavior`s.] (ADDLINK)