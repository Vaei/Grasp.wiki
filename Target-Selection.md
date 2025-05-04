# <img align="right" width=128, height=128 src="https://github.com/Vaei/Grasp/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Target Selection is used to find nearby Graspable Components which then give us their abilities
> <br>Their abilities define what happens when we interact with them
> <br>This is performed only on Authority (Server-only if multiplayer)

A Graspable Component is any component that we can interact with. They contain `UGraspData` that contains a gameplay ability.

We scan for these using `UGraspScanTask` which runs from the `UGraspScanAbility` that we assign when we call `UGraspComponent::InitializeGrasp()`.

If you followed the tutorial, you likely assigned a data asset to the `DefaultTargetingPresets` on the `UGraspComponent`.

This targeting preset defines how we look for graspable components to grant their ability to our AbilitySystemComponent for our Pawn to utilize.

# Additional Targeting Channels

It is likely unnecessary, but you do have the option of adding additional targeting channels by adding more targeting presets to the `DefaultTargetingPresets` array. This could be used to locate high priority interactables that are very time sensitive, to ensure their ability is granted in time for prediction to occur reliably.

However, the vast majority of games will not require this. As a general rule, you should not use this until you find that you need to use this.

Multiple targeting presets means you're running multiple traces every frame instead of only one, so whether that cost is worthwhile or not is a late-game optimization.

# Customization Scanning

TODO