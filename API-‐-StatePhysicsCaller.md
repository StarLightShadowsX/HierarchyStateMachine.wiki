# StatePhysicsCaller  

A behavior that handles physics-related events for states within a StateMachine.  

Inherits from : [`StateBehavior`](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-StateBehavior)  

## Remarks

Attach a `StatePhysicsCaller` to the `StatMachine` and it will send out messages to all behaviors implementing the `IStateBehaviorPhysicsCollision` or `IStateBehaviorPhysicsTrigger` interfaces whenever a collision or trigger event happens.

2D versions also exist.

## IStateBehaviorPhysicsCollision

```Csharp
void OnCollisionEnter(Collision collision);
```
Called when a collision starts with a collider attached to the StateMachine. 

---
```Csharp
void OnCollisionExit(Collision collision);
```
Called when a collision ends with a collider attached to the StateMachine.  

---

## IStateBehaviorPhysicsTrigger


```Csharp
void OnTriggerEnter(Collider other);
```
Called when a trigger attached to the StateMachine is entered.  

---
```Csharp
void OnTriggerExit(Collider other);
```
Called when a trigger attached to the StateMachine is exited. 

---


