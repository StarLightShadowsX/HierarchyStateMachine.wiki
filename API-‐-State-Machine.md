Inherits from : `State`

## Properties

```Csharp
bool Active { public get; }
```
Whether this State is active.

---
```Csharp
string name { public get; }
```
The name of this `State` or `StateMachine`. Gotten from the gameObject.

---
```Csharp
StateType Type { public get; } => StateType.Machine
```
The type of `State` this is, either Machine, Group, or End. in this case, Machine.

---
```Csharp
int Layer { public get; internal set; }
```
The number of layers down this `State` is.

---
```Csharp
List<State> Children { public get; internal set; }
```
The list of child `State`s.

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
The `StateMachine` owning this `State.`

---
```Csharp
StateBehavior[] Behaviors { public get; internal set; }
```
The `StateBehavior`s attached to this `State` / `StateMachine`.

----
```Csharp
bool StatesSetup { public get; internal set; }
```
A serialized marker of whether the `StateMachine`'s Tree has been built.

----
```Csharp
Transform StateHolder { public get; internal set; }
```
The empty Transform for holding all the `State`s.

---

```Csharp
State CurrentState { public get; internal set; }
```
The currently active end-`State`.

---
```Csharp
public System.Action waitforMachineInit;
```
A subscriabable event that runs when the Machine has finished initializing during gameplay.

---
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

---
```Csharp
public void Setup(StateMachine, State, int, bool = false)
```
Sets up the `State`, its serialized connections, and its `StateBehavior`s
* `StateMachine machine` : The `StateMachine` that owns this `StateMachine` Tree
* `State parent` : The parent `State`
* `int layer` : The layer this `State` will find itself.
* `bool makeDirty` = false : Whether to make the object dirty in the Editor.

---
```Csharp
public void Build()
```
Builds the `StateMachine`.
