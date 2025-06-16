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

[Read the API page on `StateMachine`s for a guide to the custom Editor.](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-State-Machine)

Any further work is meant to be done using `StateBehavior`s.
To continue reading, see [the Tutorial on `StateBehavior`s.](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/Tutorial-%E2%80%90-State-Behavior-Primer)