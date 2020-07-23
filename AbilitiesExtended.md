Allows items to grant abilities to the pawn equipped/wearing the item

add the following comp to the item

```xml
<li Class="AbilitesExtended.CompProperties_AbilityItem">
	<Abilities>
		<li>AvP_Ability_LaunchM42AGrenade</li>
	</Abilities>
</li> 
```
abilites themselves are define like this
```xml
	<AbilitesExtended.EquipmentAbilityDef>
        <defName>AvP_Ability_LaunchM42AGrenade</defName>
        <label>Underslung Grenade</label>
        <iconPath>Things/Projectile/Grenade</iconPath>
        <description>Launches a Grenade.</description>
        <abilityClass>AbilitesExtended.EquipmentAbility</abilityClass>
	<cooldown>30</cooldown>
        <verbProperties Class="AbilitesExtended.VerbProperties_EquipmentAbility">
            <verbClass>AbilitesExtended.Verb_ShootEquipment</verbClass>
            <hasStandardCommand>true</hasStandardCommand>
            <ai_IsBuildingDestroyer>false</ai_IsBuildingDestroyer>
            <defaultProjectile>AvP_Bullet_M42AGrenade</defaultProjectile>
            <warmupTime>0.75</warmupTime>
            <burstShotCount>1</burstShotCount>
            <ticksBetweenBurstShots>2</ticksBetweenBurstShots>
            <range>31</range>
            <forcedMissRadius>1.9</forcedMissRadius>
            <soundCast>ThrowGrenade</soundCast>
            <muzzleFlashScale>0</muzzleFlashScale>
            <targetParams>
		<canTargetLocations>true</canTargetLocations>
            </targetParams>
        </verbProperties>
		<comps>
		  <li Class="CompProperties_EffectWithDest">
			<compClass>AbilitesExtended.CompAbilityEffect_Shoot</compClass>
			<psychic>false</psychic>
			<goodwillImpact>0</goodwillImpact>
			<screenShakeIntensity>0</screenShakeIntensity>
			<clamorRadius>0</clamorRadius>
		  </li>
		</comps>
	</AbilitesExtended.EquipmentAbilityDef>
```