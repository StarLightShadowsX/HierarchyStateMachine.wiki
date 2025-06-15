
## Properties

<details> <summary>Active</summary>

```Csharp
public virtual bool Active { get; internal set; }
```
Whether this State is active.
</details>

<details> <summary>name</summary>

```Csharp
public new string name => gameObject.name;
```
The name of this `State` or `StateMachine`. Gotten from the gameObject.
</details>

<details> <summary>Type</summary>

```Csharp
public virtual StateType Type {get;}
```
The type of `State` this is, either `StateMachine`, Group, or End.
</details>

<details> <summary>Layer</summary>

```Csharp
public int Layer { get; internal set; }
```
The number off layers down this `State` is.
</details>


<details> <summary>Children</summary>

```Csharp
public List<State> Children { get; internal set; }
```
The list of child `State`s.
</details>

<details> <summary>ChildCount</summary>

```Csharp
public int ChildCount { get; internal set; }
```
The number of child `State`s.
</details>

<details> <summary>HasChildren</summary>

```Csharp
public virtual bool HasChildren {get;}
```
Whether this `State` or `StateMachine` has child `State`s.
</details>

<details> <summary>CurrentChild</summary>

```Csharp
public State CurrentChild { get; internal set; }
```
The currently active child `State`, if any exists.
</details>

<details> <summary>Machine</summary>

```Csharp
public StateMachine Machine { get; internal set; }
```
The `StateMachine` owning this `State.`
</details>

<details> <summary>Parent</summary>

```Csharp
public State Parent { get; internal set; }
```
The Parent `State` / `StateMachine`
</details>

<details> <summary>Behaviors</summary>

```Csharp
public StateBehavior[] Behaviors { get; internal set; }
```
The `StateBehavior`s attached to this `State` / `StateMachine`.
</details>