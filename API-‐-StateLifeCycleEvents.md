# StateLifeCycleEvents  

A behavior that invokes inspector-usable events for the lifecycle phases of a state in the hierarchical state machine.  

Inherits from : [`StateBehavior`](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-StateBehavior)  

## Remarks

If you want to do anything that has to be set up in the inspector on Setup, Awake, Enter or Exit, or if you want any related objects to automatically appear and disappear when this state is active, this StateBehavior is your ticket.

"EVENT" is a dynamic type representing either a `UnityEvent` or an `UltEvent` if [UltEvents](https://kybernetik.com.au/ultevents/) is installed.

## Properties  

```Csharp  
UnityEngine.Events.UnityEvent onSetup { public get; public set; }  
```  
Event invoked during the setup phase of the state.  

---  

```Csharp  
UnityEngine.Events.UnityEvent onAwake { public get; public set; }  
```  
Event invoked during the awake phase of the state.  

---  

```Csharp  
UnityEngine.Events.UnityEvent onEnter { public get; public set; }  
```  
Event invoked when entering the state.  

---  

```Csharp  
UnityEngine.Events.UnityEvent onExit { public get; public set; }  
```  
Event invoked when exiting the state.  

---  

```Csharp  
GameObject[] activateObjects { public get; public set; }  
```  
Array of GameObjects to activate when entering the state and deactivate when exiting the state.  
