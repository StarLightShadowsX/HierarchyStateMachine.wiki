# SignalNode  

Represents a node in the `StateMachine` that can recieve signals and enact events.  

Inherits from : [`StateBehavior`](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-StateBehavior)

## Remarks

[See Tutorial - Signals for more complete information](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/Tutorial-%E2%80%90-Signals)

"EVENT" is a dynamic type representing either a `UnityEvent` or an `UltEvent` if [UltEvents](https://kybernetik.com.au/ultevents/) is installed.

## Properties  

```Csharp  
SignalSet signals { public get; public set; }  
```  
The signals associated with this node.  

---  

```Csharp  
bool Locked { public get; private set; }  
```  
Indicates whether the node is currently locked.  

---  

## Methods  

```Csharp  
EVENT this[string name] { get; } 
```  
Indexer to access events associated with a signal name.  

Returns : `EVENT` The event associated with the signal name.  

Parameters:  

* `string` *name* : The name of the signal.  

---  

```Csharp  
bool FireSignal(Signal signal)  
```  
Fires a signal if it exists and meets the conditions for invocation.  

Returns : `bool` True if the signal was fired; otherwise, false.  

Parameters:  

* `Signal` *signal* : The signal to fire.  

---  

```Csharp  
void Unlock()  
```  
Unlocks the node, allowing signals to be fired.  

---  

```Csharp  
void Lock()  
```  
Locks the node, preventing signals from being fired.  

---  