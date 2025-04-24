# <img align="right" width=128, height=128 src="https://github.com/Vaei/Grasp/blob/main/Resources/Icon128.png">

TODO

subclass UGraspData, add ability set props, input mapping props

override UGraspComponent::GetGraspAbility() to return from ability set -- ability is a key that must never change during runtime, system cannot handle the key changing, consider always use index 0 and don't allow ability sets to change during runtime -- if must do this, endalltargetingrequests(), clearallgrantedgameplayabilities(true, true), then initializegrasp(asc) again

subclass UGraspComponent, override PostGiveGraspAbility to add ability set, input mapping, override PreClearGraspAbility to remove ability set, input mapping