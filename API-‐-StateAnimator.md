# StateAnimator  

A behavior that manages animation states within a StateMachine.  

Inherits from : [`StateBehavior`](https://github.com/StarLightShadowsX/HierarchyStateMachine/wiki/API-%E2%80%90-StateBehavior)  

## Properties  

```Csharp  
EntryAnimAction onEntry { public get; public set; }  
```  
Defines the type of animation action to perform when entering a state.  

---  

```Csharp  
string onEnterName { public get; public set; }  
```  
The name of the animation to play, crossfade, or trigger.  

---  

```Csharp  
float onEnterTime { public get; public set; }  
```  
The duration of the crossfade animation.  

---  

```Csharp  
bool doWhenNotFinal { public get; public set; }  
```  
Indicates whether the animation should be performed when the state is not final.  

---  

```Csharp  
Animator animator { public get; public set; }  
```  
The `Animator` component used to control animations.  

## Methods  

```Csharp  
void Play(string)  
```  
Plays the specified animation.  

Parameters:  

* string *name* : The name of the animation to play.  

---  

```Csharp  
void CrossFade(string, float)  
```  
Crossfades to the specified animation over a given duration.  

Parameters:  

* `string` *name* : The name of the animation to crossfade to.  
* `float` *time* : The duration of the crossfade.  

---  

```Csharp  
void Trigger(string)  
```  
Triggers the specified animation.  

Parameters:  

* `string` *name* : The name of the animation trigger.  

---  

```Csharp  
void PlayAtCurrentPoint(string)  
```  
Plays the specified animation starting at the current normalized time of the animator.  

Parameters:  

* `string` *name* : The name of the animation to play.  

---  

```Csharp  
void CrossFadeAtCurrentPoint(string, float)  
```  
Crossfades to the specified animation starting at the current normalized time of the animator.  

Parameters:  

* `string` *name* : The name of the animation to crossfade to.  
* `float` *time* : The duration of the crossfade.
