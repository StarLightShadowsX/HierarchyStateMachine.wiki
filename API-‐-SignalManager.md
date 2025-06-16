# SignalManager  

Manages signals within a hierarchical state machine.  
Provides functionality for firing signals, queuing signals, and managing signal locks.  

Inherits from : [`StateBehavior`](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-StateBehavior)

## Remarks

[See Tutorial - Signals for more complete information](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/Tutorial-%E2%80%90-Signals)

"EVENT" is a dynamic type representing either a `UnityEvent` or an `UltEvent` if [UltEvents](https://kybernetik.com.au/ultevents/) is installed.

## Properties  

```Csharp  
SignalSet globalSignals { public get; public set; }  
```  
The global signals accessible across all states.  

---  

```Csharp  
bool queueSignals { public get; public set; }  
```  
Indicates whether signals should be queued if they cannot be fired immediately.  

---  

```Csharp  
Queue<Signal> SignalQueue { public get; private set; }  
```  
The queue of signals waiting to be fired.  

---  

```Csharp  
float ActiveSignalLength { public get; private set; }  
```  
The duration of the currently active signal in the queue.  

---  

```Csharp  
float SignalQueueTimer { public get; private set; }  
```  
The timer for the currently active signal in the queue.  

## Methods  

```Csharp  
EVENT this[string name]  
```  
Retrieves the event associated with the specified signal name.  

Returns `EVENT` : The event associated with the signal name.  

Parameters:  

* `string` *name* : The name of the signal.  

---  

```Csharp  
SignalNode GetCurrentNode()  
```  
Attempts to get a SignalNode from the active state.  

Returns `SignalNode` : The current signal node.  

---  

```Csharp  
bool TryCurrentNode(out SignalNode signalNode)  
```  
Attempts to retrieve the current signal node from the active state.  

Returns `bool` : True if the signal node was found; otherwise, false.  

Parameters:  

* `SignalNode` *signalNode* : The retrieved signal node, if found.  

---  

```Csharp  
bool FireSignal(Signal signal)  
```  
Fires a signal, invoking its associated event or queuing it if necessary.  

Returns `bool` : True if the signal was successfully fired; otherwise, false.  

Parameters:  

* `Signal` *signal* : The signal to fire.  

---  

```Csharp  
void Lock()  
```  
Locks the current signal node, preventing signals from being fired.  

---  

```Csharp  
void Unlock()  
```  
Unlocks the current signal node, allowing signals to be fired.  

---  