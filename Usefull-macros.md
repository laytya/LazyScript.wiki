# Mage

## Frostbolt 1st rank or max rank if frozen

`/run -- CastSpellByName("Frostbolt(Rank 1)")`  
`/ls do frostbolt-ifTargetHasDebuff=frostNova,frostbite`  
`/ls do stopCasting-ifNotLastAction=frostbolt frostbolt(rank1)`


## Nova and cancel Iceblock if it is (stop wanding)

`/run -- CastSpellByName("Frost Nova(Rank 1)")`  
`/ls do cancelBuff=iceBlock-ifPlayerHasBuff=iceBlock`  
`/ls do stopWand-ifWanding`  
`/ls do frostNova(rank1)`

## Spamable IceBlock
`/run -- CastSpellByName("Ice Block")`  
`/ls do stopCasting`  
`/ls do iceBlock-ifNotPlayerHasBuff=iceBlock`

## Frostbolt max rank or 1st rank if you hold Alt

`/run -- CastSpellByName("Frostbolt")`  
`/ls do stopCasting-ifNotLastAction=frostbolt frostbolt(rank1)-ifAltDown frostbolt`  

## Universal 1 button buffs (or mousewheel)

`/run -- cast("Frost Armor")`  
`/ls do intellect@player-ifNotHasBuff=intellect,brilliance`  
`/ls do iceArmor-ifNotHasBuff=mageArmor,iceArmor`  
`/ls do dampenMagic@player-ifNotHasBuff=dampenMagic-ifShiftDown`  
`/ls do iceBarrier-ifGotTalent=Ice%sBarrier`

Casts AI, armor if dont have it, Dampen Magic if holding Shift, Ice Barrier if u got it in talents

## Polymorph or PoM+Polymorph if u got PoM

`/run -- CastSpellByName("Polymorph")`  
`/ls do stopCasting-ifNotCurrentAction=sheep pom-ifGotTalent=Presence sheep`

## Spamble Wand

`/run -- cast("Shoot")`  
`/ls do wand`
