# StateBehavior  

Behavior Scripts attached to a State. Inherit from this to create functionality.  

Inherits from : `MonoBehaviour`

## Remarks

[See `StateBehavior` Primer Tutorial for more information.](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/Tutorial-%E2%80%90-State-Behavior-Primer)

## Properties  

```Csharp  
StateMachine Machine { public get; internal set; }  
```  
The `StateMachine` owning this behavior. Likely the most important field you'll be referencing a lot.  

---  

```Csharp  
State State { public get; internal set; }  
```  
The current `State`. Useful for referencing this SubObject.  

---  

```Csharp  
GameObject gameObject { public get; }  
```  
An indirection to access the `StateMachine`'s `GameObject` property.  

---  

```Csharp  
Transform transform { public get; }  
```  
An indirection to access the `StateMachine`'s `Transform` property.  

---

## Virtual Methods  


```Csharp  
virtual void OnSetup()
```  
Called during the `StateMachine`'s setup process. Override to add custom setup logic. 

--- 
```Csharp  
virtual void Reset()
```  
Happens when the `StateBehavior` is created/reset in the editor. Override to add custom reset logic. (Remember to call base.Reset())  
Resets the `StateBehavior` to its default state.  
Ensures the `State` and `StateMachine` references are properly initialized.  

--- 
```Csharp  
virtual void OnAwake()
```  
Called during the Awake phase of the `StateMachine`. Override to add custom logic.

--- 
```Csharp  
virtual void OnUpdate()
```  
Called when this `StateBehavior`'s `State` is active during the `StateMachine`'s Update phase. Override to add custom logic. 

--- 
```Csharp  
virtual void OnFixedUpdate()
```  
Called when this `StateBehavior`'s `State` is active during the `StateMachine`'s FixedUpdate. Override to add custom logic.  

--- 
```Csharp  
virtual void OnEnter(State prev, bool isFinal)
```  
Called when entering this `StateBehavior`'s `State`. Override to add custom logic. 

Parameters:  
* `State` *prev* : The previous `State` being left in this transition process. 
* `bool` *isFinal* : Whether this is the end `State` being entered or if it has children.

--- 
```Csharp  
virtual void OnExit(State next)
```  
Called when exiting this `StateBehavior`'s `State`. Override to add custom logic. 

Parameters:  
* `State` *next* : The new `State` being entered in this transition process.

--- 

## Methods

```Csharp  
void Setup(State state, bool makeDirty = false)  
```  
Sets up the `StateBehavior` and its serialized references with the specified `State` and marks it dirty if required.  

Parameters:  
* **State** *state* : The State to associate with this behavior.  
* **bool** *makeDirty* : Whether to mark the behavior as dirty in the editor.  

---  

```Csharp  
C GetComponentFromMachine<C>() where C : Component
```  
Retrieves a `Component` from the associated `StateMachine`.  

Parameters: 
* **Type** *C* : The type of Component to retrieve.
* **C** *result* : The type of Component to retrieve.  

---  

```Csharp  
bool TryGetComponentFromMachine<C>(out C result) where C : Component  
```  
Attempts to retrieve a `Component` from the associated `StateMachine`.  

Parameters:
* **Type** *C* : The type of Component to retrieve.
* **C** *result* : The retrieved Component, if found.  

---  

```Csharp  
operator bool()  
```  
Gets whether `StateMachineH.State` is currently active. 