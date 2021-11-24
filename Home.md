Welcome to the Wiki page!
# Latest plugin version
2021.0.1
# Target version
Unreal Engine 4.27

# PRAS API
In this section, you will learn everything important about PRAS.

PRAS is based on a very simple principle - interpolation between 0 and Target value, which is calculated in a runtime. Last shot calculations are always taken into account, so there's a very smooth transition between shots.

PRAS includes 2 solutions
- Legacy solver
- Advanced solver

Legacy is the original approach, based on Lerp and SpringInterp functions, while Advanced solution is curve-based. You can choose the desired solver type in [FAnimData](#frecoilanimdata-struct) structure.

## Legacy solver

As mentioned above, it's based on Unreal Engine built-in interpolation functions: Lerp and FloatSpringInterp, and should be used only for fast prototyping, when animation quality doesn't really matter.

The main idea behind this concept consists of 2 main concepts: Target and Output value.

Target is fed with random values each shot and simultaneously interpolates to 0, while Output always interpolates to the Target.

Nonetheless, this approach has 2 main problems:
- Animation limitations, as value's behavior, is constant and defined by the interpolation function
- Strange behavior at low framerates. This issue might occur only when interpolation speed for Pitch, Roll, or Kickback is high and delta time is too big

Hence, using Legacy solver isn't recommended for shipped products.
## Advanced solver

This solution is based on interpolation curves, which enhance animation customizability and are independent of the frame rate.

Note, that curves represent not the actual value, but its behavior. In other words, a curve is an interpolation alpha for the function: *Lerp(0, Target, Alpha)*

There are 3 main types of curves in PRAS:
- Single fire curves
- Full Auto curves
- Rest curves

Single curves always override full auto ones in these cases:
- When one of the Auto Curves is (or both of them are) nullptr
- When one of the Rest Curves is (or both of them are) nullptr

Make sure that the first key-value of AutoCurve is not 0, as it would cause NaN or division by zero.
The thing is, that during the transition from Single to FullAuto TargetValues are being updated using the following formula:

``Target = CurrentValue / AutoCurveAlpha``

So the smaller your value in AutoCurve, the larger the output.

A Rest Curve is a special "helper" one, which basically does the transition from Full Auto Curve to idle state. Rest Curve always starts from 1 and ends with 0.

## Recoil Animation Component
This is the core element of the plugin - this component procedurally creates recoil animations, based on the given animation data.
To add a component to your character follow these steps:
1. Open up your Character class
2. Click on the "Add component" button and type "Recoil animation"
3. Go to the class settings, and implement an interface "Recoil Animation"
4. Implement methods GetComp and IsAiming. GetComp returns a reference to the Recoil Animation Component, and IsAiming should whether the player is aiming or not.

Methods, mentioned in the last step, are essentially important, as they are used in the built-in UI Blueprint and URecoilAnimationComponent, so they must be implemented, otherwise, the system won't work correctly. 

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

Here's a table of all methods of URecoilAnimationComponent class:

|Access|Name|Exposed to blueprints|
| --- | --- | --- |
|public|void Init(const FRecoilAnimData Data, const float Rate, const int Bursts = 0)|Yes|
|public|void Play()|Yes|
|public|void Stop()|Yes|
|public|void SetFireMode(EFireMode NewMode)|Yes|
|public|float GetDelta() const|Yes|
|public|void Simulate(bool bStartSim)|Yes|
|public|void ShowUI()|Yes|
|public|void HideUI()|Yes|
|public|void SaveData()|Yes|
|private|static float GetAngularRecoil(const FVector4 RecoilProfile)|No|
|private|void AnimationProgress(FVector Alpha)|No|
|private|void Interp(float& Last, const float& Current, bool& bStartRest, float& StartVal, float& TargetVal, float& Output, bool bMute)|No|
### FRecoilAnimData struct
This structure contains information about curves, target values, save-slot name, and many other settings, used by the procedural solver.

Recoil Animation Component always tries to load existing animation data from the given slot name, if the attempt fails (e.g. such slot doesn't exist), then Blueprint version will be used. Please note, that all curves and save-slot names are **always** overridden by the Blueprint version.

The table below, shows all the properties of the struct:

|Property Name|Type|Description|
|---|---|---|
|SingleRot|Vector curve|Translational interp curve for single shot|
|SingleLoc|Vector curve|Rotational interp curve for single shot|
|AutoRot|Vector curve|Rotational interp curve for the full-auto mode|
|AutoLoc|Vector curve|Translational interp curve for full-auto shot|
|RestRot|Vector curve|Rotational interp curve for transition from full-auto to idle|
|RestLoc|Vector curve|Translational interp curve for transition from full-auto to idle|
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
|SlotName|FString|Where animation data will be saved|
### EFireMode enum

This enumeration defines 3 main fire modes: Single, Burst, and Auto.

Keep in mind, that you need to update the current FireMode of the Recoil Animation Component by calling SetFireMode() method.

### Replication

Recoil Animation Component is replicated as default. This can be disabled in either C++ constructor, or in child Bluprint class.

Output variables RotOut and LocOut are already replicated.

Please note, that methods: `Init`, `Play` and `Stop` **must** be called on the server as well, so make sure that your methods for pressing/releasing fire key/button and weapon changing/initializing methods are **replicated**. 

Functions above are not replicated as a default, as it would violate the architecture logic: Recoil Animation Component is the **owned** object, so it just shouldn't be allowed to make RPC's instead of character.

## Recoil animation interface

This interface plays quite an important role in the plugin, as it's being used in URecoilAnimationComponent and in Helper built-in UI Blueprint too.

Make sure, that your Player class implements this interface and its methods. 

To implement the interface in Blueprints, follow these steps:
1. Open up your character class up and click on the "Class settings"
2. On the right search for the interface section and type "Recoil Animation"

In C++, you need to inherit your Player class from the IRecoilAnimation interface.
Then, in the header file, you'll need to declare the interface functions GetComp() and IsAiming() like so:

```
UFUNCTION(BlueprintCallable)
URecoilAnimationComponent* GetComp_Implementation() const override;
	
UFUNCTION(BlueprintCallable)
bool IsAiming_Implementation() const override;
```
As you can see, there's an extra _Implementation suffix, as these methods are declared as BlueprintImplementableEvent in IRecoilAnimation. Also, you don't need the keyword "virtual" here.
## Saving animation data

Saving animation data is implemented by using Unreal's built-in saving method - the USaveGame object. Saving occurs asynchronously, once the operation is done, a callback function will print in the logs about success/failure.

## Simulation

Simulation is a very powerful tool, which saves you a huge amount of time and mouse clicks. With a built-in simulation system and UI, it's possible to:
- Edit target values in realtime using convenient UI
- Preview animation
- Save recoil animation data
### Built-in UI

This is how built-in Helper UI looks like:

![Blueprint version](https://github.com/guip97/files/blob/75b9ab0234abdc6013043eda4fc7784da4ddb6e9/RecoilAnimationPlugin/src/helperui.PNG)

The first 6 checkboxes are responsible for "muting" (or disabling) axis.

Time Dilation slider allows playing animation in slow-motion mode. The minimum value is 0.1f.

The block to the right of the Simulation section is related to the Legacy solver.

Damping defines how fast to interpolate to 0.

Acceleration defines how fast to interpolate to the Target value.

Don't forget to press the "Save" button!

## Logs

PRAS has its own custom log type - LogRecoilAnimation, which is very useful when it comes to debugging. If something unexpected happens, try to check the Log first!