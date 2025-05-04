# <img align="right" width=128, height=128 src="https://github.com/Vaei/Grasp/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> A lot of projects associate entire Ability Sets and Input Mappings with interaction data

# Extending Grasp Data

You can subclass `UGraspData`, either in C++ or in Blueprint.

If using Blueprint, you must create it as a blueprint and not a data asset. Add the properties you require, and then create a data asset from your new blueprint.

# Application

Grasp offers extension points when abilities are granted or cleared that you can hook into, to also grant your ability set or input mapping.

Subclass `UGraspComponent` either in C++ or Blueprint.

Override `PostGiveGraspAbility()` to respond to the ability being granted or `PreClearGraspAbility()` to respond to the ability being removed.

# Ability Sets

You don't have to continue using the `UGraspData::GraspAbility` if you have added ability sets. Override `UGraspData::GetGraspAbility()` and return index 0 of your ability set.

> [!CAUTION]
> The ability is used as a key and you should never change what is returning here during runtime
> <br>There will be unintended consequences if you do