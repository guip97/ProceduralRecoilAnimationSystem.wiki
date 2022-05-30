Welcome to the Wiki page!
# Latest plugin version
2022.0.2
# List of supported engine versions:

|Engine version|Plugin version|
|---|---|
|5.0|2022.0.2|
|4.27|2022.0.2|
|4.26|2022.0.2|

# PRAS API

PRAS is based on a very simple principle - interpolation between 0 and the target value, which is calculated in a runtime. Last shot calculations are always taken into account, so there's a very smooth transition between shots. Output values should be added to the IK effector targets in Animation Blueprint.

PRAS includes 2 solutions
- Legacy solver
- Advanced solver

Legacy is the original approach, based on Lerp and SpringInterp functions, while Advanced solution is curve-based. You can choose the desired solver type in [AnimData](#frecoilanimdata-struct) structure.

## Legacy solver

This should be used only for fast prototyping when animation quality doesn't really matter.

The main idea behind this concept is very simple: Target values are fed with random values each shot and simultaneously interpolate to 0, while Output ones always interpolate to the Target. It takes just a few moments to create procedural animation.

Nonetheless, this approach has 2 main problems:
- Animation limitations, as value's behavior, is constant and defined by the interpolation function
- Strange behavior at low framerates. This issue might occur only when interpolation speed for Pitch, Roll, or Kickback is high and delta time is too big

Hence, using this solver isn't recommended for shipping products.
## Advanced solver

This solution is based on interpolation curves, which enhance animation customizability and make the animation look the same at different framerates.

Note, that curves represent not the actual value, but its behavior. In other words, a curve is an interpolation alpha for the function:  `Lerp(0, Target, Alpha)`

There are 3 main types of curves in PRAS:
- Single fire curves
- Full Auto curves
- Rest curves

**Single curves** always override full auto ones in these cases:
- When one of the Auto Curves is (or both of them are) nullptr
- When one of the Rest Curves is (or both of them are) nullptr

Please note, that before **2021.0.4** you had to make sure that the first key-value of **AutoCurve** is different from zero. The thing is, that during the transition from Single to FullAuto TargetValues are being updated using the following formula:

``Target = CurrentValue / AutoCurveAlpha``

So the smaller your value in AutoCurve, the larger the output. This is done not only for a seamless transition from semi to auto but also for increasing Output values in fully automatic mode.

However, since **2021.0.4** you need to setup full auto curves like semi ones. This means, that auto curves should always start and end with 0. This is done, because **2021.0.4** update has changed transition to full auto/bursts. This is how it works since **2021.0.4**:

<img src="https://github.com/guip97/files/blob/d591d8a4cc7b680ea46dd35063c110c908b72d89/RecoilAnimationPlugin/img/graph.png" width="600" height="400">

A **Rest curve** is a special "helper" curve, which basically does the transition from Full Auto curve to idle state. Rest curve always starts from 1 and ends with 0.

Keep in mind that the final procedural animation length is defined by the **longest curve**. This means, that curves for Rotation and Translation should have the same length, otherwise glitches may be expected.

Semi curve example:

<img src="https://github.com/guip97/files/blob/e17b026e5e2c04cca66246ac970c3ba506133df4/RecoilAnimationPlugin/img/semi.png" width="600" height="400">

Auto curve example:

![AutoCurve](https://github.com/guip97/files/blob/e17b026e5e2c04cca66246ac970c3ba506133df4/RecoilAnimationPlugin/img/auto.png)

Rest curve example:

<img src="https://github.com/guip97/files/blob/e17b026e5e2c04cca66246ac970c3ba506133df4/RecoilAnimationPlugin/img/rest.png" width="600" height="400">

**2022.0.2** update brought Simplified Advanced Solver, which doesn't require Auto and Rest curves. It will be automatically enabled if one of the Auto/Rest curves is NULL.

However, this solution has one limitation - curves' values should be roughly 0 at the Fire Delay time (60 / Fire Rate).

Here's an example:

<img src="https://github.com/guip97/files/blob/e3d508a540b18a981afb64da2e350b64333d31f1/RecoilAnimationPlugin/img/example_sas.png" width="400" height="400">

This is the curve for weapon, which Fire Rate is 500RPM => 60 / 500 => 0,12s is the delay between shots. In order to get the best results, it's recommended that curves' values are approximately zero at 0,12 time in this case.

Why is it important? The point is, that Simplified Solver just loops the curve and limits timeline length to the delay between shots. If the start and end values are not the same, there will be a glitch. It might not be noticeable, this is all up to the animation sequences and target values.

If there's something wrong with full auto animation - check the curves first!

Since **2022.0.2** it's possible to apply multipliers and smoothing parameters for full auto mode.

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