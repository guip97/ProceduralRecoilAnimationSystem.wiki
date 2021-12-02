Welcome to the Wiki page!
# Latest plugin version
2021.0.1
# Target version
Unreal Engine 4.27

# PRAS API

PRAS is based on a very simple principle - interpolation between 0 and Target value, which is calculated in a runtime. Last shot calculations are always taken into account, so there's a very smooth transition between shots. Output values are added to the IK effector targets in Animation Blueprint.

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

Hence, using this solver isn't recommended for shipped products.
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

Make sure that the first key-value of **AutoCurve** is different from zero. The thing is, that during the transition from Single to FullAuto TargetValues are being updated using the following formula:

``Target = CurrentValue / AutoCurveAlpha``

So the smaller your value in AutoCurve, the larger the output. This is done not only for a seamless transition from semi to auto but also for increasing Output values in fully automatic mode.

A **Rest curve** is a special "helper" curve, which basically does the transition from Full Auto curve to idle state. Rest curve always starts from 1 and ends with 0.

Keep in mind that final procedural animation length is defined by the **longest curve**. This means, that curves for Rotation and Translation should have the same length, otherwise glitches may be expected.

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

Starts a smooth transition to the initial (or before firing) pose. Clears simulation timer, starts a Rest curve (that's a curve, which goes from 1 to 0), when in full auto mode.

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
To end simulation, call this method with false parameter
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
AnimData also includes a FRecoilAnimSaveData, which is just the values you'd want to edit/save/load in a runtime.

Recoil Animation Component always tries to load existing animation data from the given slot name, if the attempt fails (e.g. such slot doesn't exist), then Blueprint version will be used.

The table below, shows all the properties of the struct:

|Property Name|Type|Description|
|---|---|---|
|SingleRot|Vector curve|Translational interp curve for single shot|
|SingleLoc|Vector curve|Rotational interp curve for single shot|
|AutoRot|Vector curve|Rotational interp curve for the full-auto mode|
|AutoLoc|Vector curve|Translational interp curve for full-auto shot|
|RestRot|Vector curve|Rotational interp curve for transition from full-auto to idle|
|RestLoc|Vector curve|Translational interp curve for transition from full-auto to idle|
|StoredData| FRecoilAnimSaveData| All data that can be edited/saved/loaded at realtime|
|SlotName|FString|Where animation data will be saved|

FRecoilAnimSaveData:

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
|ShotDelay|float|Limits single mode firerate (ShotDelay * 60.f / FireRate, which increases the delta between single shots)|
### EFireMode enum

This enumeration defines 3 main fire modes: Single, Burst, and Auto.

Keep in mind, that you need to update the current FireMode of the Recoil Animation Component by calling SetFireMode() method.

### Replication

Output variables Out_Rot and Out_Loc are already replicated.

Please note, that methods: `Init`, `Play` and `Stop` **must** be called on the server as well, so make sure that your methods for pressing/releasing fire key/button and weapon changing/initializing methods are **replicated**. 

Functions above aren't replicated as a default, as it would violate the architecture logic: Recoil Animation Component is the **owned** component, so it just shouldn't be allowed to make RPC's instead of character.

## Saving animation data

Saving animation data is implemented by using Unreal's built-in saving method - the USaveGame object. Saving occurs asynchronously, once the operation is done, a callback function will print in the logs about success/failure.

## Simulation

Simulation is a very powerful tool, which saves you a huge amount of time and mouse clicks. With a built-in simulation system and UI, it's possible to:
- Edit target values in realtime using convenient UI
- Preview animation
- Save recoil animation data
### Built-in UI

This is how built-in Helper UI looks like:

![Blueprint version](https://github.com/guip97/files/blob/aa149c65ebcae76f7b4ac7d90da8013e23ca1184/RecoilAnimationPlugin/img/helperui.PNG)

The first 6 checkboxes are responsible for "muting" (or disabling) axis.

Time Dilation slider allows playing animation in slow-motion mode. The minimum value is 0.1f.

The block to the right of the Simulation section is related to the Legacy solver.

Damping defines how fast to interpolate to 0.

Acceleration defines how fast to interpolate to the Target value.

Don't forget to press the "Save" button!

## Logs

PRAS has its own custom log type - LogRecoilAnimation, which is very useful when it comes to debugging. If something unexpected happens, try to check the Log first!

# Example project

In this example, everything will be done in Blueprints.

Here's a [link to the example project](https://mega.nz/file/T6RxDQaJ#wZkwNgu-5bhBqoPa7J5AT0NCAnKSZDAvyrInV5z_u-s)

In the editor, once you've added and enabled the plugin, go to your Character class and add a RecoilAnimationComponent.

![RAC](https://github.com/guip97/files/blob/29a9a01f9cfd7ab1cdfb6c8c1a3072c099c551c3/RecoilAnimationPlugin/img/tutorial/1.png)

Then go to the Details tab, and select PRAS_UI_BP.

![RAC](https://github.com/guip97/files/blob/29a9a01f9cfd7ab1cdfb6c8c1a3072c099c551c3/RecoilAnimationPlugin/img/tutorial/2.png)

Now it's time to add RecoilAnimData variable (**! not RecoilAnimSaveData !**).

![Var](https://github.com/guip97/files/blob/29a9a01f9cfd7ab1cdfb6c8c1a3072c099c551c3/RecoilAnimationPlugin/img/tutorial/3.png)

If you take a look at the Details of AnimData structure, you will see there slots for curves, save slot name and solver type.
Let's give the weapon a name and select Advanced solver. Legacy is very straightforward: you just need to play around with values using Helper UI without creating curves.

![AnimData](https://github.com/guip97/files/blob/29a9a01f9cfd7ab1cdfb6c8c1a3072c099c551c3/RecoilAnimationPlugin/img/tutorial/4.png)

The next step is to initialize RAC. In this example, BeginPlay event will be used, but you should always call ``Init`` whenever a new weapon is equipped.

![Init](https://github.com/guip97/files/blob/29a9a01f9cfd7ab1cdfb6c8c1a3072c099c551c3/RecoilAnimationPlugin/img/tutorial/5.png)

The project already contains a very basic shooter system, including full auto mode. Let's add ``Play`` and ``Stop`` to our Blueprint.

![Play&Stop](https://github.com/guip97/files/blob/29a9a01f9cfd7ab1cdfb6c8c1a3072c099c551c3/RecoilAnimationPlugin/img/tutorial/6.png)

Also don't forget to add the shot delay thing, as it limits the semi-fire rate, which helps to distinguish between semi and full auto states. You can always modify shot delay in a runtime.

![ShotDelay](https://github.com/guip97/files/blob/29a9a01f9cfd7ab1cdfb6c8c1a3072c099c551c3/RecoilAnimationPlugin/img/tutorial/7.png)

All the above steps are enough for setting up a RAC, now it's curve time. You'll need to create vector curves for translation and rotation. 

![Curve](https://github.com/guip97/files/blob/29a9a01f9cfd7ab1cdfb6c8c1a3072c099c551c3/RecoilAnimationPlugin/img/tutorial/8.png)

![Curve](https://github.com/guip97/files/blob/29a9a01f9cfd7ab1cdfb6c8c1a3072c099c551c3/RecoilAnimationPlugin/img/tutorial/9.png)

The beauty of curves is that it enhances control over animation. With curves, it's possible to achieve high-quality animations, as they would be done in 3D animation software, like Blender.
Here's how your curves may look like:

![Curve](https://github.com/guip97/files/blob/29a9a01f9cfd7ab1cdfb6c8c1a3072c099c551c3/RecoilAnimationPlugin/img/tutorial/10.png)

Okay, let's start the game and see how our generated animation! But nothing really happens when your press the fire button, right? If you go to the Logs and type LogRecoilAnimation you will see this:

![Curve](https://github.com/guip97/files/blob/29a9a01f9cfd7ab1cdfb6c8c1a3072c099c551c3/RecoilAnimationPlugin/img/tutorial/11.png)

Indeed, we didn't assign our vector curves, let's fix it. 

![Curve](https://github.com/guip97/files/blob/29a9a01f9cfd7ab1cdfb6c8c1a3072c099c551c3/RecoilAnimationPlugin/img/tutorial/12.png)

Now there'll be no warnings. Remember, when something unexpected happens, try to check the logs first. 

But still, no animation playing in-game! That's because we haven't added our output values to the character's bones in animation Blueprint. Get a reference to RecoilAnimationComponent and then get Out_Loc and Out_Rot variables. Note, that these values should be added to the IK effector targets for character's hands, it's also better to have a dynamic pivot point system, which allows to dynamically parent hands IK to some point in space, so this can be a weapon socket for instance. Then, you could easily change it in runtime and get pretty decent results.

![Curve](https://github.com/guip97/files/blob/29a9a01f9cfd7ab1cdfb6c8c1a3072c099c551c3/RecoilAnimationPlugin/img/tutorial/13.png)

That's it.

