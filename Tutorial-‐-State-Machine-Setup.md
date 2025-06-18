The Hierarchy State Machine, (or HSM for short,) centers around two scripts and an abstract script type. (Click to access the entry in the Class Guide / Usage API)

* [`StateMachine`](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-State-Machine)  
A script attached to the root of an entity that manages the entity's current State among a tree built using a hierarchy of child GameObjects, calling functionality callbacks on the currently active State and its StateBehaviors

* [`State`](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-State)  
A script attached to the child GameObjects of a StateMachine. Can hold child States. The currently selected active State in a StateMachine, (and its parent States in the hierarchy,) will receive callbacks from the StateMachine and pass them along to any StateBehaviors attached to the object. 

* [`StateBehavior`](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-StateBehavior)  
A script attached alongside a State or StateMachine to enact functionality when that StateMachine / State is active.


## Step 1 : Add a `StateMachine`.

<details> <summary> Click for Gif </summary>
<img src="https://github.com/user-attachments/assets/e73c8e60-d7aa-4a37-b7e0-8b98e801f73b" width="90%"/>
</details>

Select an entity object in the scene, click the "Add Component" button in the inspector, search "State Machine," click the option with a blue rectangular icon. **(Unity's built in Visual Scripting State Machine will appear first, do not click on it. Click on the item with the icon below.)**

<img src="https://github.com/user-attachments/assets/ea874d6f-4664-4041-beb6-64340469a684" width="5%"/>  

Do note that when a StateMachine is added to an object, (when `Reset()` is run), an empty "*States*" child is added to the object to allow the Machine's States to be hidden when not being interacted with. 

## Step 2 : Add a `State`.

<details> <summary> Click for Gif </summary>
<img src="https://github.com/user-attachments/assets/6910f321-3014-4093-83d6-459bb1f59c20" width="90%"/>
</details>

It is not recommended that you add new States manually. Rather, a handy editor for both StateMachines and States are provided which among many things includes a blue "+" button ![image](https://github.com/user-attachments/assets/bddf0929-00e4-43d6-8ec9-50a60fae27b9) with which you can add a new child State to whichever StateMachine or State you have selected.

Upon creating the State it will be automatically registered as a child of the State or StateMachine selected, and the editor will automatically prompt a name for the State.

[Read the API page on `StateMachine`s for a guide to the custom Editor.](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-State-Machine)

## Note - Hierarchy behaviour

A StateMachine and a State can both hold States below them on the hierarchy. 3 types of States are denoted by the `StateType` enum for a State's role in the hierarchy.

* `Machine` : The StateMachine in charge of everything
* `Group` : A State that holds child States.
* `End` : A State that has no children.

States with children cannot be active on their own, forcing one of their children, either chosen or defaulting to the first, to be active. On top of tracking the currently selected child, (as inherited from State,) a StateMachine tracks the active `End` State selected furthest down the tree.

When an `End` State is active, [all relevant functionality callbacks](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/Tutorial-%E2%80%90-State-Behavior-Primer#analysis) are called for StateBehaviors on that State, as well as all of the Group States above it. They are called in order from highest to lowest, root to branch.

<details> <summary> Diagram </summary>
<img src="https://github.com/user-attachments/assets/1bb905ab-9489-4958-ab80-af946084a3c5" width="60%"/>
</details>

(StateMachines can also have StateBehaviors, their callbacks are called at the beginning of each event phase constantly. )

## Note - Transition behaviour

Any State can have the `Enter()` method called on them to tell the StateMachine to begin a transition to it.  
`OnExit` callbacks will be called from the starting State up the tree until reaching a State which contains the target below it on the hierarchy, before then calling `OnEnter` callbacks on all the previously-inactive States down the hierarchy until reaching the target. 

If the target is a `Group` State, with any children, it will automatically continue the process selecting the first child until it finds an `End` State with no children.

<details> <summary> Order Diagram </summary>
<img src="https://github.com/user-attachments/assets/231cc58b-9a84-4304-8759-f9c728a18264" width="60%"/>
</details>

## Note - Tree building

In order for a StateMachine to function, all the connections between it and its child states have to be established. 

Some actions, like the creation of a State, will automatically set up **some** of these connections, but if a StateMachine is not labeled as "built", a process will run when the StateMachine is loaded to automatically build it, running through every State and setting up the connections. 

This is a costly operation to occur during gameplay, especially if many StateMachines, attached to numerous entities, are present. Therefore, it is possible and encouraged to build the tree in the editor.

This is done via a large button provided on the StateMachine's custom inspector, which displays via its text and color whether the tree is built or not.

Keep in mind that many operations, such as moving States, removing States, or removing StateBehaviors, will not update those existing connections nor notify the StateMachine that its tree is invalid. This means that it's always best practice to rebuild the tree after particularly large changes.

Improvements are planned to make this more user-friendly.


## Further Reading

Any further work is meant to be done using StateBehaviors.
To continue reading, see [the Tutorial on StateBehaviors.](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/Tutorial-%E2%80%90-State-Behavior-Primer)