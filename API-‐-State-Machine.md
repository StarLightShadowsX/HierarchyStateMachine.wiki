# `StateMachine`  

The root of the Hierarchical <see cref="StateMachine"/>.  
This class inherits from `State` to manage `StateBehavior` and relationships, with additional functionality to manage currently active `State`s and enact active functionality.  
Can be inherited from to cache integral components for large systems.
Use `StateBehavior` for adding additional functionality.  

Inherits from : [`State`](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-State)

<details> <summary>  

## Editor Guide

</summary>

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



## Properties
```Csharp
bool StatesSetup { public get; internal set; }
```
A serialized marker of whether the `StateMachine`'s Tree has been built.  

---
```Csharp
Transform StateHolder { public get; internal set; }
```
The empty `Transform` that holds the child `State`s.  

---
```Csharp
bool Active { public get; }
```
Indicates whether this `StateMachine` is active. Derived from `Behaviour.enabled`.  

---
```Csharp
State CurrentState { public get; internal set; }
```
The currently active end-`State` within this `StateMachine`.  

---
```Csharp
System.Action waitforMachineInit { public get; public set; }
```
A subscribable `System.Action` invoked when the `StateMachine`'s initialization is complete.  

---
```Csharp
StateType Type { public get; }
```
The type of this `State`, which is `StateType.Machine`.  

---
```Csharp
int Layer { public get; internal set; }
```
The layer index of this `StateMachine`, which should always be -1.

---


<details>
<summary> 

## Inherited Properties

</summary>

```Csharp
string name { public get; }
```
The name of this `State` or `StateMachine`, derived from the GameObject name.  

---
```Csharp
List<State> Children { public get; internal set; }
```
The child `States` of this `State`, if any exist.  

---
```Csharp
int ChildCount { public get; internal set; }
```
The number of child `State`s.

---
```Csharp
virtual bool HasChildren { public get;}
```
Whether this `State` or `StateMachine` has child `State`s.

---
```Csharp
State CurrentChild { public get; internal set; }
```
The currently active child `State`, if any exists.

---
```Csharp
StateMachine Machine { public get; internal set; }
```
The `StateMachine` that owns this `State`.

---
```Csharp
State Parent { public get; internal set; }
```
The parent `State` of this `State`. (Will be the `StateMachine` if highest layer.)

---
```Csharp
StateBehavior[] Behaviors { public get; internal set; }
```
The `StateBehavior`s associated with this `State`.

----

</details>

## Methods  
```Csharp  
void Setup(StateMachine machine, State parent, int layer, bool makeDirty = false)  
```  
Sets up the state machine and its child states.  

Parameters:  

* `StateMachine` *machine* : The owning StateMachine.  
* `State` *parent* : The parent State.  
* `int` *layer* : The layer index of this State.  
* `bool` *makeDirty* : Whether to mark the state machine as dirty in the editor.  

---  
```Csharp  
void Build()  
```  
Builds the state machine by setting up its states.  

---  

```Csharp  
void MarkDirty()  
```  
Marks the state machine as dirty, requiring a rebuild.  

---  

```Csharp  
protected virtual void PreSetup()  
```  
Pre-setup logic for the state machine. Override to add custom behavior.  

---  

```Csharp  
protected virtual void OnAwake()  
```  
Logic executed during the Awake phase. Override to add custom behavior.  

---  
```Csharp  
bool SendSignal(Signal signal)
```  
Sends a `Signal` through the `SignalManager` if it exists. 

Parameters:  

* `Signal` *signal* : The input signal. Accepts just a string.
---  