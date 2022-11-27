Welcome to the Wiki page!
# Latest plugin version
2022.0.4
# List of supported engine versions:

|Engine version|Plugin version|
|---|---|
|5.1|2022.0.4|
|5.0|2022.0.4|
|4.27|2022.0.4|
|4.26|2022.0.4|

# PRAS API

PRAS is essentially an actor component, which should be added to the character or weapon. This component takes data for recoil animation (e.g., curves, target random values, fire rate, and fire mode, etc.) and then generates recoil animation values – these are added in the Animation Blueprint via IK.
Now it’s time to understand how the animation is generated.

Procedural animation is based on linear interpolation between 0 and the target value. The alpha parameter of Lerp is the curve value – curves **do not define the actual animation value, but animation alpha!**

So, this is the formula of the animation:

> OutValue = Lerp(0, TargetValue, CurveValue) - as you can see, pretty straightforward.

This approach allows to modify animation on the fly by changing target values, instead of modifying the curves manually.
Of course, if you’d like to change the animation behavior, by making it bouncier for instance, then you’d need to modify vector curves. 

The current version of PRAS doesn’t require a lot of curve assets, you only need 2 sets of vector curves to get started: 1 set for all translation axes, and another one for rotational axes.

PRAS includes 2 solvers:
* `Advanced curve-based solver (everything described above is related to this solution)`
* `Legacy interp-based solver (doesn’t require curves at all)`

You can select the desired solver type in [RecoilAnimData](#frecoilanimdata-struct) structure. 

![SolverType](https://github.com/guip97/files/blob/ef5f388fb49deb1c96543cad482810dade3e8e7b/RecoilAnimationPlugin/img/SolverType.png)

## Legacy solver

The main idea behind this concept is very simple: Target values are randomized each shot, and simultaneously interpolate to 0, while Output values always lerp to the Target ones, so we get a smooth motion.

Despite the simplicity of this approach, it has a couple of drawbacks:

* It can’t be applied to all weapons. According to the tests, it works best with the rifles
* It isn't that flexible, working with curves is a more intuitive way

This solver is great when you don’t have time for curves, but for best quality animations Advanced solver is recommended.

## Advanced solver

This solution is based on curves. As it was said before, the curves define the animation behavior.  In other words, if you want to make an animation to be snappier – modify curves for that. If you’d like to change the intensity – modify the target values.

PRAS uses vector curves for translation and rotation. These curves always start and end with 0 – pretty much like the additive animation. The curve value is supposed to be in the range [-1;1], but if you set it to 2 for example, the system won’t break – the animation will be more intense. The intensity should be controlled by the target values.

Here’s what the curve slots look like:

![CurveSlots](https://github.com/guip97/files/blob/ef5f388fb49deb1c96543cad482810dade3e8e7b/RecoilAnimationPlugin/img/CurveSlots.png)

The most confusing ones are Rest curves – these were used in older versions in Auto and Burst modes for a smooth transition to idle; this is how it worked before 2022.0.2 when a new model of the curve-based solver was introduced. 

Now, for fully automatic and burst weapons (these are treated as the same thing by PRAS) you only need to slightly modify single fire curves.

Single fire asset:

![CurveSlots](https://github.com/guip97/files/blob/370bfc80ad8730d99e2f3bcc08577de7afa0e171/RecoilAnimationPlugin/img/Single.png)

Modified single fire for Auto/Burst modes:

![CurveSlots](https://github.com/guip97/files/blob/370bfc80ad8730d99e2f3bcc08577de7afa0e171/RecoilAnimationPlugin/img/ModdedSingle.png)

What’s the difference? The modified asset’s curves are all very close to 0 at one point – this point is a delay time between shots (60 / Weapon RPM). 

When in Auto or Burst mode, the first shot is always a Single fire curve, then the transition to Auto/Burst cycle is started. After that, the animation is looped, and its last frame time is set to 60 / Weapon RPM. 

So, if your Auto/Burst curves aren’t close to 0 at a special time, then your Auto/Burst animation will have different start/end frames, which will result in a glitch – it might not be even noticeable, it’s all up to the animation curves.

How to assign curves correctly? You can just modify single fire curves, so they work normally in Auto/Burst mode, and set those to the Single slots without touching the Auto slots.

In some cases, you’d need to use Auto slots, for example when the modified single fire anim doesn’t look good in Semi mode – in this case you will need 2 single fire curve assets: one for Semi, and another one for Auto/Burst. 

To sum up:	
* To create fancy animations, you need only single fire curves, Auto/Burst anims are generated automatically
* For Auto/Burst anims you need to adjust the single fire animation, so the values are close to 0 at a special time (60 / Weapon RPM)
* If the adjusted animation looks fine only in Auto/Burst mode, just duplicate the curve assets and use both Single and Auto slots

Here's how PRAS worked before 2022.0.2 (you can skip this part):

<img src="https://github.com/guip97/files/blob/d591d8a4cc7b680ea46dd35063c110c908b72d89/RecoilAnimationPlugin/img/graph.png" width="600" height="400">

A **Rest curve** is a special "helper" curve, which basically does the transition from Full Auto curve to idle state. The rest curve always starts from 1 and ends with 0.

Keep in mind that the final procedural animation length is defined by the **longest curve**. This means, that curves for Rotation and Translation should have the same length, otherwise glitches may be expected.

Semi curve example:

<img src="https://github.com/guip97/files/blob/e17b026e5e2c04cca66246ac970c3ba506133df4/RecoilAnimationPlugin/img/semi.png" width="600" height="400">

Auto curve example:

![AutoCurve](https://github.com/guip97/files/blob/e17b026e5e2c04cca66246ac970c3ba506133df4/RecoilAnimationPlugin/img/auto.png)

Rest curve example:

<img src="https://github.com/guip97/files/blob/e17b026e5e2c04cca66246ac970c3ba506133df4/RecoilAnimationPlugin/img/rest.png" width="600" height="400">

## Recoil Animation Component
This is the core element of the plugin - this component procedurally creates recoil animations, based on the given animation data.

### Methods
Here's a list of methods to work with URecoilAnimationComponent class:

***

1. `Init`

Initializes animation data, weapon's fire rate, and amount of bursts (if applicable). If the weapon doesn't support burst mode, don't pass anything

Supposed to be called when the weapon is attached/selected/equipped.

C++:

`void Init(const FRecoilAnimData Data, const float Rate, const int Bursts = 0)`

Blueprints:

![Blueprint version](https://github.com/guip97/files/blob/75b9ab0234abdc6013043eda4fc7784da4ddb6e9/RecoilAnimationPlugin/src/init.PNG)

***

2. `Play`

Starts playing recoil animation. Transition to another fire mode (e.g. bursts or full auto) is started automatically, based on the current fire mode and time since the last shot. The last shot animation data is taken into account, so the transition between different states is done smoothly. Should be called each shot.

C++:

`void Play()`

Blueprints:

![Blueprint version](https://github.com/guip97/files/blob/75b9ab0234abdc6013043eda4fc7784da4ddb6e9/RecoilAnimationPlugin/src/play.PNG)

***

3. `Stop`

Starts a smooth transition to the initial (or before firing) pose. Clearing simulation timer starts a Rest curve (that's a curve that goes from 1 to 0), when in full auto mode.

C++:

`void Stop()`

Blueprints:

![Blueprint version](https://github.com/guip97/files/blob/75b9ab0234abdc6013043eda4fc7784da4ddb6e9/RecoilAnimationPlugin/src/stop.PNG)

***

4. `SetFireMode`

Changes current fire mode to the given one. There're 3 main fire modes: single, burst and auto (see [EFireModeEnum](#efiremode-enum)).

C++:

`void SetFireMode(EFireMode NewMode)`

Blueprints:

![Blueprint version](https://github.com/guip97/files/blob/75b9ab0234abdc6013043eda4fc7784da4ddb6e9/RecoilAnimationPlugin/src/firemode.PNG)

***

5. `GetDelta`

Returns time since the last shot.

C++:

`float GetDelta() const`

Blueprints:

![Blueprint version](https://github.com/guip97/files/blob/75b9ab0234abdc6013043eda4fc7784da4ddb6e9/RecoilAnimationPlugin/src/getdelta.PNG)

***

6. `Simulate`

Starts simulation (see [Simulation](#simulation)).
To end the simulation, call this method with a false parameter

C++:

`void Simulate(bool bStartSim)`

Blueprints:

![Blueprint version](https://github.com/guip97/files/blob/75b9ab0234abdc6013043eda4fc7784da4ddb6e9/RecoilAnimationPlugin/src/simulate.PNG)

***

7. `ShowUI`

Adds Helper UI to the viewport.

C++:

`void ShowUI()`

Blueprints:

![Blueprint version](https://github.com/guip97/files/blob/75b9ab0234abdc6013043eda4fc7784da4ddb6e9/RecoilAnimationPlugin/src/showui.PNG)

***

8. `HideUI`

Removes Helper UI from the viewport.

C++:

`void HideUI()`

Blueprints:

![Blueprint version](https://github.com/guip97/files/blob/75b9ab0234abdc6013043eda4fc7784da4ddb6e9/RecoilAnimationPlugin/src/hideui.PNG)

***

9. `SaveData`

Asynchronously saves current animation data with the given SlotName.

C++:

`void SaveData()`

Blueprints:

![Blueprint version](https://github.com/guip97/files/blob/75b9ab0234abdc6013043eda4fc7784da4ddb6e9/RecoilAnimationPlugin/src/savedata.PNG)

***

10. `SetAimingStatus`

Call this whenever the aiming status of the character changes.

C++:

`void SetAimingStatus(bool bStatus)`

Blueprints:

![Blueprint version](https://github.com/guip97/files/blob/29a9a01f9cfd7ab1cdfb6c8c1a3072c099c551c3/RecoilAnimationPlugin/img/setaim.png)

### FRecoilAnimData struct
This structure contains information about curves, target values, save-slot name, and many other settings, used by the procedural solver.
AnimData also includes a **FRecoilAnimSaveData**, which is just the values you'd want to edit/save/load in a runtime.

Recoil Animation Component tries to find the Stored Data asset (if the passed one is NULL) in the default directory (specified in the Plugin settings). If the asset is found, then the session will be stopped with the error message. However, if the asset wasn't found, then there're 2 possible cases:
 - New asset will be created in the default folder if **bCreateDataAssetIfNull** is true
 - Game will be stopped with an error message if **bCreateDataAssetIfNull** is false

**bCreateDataAssetIfNull** is available in the Plugin settings.

The table below, shows all the properties of the FRecoilAnimData struct:

|Property Name|Type|Description|
|---|---|---|
|SingleRot|Vector curve|Translation interp curve for single shot|
|SingleLoc|Vector curve|Rotation interp curve for single shot|
|AutoRot|Vector curve|Rotation interp curve for the full-auto mode|
|AutoLoc|Vector curve|Translation interp curve for full-auto shot|
|RestRot|Vector curve|Rotation interp curve for transition from full-auto to idle|
|RestLoc|Vector curve|Translation interp curve for transition from full-auto to idle|
|SlotName|FString|Where animation data will be saved|
|SolverType|ESolverType|Solver type|
|StoredData| UStoredData*|DataAsset that can be edited/saved/loaded at realtime|

**UStoredData**:

|Property Name|Type|Description|
|---|---|---|
|PitchAim|FVector4|Target values for Pitch when aiming|
|YawAim|FVector4|Target values for Yaw when aiming|
|RollAim|FVector4|Target values for Roll when aiming|
|PitchHip|FVector4|Target values for Pitch when **not** aiming|
|YawHip|FVector4|Target values for Yaw when **not** aiming|
|RollHip|FVector4|Target values for Roll when **not** aiming|
|KickAim|FVector2D|Target values for backward kickback when aiming|
|KickAimR|FVector2D|Target values for left-side kickback when aiming|
|KickAimUp|FVector2D|Target values for up kickback when aiming|
|KickHip|FVector2D|Target values for backward kickback when **not** aiming|
|KickHipR|FVector2D|Target values for left-side kickback when **not** aiming|
|KickHipUp|FVector2D|Target values for up kickback when **not** aiming|
|AccelRot|FVector|How fast to lerp rotation to the Target. X - Roll, Y - Pitch, Z - Yaw|
|AccelLoc|FVector|How fast to lerp location to the Target|
|DampRot|FVector|How fast to lerp rotation to zero. X - Roll, Y - Pitch, Z - Yaw|
|DampLoc|FVector|How fast to lerp location to zero|
|PitchDamping|float|Damp factor|
|PitchStiffness|float|How much should oscillate around the Target|
|RollDamping|float|Damp factor|
|RollStiffness|float|How much should oscillate around the Target|
|KickDamping|float|Damp factor|
|KickStiffness|float|How much should oscillate around the Target|
|SmoothRot|FRotator|Rotation interpolation speed. Applied only in Auto|
|SmoothLoc|FVector|Translation interpolation speed. Applied only in Auto|
|MultiRot|FRotator|Rotation multipliers. Applied only in Auto mode|
|MultiLoc|FVector|Translation multipliers. Applied only in Auto mode|
|PlaybackOffset|float|Playback position used for getting start value during Semi-Auto transition|
|PlayRate|float|Animation speed scale|
### EFireMode enum

This enumeration defines 3 main fire modes: Single, Burst, and Auto.

Keep in mind, that you need to update the current FireMode of the Recoil Animation Component by calling SetFireMode() method.

### Replication

Output variables OutRot and OutLoc are already replicated.

Please note, that methods: `Init`, `Play`, and `Stop` **must** be called on the server as well, so make sure that your methods for pressing/releasing the fire key/button and weapon changing/initializing methods are **replicated**. 

Functions above aren't replicated as a default, as it would violate the architecture logic: Recoil Animation Component is the **owned** component, so it just shouldn't be allowed to make RPCs instead of the character.

## Saving animation data

It's possible to specify the default saving directory for Stored Data assets and curves.

<img src="https://github.com/guip97/files/blob/8f5ea5f13a0bd9a42706a8ee231e7f49827e372b/RecoilAnimationPlugin/img/settings.png" width="600" height="444">

## Simulation

Simulation is a very powerful tool, which saves you a huge amount of time and mouse clicks. With a built-in simulation system and UI, it's possible to:
- Edit target values in realtime using convenient UI
- Preview animation
- Save recoil animation data
### Built-in UI

This is how built-in Helper UI looks like:

<img src="https://github.com/guip97/files/blob/900afe0129b22b4e9059bcebca7004e5a1eaaa17/RecoilAnimationPlugin/img/ui.png" width="500" height="600">

The first 6 checkboxes are responsible for "muting" (or disabling) axis.

Time Dilation slider allows playing animation in slow-motion mode. The minimum value is 0.1f.

The block to the right of the Simulation section is related to the Legacy solver.

Damping defines how fast to interpolate to 0.

Acceleration defines how fast to interpolate to the Target value.

Playback Offset defines the time, at which curves' values will be taken as the start ones.

This is how it works:

<img src="https://github.com/guip97/files/blob/8f5ea5f13a0bd9a42706a8ee231e7f49827e372b/RecoilAnimationPlugin/img/playbackoffset.png" width="600" height="450">

Purple dots are the values which will be used as the start ones.

Don't forget to press the "Save" button!

## Curve Extractor

Curve Extractor - an animation modifier, which was introduced in 2022.0.1. It extracts curves from the baked animation clips. Extracted vector curves are mapped in the range [-1;1] so they can be used as an interpolation alpha in Lerp().

How to use it:

- Add a CurveExtractor modifier to the animation
- Specify the name of the bone that will be captured, animation and gun name

<img src="https://github.com/guip97/files/blob/6978c0afba7077e425723ea22c454aad88d9c73b/RecoilAnimationPlugin/img/extractor.png" width="418" height="484">

## Logs

PRAS has its own custom log type - LogRecoilAnimation, which is very useful when it comes to debugging. If something unexpected happens, try to check the Log first!

# Example project

Here's a [link to the example project](https://drive.google.com/file/d/13KbeUg8uBk3GRJOzSsh3rB9eGQf-hWoh/view?usp=sharing)