Welcome to the Wiki page!
# Latest plugin version
2021.0.1
# Target version
Unreal Engine 4.26.0
# Setting up the plugin
In this section, you will learn how to properly set up the Recoil Animation plugin.
## Recoil Animation Component
This is the core element of the plugin - this component procedurally creates recoil animations, based on the given animation data.
To add a component to your character follow the following steps:
1. Open up your Character class
2. Click on the "Add component" button and type "Recoil animation"
3. Go to the class settings, and implement an interface "Recoil Animation"
4. Implement methods GetComp and IsAiming. GetComp returns a reference to the Recoil Animation Component, and IsAiming should whether the player is aiming or not.

Methods, mentioned in the last step, are essentially important, as they are used in the built-in UI Blueprint and URecoilAnimationComponent, so they must be implemented, otherwise, the system won't work correctly. 

### Essential methods
Here's a list of all methods to work with URecoilAnimationComponent class:

`void Init(const FRecoilAnimData A, const float Rate, const int Bursts);`

`void Play();`

### FRecoilAnimData struct
### EFireMode enum
### Replication
## Saving animation data
Saving animation data is handled by the asynchronous save method, defined in 
# Workflow
# Simulation
## Built-in UI

# Recompiling plugin for a different version
# Manual installation