# <img align="right" width=128, height=128 src="https://github.com/Vaei/Grasp/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Grasp categorizes _everything_ with `Grasp` so you can always open the context menu and type "Grasp" to see what is available

![image](https://github.com/user-attachments/assets/dd395c12-89e2-4e1a-9199-59aa8ddcd326)

> [!TIP]
> A truly complete list of helpers can be found in `UGraspStatics`

# Common Helpers

_Not an exhaustive list_

`GetGraspablePrimitive()` will retrieve the GraspableComponent as a `UPrimitiveComponent` from `EventData`. Generally you won't need the specific type.

![image](https://github.com/user-attachments/assets/35d2747a-314a-41e3-aacc-deaa1627db3f)

`GetGraspableComponent()` is a convenience getter that will output your derived graspable component, saving you from having to manually cast it

![image](https://github.com/user-attachments/assets/0ab3b664-4a56-4677-8db0-39bd5cd36cbf)

`FindGraspComponentForActor()` will attempt to find a PlayerController from the given actor, then retrieve the `UGraspComponent` from it. There are similar matching functions if you know the type beyond it being an Actor.

![image](https://github.com/user-attachments/assets/6d76e787-75e8-42e3-af7b-869e8c8de260)

`FlushServerMoves()` and `FlushServerMovesForActor()` will consume and clear any CMC `PendingMove`, a very common action we require when doing anything that affects movement, otherwise CMC's move combining can cause us to teleport or de-sync.

![image](https://github.com/user-attachments/assets/f380671e-7153-4513-9b41-af332b7e7c5c)

`IsWithinInteractAngle()`, `CanInteractWith()`, and many similar functions for testing against our `UGraspData` parameters

![image](https://github.com/user-attachments/assets/58191de2-f1ed-4d45-8d39-2d6df8fbbd98)

`GetScreenPositionForGraspableComponent()` is useful for positioning a UI screen space widget over a world space component.

![image](https://github.com/user-attachments/assets/7f61c370-01ab-4d5a-bcfe-6f95f03058f1)

![image](https://github.com/user-attachments/assets/fa6248d2-dd53-44d5-85aa-e227f4b4634a)

# Ability Tasks

## Face Towards (Grasp)

This is a Root Motion Source that will rotate your character to look at the GraspableComponent you're interacting with. Or anything else you choose to pass it instead.

While active your character can not move.

![image](https://github.com/user-attachments/assets/d4c90b0e-ec21-46eb-9966-9708907190b1)

## Cardinals

### Montages

It is common to play a montage based on the cardinal direction, e.g. left, right, forward, backward.

Get the cardinal direction relative to the interactable, i.e. so we can move forward towards it, backwards away from it, to the left of it, etc.

![image](https://github.com/user-attachments/assets/de3cff16-8336-4400-bc2e-6c6742d111dd)

You can also get the opposite cardinal instead, for example if we want to move away from instead of towards the interactable.

![image](https://github.com/user-attachments/assets/94ac195a-f49f-411a-aebd-76d6f432228a)

### Forces

You can also snap a vector to a cardinal direction, this means you can reduce the potential directions into 4-way or 8-way. This can be great for ironing out the minor differences between server and client.

> [!WARNING]
> There is a very small but possible risk of the minor difference resulting in a different cardinal

![image](https://github.com/user-attachments/assets/95cfb8d5-7025-4917-a73b-feab413887ef)