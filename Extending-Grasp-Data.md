# <img align="right" width=128, height=128 src="https://github.com/Vaei/Grasp/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> GraspData is held by any GraspableComponent to define how interaction occurs
> <br>You can add your own parameters and access them too by following this guide

# Accessing Grasp Data

If you have access to the GraspableComponent that you are interacting with, or want to interact with, you can always retrieve the data, including your own custom data like so:

![image](https://github.com/user-attachments/assets/98f8158b-4d33-4a0e-bc70-1cb2cd73b636)

# Extending Grasp Data

You can subclass `UGraspData`, either in C++ or in Blueprint.

> [!NOTE]
> If using Blueprint, you must create it as a blueprint and not a data asset
> <br>Add the properties you require, and then create a data asset from your new blueprint

![image](https://github.com/user-attachments/assets/9c0fa4ae-39f4-47d9-acf9-ce2e2cd6e99c)

![image](https://github.com/user-attachments/assets/4f8d8b23-5ca6-48e2-9302-3fd3f26956ce)

![image](https://github.com/user-attachments/assets/5bc50aca-3df7-49c5-a6e6-fb9c6ca6ae53)

# Application

Grasp offers extension points when abilities are granted or cleared that you can hook into, e.g. to grant an ability set or similar.

> [!NOTE]
> This is only available on Authority

Subclass `UGraspComponent` either in C++ or Blueprint.

Override `PostGiveGraspAbility()` to respond to the ability being granted or `PreClearGraspAbility()` to respond to the ability being removed.

There is also `PostGiveCommonGraspAbility()` if you require it. `PostGiveGraspAbility()` will not trigger off granting common abilities.

# Ability Sets

You don't have to continue using the `UGraspData::GraspAbility` if you have added ability sets. Override `UGraspData::GetGraspAbility()` and return index 0 of your ability set.

> [!CAUTION]
> The ability is used as a TMap key and you should never change what is returning here during runtime
> <br>There will be unintended consequences if you do, as this is not supported