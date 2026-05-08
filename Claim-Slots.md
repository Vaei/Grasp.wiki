# <img align="right" width=128, height=128 src="https://github.com/Vaei/Grasp/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Claim Hosts replicate which graspable slots are currently held, scoped to a host actor of your choosing
> <br>The host can be a placed area, or any other actor that should own the slice of state

> [!TIP]
> A slot is defined as GraspableComponent::GraspDataEntries[slot], e.g. `UGraspableSphereComponent::GraspDataEntries[0]` is the first slot on a Graspable Sphere Component

> [!NOTE]
> This was designed with sparse grids in mind, where "zone" actors within each sparse bucket can contain and replicate this information
> <br>You can have one, or many, actors that handle the replication of the claim slots
> <br>How you set this up is entirely up to you and the needs of your project

_Available from version 1.4.2 onwards_

# Why Claim Hosts?

`UPrimitiveComponent` is not network-addressable, so you can't identify a graspable by component pointer alone across the network. Grasp identifies a graspable by `(Owner, ComponentName)` and keeps the replicated claim state on a host actor of your choosing. A player only receives entries for hosts they're currently relevant to.

Common host choices:

- A vehicle that owns the graspable components; claims live on the vehicle, replicated to passengers and nearby clients.
- A placed area or level zone; claims live on a placed actor so pawns inside the area share state.
- A single graspable's owner; simplest case, one host per owner.

# Building Blocks

| Type | Purpose |
|---|---|
| `FGraspClaimEntry` | One row per graspable, identified by `(Owner, ComponentName)` plus a `SlotMask` packing claim state for up to 8 slots |
| `FGraspClaimArray` | The replicated container (`FFastArraySerializer`). Hosted as a `UPROPERTY(Replicated)` on your actor |
| `IGraspClaimHost` | Type-erased getter so abilities and AI code can resolve the array on whatever actor is acting as host |
| `UGraspClaimStatics` | Free-function operations: `TryClaimSlot`, `ReleaseSlot`, `IsSlotClaimed`, `ResolveGraspable`, `RemoveOwnerEntries`, `RemoveStaleEntries` |

# Hosting the Array

Pick the actor that should own claim state, declare a replicated array, and implement `IGraspClaimHost`.

```cpp
UCLASS()
class AMyClaimHost
    : public AActor
    , public IGraspClaimHost
{
    GENERATED_BODY()

public:
    AMyClaimHost() { bReplicates = true; }

    virtual FGraspClaimArray* GetGraspClaimArray() override { return &Claims; }
    virtual const FGraspClaimArray* GetGraspClaimArray() const override { return &Claims; }

    virtual void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& Out) const override
    {
        Super::GetLifetimeReplicatedProps(Out);
        DOREPLIFETIME(AMyClaimHost, Claims);
    }

private:
    UPROPERTY(Replicated)
    FGraspClaimArray Claims;
};
```

> [!TIP]
> The host doesn't have to be the Actor itself
> <br>Put the array on an `ActorComponent` and forward `IGraspClaimHost` from the owning actor to share one host implementation across multiple actor types

# Claiming and Releasing

All mutations go through `UGraspClaimStatics` and are server-only. The host is responsible for the `HasAuthority()` gate at its call site; the helpers handle dirty-marking internally.

```cpp
if (Host->HasAuthority())
{
    const bool bClaimed = UGraspClaimStatics::TryClaimSlot(
        *Host->GetGraspClaimArray(), GraspableOwner, ComponentName, SlotIndex);

    if (bClaimed)
    {
        // Run the interaction
    }
}
```

> [!IMPORTANT]
> `Owner` is the actor that owns the graspable component, not the pawn doing the interaction
> <br>`ComponentName` is `Component->GetFName()`, typically the default-subobject name on `Owner`

To release:

```cpp
UGraspClaimStatics::ReleaseSlot(*Host->GetGraspClaimArray(),
                                GraspableOwner, ComponentName, SlotIndex);
```

# Querying

Safe to query on any side:

```cpp
const bool bIsTaken = UGraspClaimStatics::IsSlotClaimed(
    *Host->GetGraspClaimArray(), GraspableOwner, ComponentName, SlotIndex);
```

For Blueprint, the host-scoped wrappers `TryClaimSlotOnHost`, `ReleaseSlotOnHost`, and `IsSlotClaimedOnHost` take an `AActor*` and resolve the array via `IGraspClaimHost` for you.

# Resolving the Graspable on a Client

When a client receives a replicated entry, recover the local component with:

```cpp
UPrimitiveComponent* Graspable = UGraspClaimStatics::ResolveGraspable(Entry);
```

The helper tries `GetDefaultSubobjectByName` first, then falls back to a name scan over the actor's components for runtime-spawned ones. Returns null if `Owner` is gone or no matching component exists.

# Cleanup

Claims must not outlive their graspable's actor. Bind `OnDestroyed` on `Owner` the first time you record a claim against it and call:

```cpp
UGraspClaimStatics::RemoveOwnerEntries(*Host->GetGraspClaimArray(), DestroyedOwner);
```

`UGraspClaimStatics::RemoveStaleEntries` is a sweep helper that drops every entry whose `Owner` has gone null. Run it periodically as a safety net for missed destroy notifications.

> [!CAUTION]
> Without an `OnDestroyed` hook, stale entries linger
> <br>`IsSlotClaimed` will report false positives against a destroyed owner until something replaces or sweeps the entry

# Picking a Host When You Have Many

If your project supports multiple hosts and a pawn could be inside several at once (overlapping areas, a ship inside a harbor), Grasp does not pick for you. Define a project-side resolver, for example a project interface that exposes a priority and a bounds volume, and decide which host owns the pawn's claims before calling into Grasp.

> [!NOTE]
> `IGraspClaimHost` is intentionally minimal so it doesn't carry tiebreaker semantics it doesn't use
> <br>Layer your own resolver on top, scoped to your project's spatial model

# Constraints

- Up to **8 slots** per graspable (`SlotIndex` 0..7), packed into the entry's `SlotMask`.
- Mutations are **server-only**. Calling `TryClaimSlot` or `ReleaseSlot` on a client diverges from authoritative state.
- The host's `bReplicates` must be true and the `FGraspClaimArray` member must be marked `UPROPERTY(Replicated)`. Without that, entries mutate on the server but never reach clients.

# File Map

- `Public/GraspClaim.h`
  - `FGraspClaimEntry`, `FGraspClaimArray`
  - `IGraspClaimHost`
  - `UGraspClaimStatics`
- `Private/GraspClaim.cpp`
