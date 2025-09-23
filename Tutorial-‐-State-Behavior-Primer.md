Once your entity's `StateMachine` has been setup, you use `StateBehavior`s to add functionality to it.

The hierarchy of `State`s chooses when functionality happens for the entity while StateBehaviors do that functionality.

2 Sample StateBehaviors and a SampleScene have been provided in the package to demonstrate the general workflow.

If you want to skip to an explanation for how StateBehaviors work, [skip below to the Analysis section.](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/Tutorial-%E2%80%90-State-Behavior-Primer#analysis)

## Step 1 - Open the Scene

<details> <summary> See Gif </summary>
<img src="https://github.com/user-attachments/assets/a4faf7d4-d66e-4139-a953-6c58d1409768" width="80%"/> 
</details>

Go to the Project window, go to `Packages/Hierarchical State Machine/Runtime/Samples`

Copy the SampleScene and paste it somewhere in the project under the `Assets` folder, then open the Sample Scene.

## Step 2 - Add Machine Behavior

<details> <summary> See Gif </summary>
<img src="https://github.com/user-attachments/assets/252b2428-e115-46f3-95a0-a525786c7518" width="80%"/> 
</details>

Notice how the object named GameObject has a StateMachine on it already.

Add the sample script `MachineRigidBody` to the StateMachine by pressing the inspector's `AddComponent` button and typing in the name.

This is a quite complex sample behavior that interacts with a Rigidbody to move the player. 

## Step 3 - Add State Behaviours

<details> <summary> See Gif </summary>
<img src="https://github.com/user-attachments/assets/a1df2449-4fe4-45db-b16c-92103d211219" width="80%"/> 
</details>

Now navigate to the child States of the StateMachine, *"Ground"* and *"Jump."*

On these individually, add the sample behaviours "`SampleGroundedMovement`" and "`SampleAirMovement`" respectively.

## Step 4 - Finish Setup

We will analyze what these behaviors do in a second, but to see them in action...

<details> <summary> See Gif </summary>
<img src="https://github.com/user-attachments/assets/940abcfc-3ad3-44cc-b67c-c9c90f568b1c" width="80%"/> 
</details>

* Select the *"Jump"* Object. *(should already be selected from last step)*
* Click and drag the *"Ground"* object into the *"Grounded State"* slot in the inspector to attach the grounded movement script as a reference.
* Set the *"Jump Power"* field to a desired value, 5 for example.
* Select the *"Ground"* Object.
* Click and drag the *"Jump"* object into the *"Jumping State"* slot in the inspector to attach the air movement script as a reference.
* Set the *"Move Speed"* field to a desired value, 3 for example.



_Now you can press play and try out your new player character!_

<img src="https://github.com/user-attachments/assets/582aa528-7737-4f3f-871d-1de110ed80a8" width="75%"/> 

# Analysis

Adding existing StateBehaviors is good. Useful info for gameplay designers and other non-programmers who may be working with StateMachines, but the functionality needs to be created by someone. For help with that, we're going to quickly analyze the 2 scripts added to the 2 States. 

The MachineRigidBody, to give a brief overview, is a complex class that interfaces with Unity's RigidBody component to move the Object in a highly controllable fashion.

[SampleGroundedMovement.cs](https://github.com/StarLightShadowsX/HierarchyStateMachine/blob/db616c0a38ce19d6c9ac1ddef3acdbbbd3870e89/Runtime/Samples/SampleGroundedMovement.cs)

All StateBehaviors are, more likely than not, going to require a using statement for SLS.StateMachineH, as included on line 1 of both files.

To make a newly created `MonoBehaviour` script into a `StateBehavior`, all that must be done is replace the former script name with the latter at the top of the script, (line 8), which dictates what class a class inherits from.

Once that's done you can override existing functions/methods to implement any functionality you'd need. Visual Studio's autocomplete can make this easy if you begin by typing "`override`". These methods include.

```Csharp
protected override void OnSetup()
protected override void OnAwake()
protected override void OnUpdate()
protected override void OnFixedUpdate()
protected override void OnEnter(State prev, bool isFinal)
protected override void OnExit(State next)
```

Both example scripts contain a serialized reference to the `MachineRigidBody` that is obtained in `OnSetup()`. While OnSetup() can happen during gameplay if the StateMachine was not built beforehand, ideally, this is a method that would occur in the editor.

The MachineRigidBody is obtained using the method `GetComponentFromMachine`, which works the same as `GetComponent` but targets the actual root object instead of the individual `State`. `TryGetComponentFromMachine` also exists and functions exactly like `TryGetComponent`

In `OnFixedUpdate` in `SampleGroundedMovement`, player input is taken in to influence the MachineRigidBody. Its `velocity` value is set directly to the value appropriate based on the player's input and the behavior's configured movement speed.  
A more complex movement system will likely require many more steps than this.

Since `FixedUpdate` doesn't happen every frame, `OnUpdate()` is included in SampleGroundedMovement to poll for the Spacebar being pressed. Multiple interesting things happen here when this is done.

* The player's `position` is logged.  
StateBehaviors have similar properties to MonoBehaviours for accessing the GameObject and Transform the script is attached to, but overridden to get them from the actual root object instead of the individual State. Here the `transform` property is used to access the player's current position.
* The *"Jumping"* state's `Jump()` method is run.  
This is another common practice in StateMachine use. While the `Enter()` method could be used to enter the *"Jumping"* state, often-times StateBehaviors will have custom logic, potentially including input parameters, that is meant to happen when a state is entered. 

Let's look at the other script.

[SampleAirMovement.cs](https://github.com/StarLightShadowsX/HierarchyStateMachine/blob/db616c0a38ce19d6c9ac1ddef3acdbbbd3870e89/Runtime/Samples/SampleAirMovement.cs)

On line 20 the method `Jump()` is defined. This function indeed starts by calling `Enter()`, on the State that this StateBehavior is attached too. Other logic for when the player first jump happens here as well, notably logic that uses parameters from this script, allowing all responsibility for jumping/upward movement to fall on this *"Jumping"* state.

At the end of this `Jump()` method, it subscribes one of the class's methods, `Land()`, to an event that is called whenever it lands on the ground. This is a pure-code way of ensuring that it is this StateBehavior's job to handle landing, transitioning back to the *"Ground"* State. 

*(Functionality like this is best done via the "Signal" system.)*

***

Now you have all you should need to use the Hierarchy State Machine to create active characters of multiple states!

Go on and create! Or keep reading to discover more!

[A more advanced and scalable editor-based system for sending messages to the current State exists in the "Signal" system.  
A tutorial for which can be found here.](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/Tutorial-%E2%80%90-Signals)

Additionally, read the [**API Index**](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-Index) for a list of pages focusing extensively on the useful scripts provided by this package.