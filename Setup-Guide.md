# <img align="right" width=128, height=128 src="https://github.com/Vaei/Grasp/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Grasp is very easy to setup and work with
> <br>It only becomes complex if you want to setup complex interaction systems and abilities with Grasp

# Foreword

> [!TIP]
> Before Interaction occurs we typically need to know what the player wants to interact with
> <br>[Vigil](https://github.com/Vaei/Vigil) is a Free Focus Targeting System that is designed to pair with Grasp
> <br><br>A full tutorial covering the complete setup of [Vigil](https://github.com/Vaei/Vigil) + [Grasp](https://github.com/Vaei/Grasp) + [Doors](https://github.com/Vaei/Doors) is coming in the future

For the purpose of this tutorial, we will make a single interactable and retrieve it with `Get All Actors of Class`. How you actually retrieve the desired interactable depends heavily on the needs of your project and available frameworks.

# Setup

## Project Settings

When introducing Grasp to a project, the first step is always to open your Project Settings, setup your collision profile, and assign it to the `Grasp Developer Settings`. Then every Graspable Component that you add will be assigned this profile and saves you manually assigning it later.

For this tutorial an *Object Channel* named `Grasp` that defaults to `Ignore` was created for the purpose of finding Graspable Components that we can _interact_ with. And a *Trace Channel* named `Interactable` that defaults to `Ignore` was created for the purpose of finding Graspable Components that we can _focus on_.

We will call our collision profile `Grasp` and set it to `Query Only`. It's entire purpose is to be set as a `Grasp` object type and overlap `Interaction`.

![image](https://github.com/user-attachments/assets/55047ddb-766c-45bb-9872-d35d962e8715)

> [!TIP]
> If you don't want to assign the entire profile, you could assign only the object type and optionally the channel it overlaps by changing `Grasp Default Collision Mode` to `Object Type` instead of `Profile` or `Disable` the behaviour entirely.