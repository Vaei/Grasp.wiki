# <img align="right" width=128, height=128 src="https://github.com/Vaei/Grasp/blob/main/Resources/Icon128.png">

# Rotation

The engine does not have any support for rotating sweeping, it cannot detect collisions when you use `Set Actor Rotation` and enable `bSweep`, nor any other method of rotation.

Custom rotation logic needs to be written from scratch to handle this if it is required.

# Translation

When a character (`ACharacter`/`UCharacterMovementComponent`) is stationary it is not actively sweeping for objects. The behaviour you will see is that the object moves through the character's capsule, and when it breaches the center-point of the capsule, the character then teleports.

This is because when you do a sweep you need to give it a very minor direction, e.g. from `MyVector` to `MyVector - (0.f, 0.f, 0.01f)` to get it to register. This is an engine bug and there is a fix, and if you implement the fix, then the character will be correctly pushed by a door.

## Engine Fix (Requires forked source engine)

(Thanks to zeblote for this fix)

`UCharacterMovementComponent::PhysWalking()` `bZeroDelta` check should be removed (or make it evaluate to `false`).

`UPrimitiveComponent::MoveComponentImpl()` change `if (DeltaSizeSq <= MinMovementDistSq)` to `if (DeltaSizeSq <= MinMovementDistSq && !bSweep)`

`UPrimitiveComponent::MoveComponentImpl()` change `if (MyWorld && bCollisionEnabled && (DeltaSizeSq > 0.f))` to `if (MyWorld && bCollisionEnabled && (DeltaSizeSq > 0.f || bSweep))`

`USceneComponent::MoveComponentImpl()` change `if( Delta.IsZero() )` to `if( Delta.IsZero() && !bSweep )`