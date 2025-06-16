# `State`

A state within a Hierarchical `StateMachine`.  
This class provides functionality for managing state behaviors, relations within a `StateMachine` Tree, and action callbacks.  
The `StateMachine` inherits from this class, allowing it to function as a root state with additional capabilities.  
Use `StateBehavior` for adding functionality.  

Inherits from : `MonoBehaviour`

<details> <summary>  

## Editor Guide

</summary>

![image](https://github.com/user-attachments/assets/322051d8-ece0-42ca-a3a7-0672a8f5746f)

1. Script Icon. Click to access the Script file of this `StateMachine` / `State`.
2. Machine Icon. Click to jump to the `StateMachine` this `State` is found under.
3. Unbuilt Warning. A warning that appears when the `StateMachine`'s State Tree hasn't been built.
4. Number of child `State`s under this `StateMachine` / `State`.
5. Number of `StateBehavior`s attached to this `StateMachine` / `State`.
6. "Add Child State" button.
7. A section that appears when in play mode.  
  7a. The Status of this `StateMachine` / `State`.  
  7b. The currently active child `State` if there exists one.

</details>

## Properties

```Csharp
bool Active { public get; internal set; }
```
Indicates whether this `State` is currently active.  

---
```Csharp
string name { public get; }
```
The name of this `State` or `StateMachine`, derived from the GameObject name.  

---
```Csharp
StateType Type { public get; }
```
The type of this `State`, either Group or End.  

---
```Csharp
int Layer { public get; internal set; }
```
The number of layers down this `State` is within the hierarchy.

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
## Methods

```Csharp
public void Enter()
```
Tells the `StateMachine` to begin Transitioning from its current `State` to this `State`.

---
```Csharp
public State AddChildNode()
```
Adds a child `State` below this `State` / `StateMachine`
* **Returns** `State` : The newly created child state.

---
```Csharp
public void Setup(StateMachine, State, int, [bool])
```
Sets up the `State`, its serialized connections, and its `StateBehavior`s

Parameters:
* `StateMachine` *machine* : The `StateMachine` that owns this `StateMachine` Tree
* `State` *parent* : The parent `State`
* `int` *layer* : The layer this `State` will find itself.
* `bool` *makeDirty* = false : Whether to make the object dirty in the Editor.