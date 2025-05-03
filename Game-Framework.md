# <img align="right" width=128, height=128 src="https://github.com/Vaei/Grasp/blob/main/Resources/Icon128.png">

TODO

> [!WARNING]
> The Setup Guide must be completed in the order provided

# Interactable Actor

Create a new Actor blueprint, we will name it `BP_Interactable`.

Add a `UGraspableSphereComponent` to this BP.

Place only one of these inside your test level.

# Player Controller

> [!NOTE]
> You may want to subclass the `UGraspComponent` component first, to set defaults, or override functions

Assign a `UGraspComponent` to your PlayerController.



FORGET FOR LOGGING:

During `On Possess` you should retrieve the `UAbilitySystemComponent` from it's source, and call `InitializeGrasp()`

> [!TIP]
> If you don't have a `UAbilitySystemComponent` and don't use the Gameplay Ability System outside of Grasp, then add it to your Pawn, cast to your Pawn from the `Possessed Pawn` that the `On Possess` event gives you, and retrieve the component from there to complete the initialization.

## Interaction Input Key

For this tutorial we merely add a `Debug Key E`. Use `Get All Actors of Class` to find our single `BP_Interactable` from the test level.

verbose log

draw ability give

common ability

cardinal direction, 7th digit, cardinal montage