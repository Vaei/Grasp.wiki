# <img align="right" width=128, height=128 src="https://github.com/Vaei/Grasp/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> [Watch the Video](https://youtu.be/0oV7_9pzLfQ)
> <br>There is no substitute for watching the video, but here's a recap...

1. [Install Grasp](https://github.com/Vaei/Grasp/wiki/How-to-Use)
1. Create Object Channel called "Grasp"
1. Create Collision Profile called "Grasp" - Query Only - Object Type: Grasp - Ignore Everything
1. Go to "Grasp Developer Settings" and assign the new profile
1. Set as Default
1. Duplicate GraspTargeting and assign Collision Object Types: Grasp
1. Add a Grasp component to the Player Controller and assign your new GraspTargeting to the Default Targeting Presets
1. During Event On Possess call `InitializeGrasp()` on the Grasp component, passing in the `GraspScan` ability
1. Add a GraspableComponent to an actor that you want to interact with
1. Create and assign GraspData
1. Create and assign an interaction ability to your GraspData's GraspAbility
1. When pressing interact input, determine what we want to interact with e.g. [use Vigil](https://github.com/Vaei/Vigil)
1. Check `CanInteractWith()` on the Graspable Component (pass it the Pawn)
1. Check `CanGraspActivateAbility()` and if true call `TryActivateGraspAbility()`