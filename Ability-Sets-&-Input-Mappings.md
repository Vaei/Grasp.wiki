# <img align="right" width=128, height=128 src="https://github.com/Vaei/Grasp/blob/main/Resources/Icon128.png">

TODO

subclass UGraspData, add ability set, input mapping

override UGraspData::GetGraspAbility() to return from ability set -- must never change during runtime, is a key, system cannot handle the key changing -- if must do this, endalltargetingrequests(), clearallgrantedgameplayabilities(true, true), then initializegrasp(asc) again

subclass UGraspComponent, override PostGiveGraspAbility to add ability set, input mapping, override PreClearGraspAbility to remove ability set, input mapping