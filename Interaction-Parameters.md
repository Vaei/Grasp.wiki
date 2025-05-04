# <img align="right" width=128, height=128 src="https://github.com/Vaei/Grasp/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Read this to learn what each of the GraspData Parameters do

# Available Parameters

As of version 1.0.0 these are the parameters available to GraspData.

> [!TIP]
> [You can add your own](https://github.com/Vaei/Grasp/wiki/Extending-Grasp-Data)

![image](https://github.com/user-attachments/assets/dd453fa7-a0ce-4b3d-bed7-aec9a7415b69)

# Core Parameters

## GraspAbility

The Ability that is used to interact with this data's owning GraspableComponent

# Visualized Parameters

> [!TIP]
> You can hide Visualizers using `p.Grasp.Visualize 0`

When you select any GraspableComponent it's interaction parameters will be visualized like so:

![image](https://github.com/user-attachments/assets/1b8121b8-5f3d-4561-9d4a-437c9d413857)

Here is a breakdown of what each parameter represents:

![image](https://github.com/user-attachments/assets/7c61852f-9307-4d44-9883-5df6fd4f3566)

# Additional Parameters

## Normalized Grant Ability Distance

[Learn about this parameter here](https://github.com/Vaei/Grasp/wiki/Target-Selection#customizing-scanning)

## Grasp Distance 2D

If true, distance checks when attempting to interact with the ability will be performed in 2D space, ignoring our vertical distance.

## Auth Net Tolerance Angle Pct

If we have authority and we're not running in standalone, then we add a tolerance of this % to the `MaxGraspAngle` check, this allows for forgiveness if the client isn't quite within the required angle on the server for a more stable experience.

## Auth Net Tolerance Distance Pct

As above, but for `MaxGraspDistance`.

# Miscellaneous Parameters

## Focus Requirement

This is an optional parameter you can utilize that is not implemented by Grasp. It is a common parameter that you could implement in your project if the behaviour is desired. This is intended to prevent ability activation if we don't have focus, and end it if we lose focus, optionally.