Very often when putting together complex `StateMachine`s you'll run into a situation where you need something to happen differently depending on the currently active `State`. This is where `Signal`s come in.

A `Signal` is sent from the root `StateMachine` to whichever `State` is the currently active one, through the use of optional `StateBehavior`s; [`SignalManager`](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-SignalManager) and [`SignalNode`](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-SignalNode) *(Click to see API pages)*

A (simplified) step-by-step order of what a `Signal` does is as follows.

0. `SendSignal()` is run on the `StateMachine`. If it has a `SignalManager`, `FireSignal()` is called on it.
1. The `SignalManager` obtains the machine's currently active end `State` and checks if it has a `SignalNode`. If not, skip to step 3
2. The `Signal`'s name is checked against a dictionary of signal results. If the correct identifier exists, and the `SignalNode` isn't `Locked` the event is invoked.
3. Otherwise, the `Signal`'s name is checked against the `SignalManager`'s *own* dictionary of signal results. If the correct identifier exists the event is invoked.
4. Otherwise, the `Signal` is put into a queue.

"Signal Results" are not a type of their own, but are instead a dynamic reference to either a `UnityEvent` or an `UltEvent `if [UltEvents](https://kybernetik.com.au/ultevents/) is installed. These events can do many things when set up in the inspector, including most things you would need for a `StateMachine`.

## `Signal`s

A `Signal` can be passed in just as a simple string value, but it is a struct containing 4 values. (With an equal constructor.)

* `string` *"name"* : The identifier of the `Signal`, compared to a `SignalManager` or `SignalNode`'s dictionaries.
* `float` *"queueTime"* = 0.5 : The time the `Signal` should remain in the queue. 0 means it will not be queued.
* `bool` *"ignoreLock"* = false : A value indicating whether the `Signal` should ignore `Locked` conditions.
* `bool` *"allowDuplicates"* = false : A value indicating whether duplicate `Signal`s are allowed among the queue.

A `Signal` can be implicitly cast to and from a `string`, with the latter 3 values being set to their defaults when cast from a `string` to a `Signal`.

If a `SignalManager` supports `Signal` queueing, eligible `Signal`s are placed into a queue whenever no usable results are found. They then stay in the queue for the amount of time dictated by the `Signal`'s `queueTime` value, before the `Signal` attempts to be fired again, then the process repeats regardless of if its successful.

## `SignalManager` Editor Key

<img src="https://github.com/user-attachments/assets/d2dac0bf-ffe4-4fdf-b543-5ca5928e9d95" width="60%"/>

### A - `Signal` results (Shared with `SignalNode`)
1. Result 1 : Click and drag double-line icon to reorder.  
  1a. Key : The identifier a `Signal` is compared against.  
  1b. Result : The event that is invoked when fired by the correctly confirmed `Signal`. Image shows an `UltEvent`.
2. Result 2 : Click and drag double-line icon to reorder.  
  2a. Key : The identifier a `Signal` is compared against. _(Red due to duplicate name, making this entry invalid.)_  
  2b. Result : The event that is invoked when fired by the correctly confirmed `Signal`. Image shows an `UltEvent`.

### B - `Signal` Queue viewer

1. `queueSignals` : Whether or not this `SignalManager` supports `Signal` queueing.
2. A visual list of `Signal`s currently in the queue.
3. A visual timer of how much time is left on the current `Signal` in the queue.

## Remarks.

A few useful places for `Signal`s include...

* Sending a Signal out when the player lands on the ground.
* Sending different Signals for different button presses relating to an attack combo system.
* Sending a signal when an enemy catches the player in their line of sight.

And more.