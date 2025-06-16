# `StateMachine`  

The root of the Hierarchical <see cref="StateMachine"/>.  
This class inherits from `State` to manage `StateBehavior` and relationships, with additional functionality to manage currently active `State`s and enact active functionality.  
Can be inherited from to cache integral components for large systems.
Use `StateBehavior` for adding additional functionality.  

Inherits from : [`State`](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-State)

## Remarks

[See This Diagram for more information about the Custom Inspector.](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/Tutorial-%E2%80%90-State-Machine-Setup#note-1---state-editor-key)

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