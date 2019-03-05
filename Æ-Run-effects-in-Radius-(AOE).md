## AdvancedEnchantments Running effects in Radius (AOE)
This addition becomes valid with v5.3.5 update

***
### Examples
* `'POTION:POISON:1:50 <aoe> radius=5 target=all </aoe>'`
* `'POTION:POISON:1:50 <aoe> radius=3 target=damageable </aoe>'`

### Explanation
Basic format for this flag is `<aoe> radius=<radius> target=<target> </aoe>`
* ► Radius: Any number which is > 0, i.e.: (1, 2, ...)
* ► Target: Targetted players, possibile targets:
* * -> all (all players in radius)
* * -> damageable (all players in radius which **CAN **be damaged by enchantment owner. This should be compatible with most plugins) (Example usage: _Can allow AOE (area of damage) to inflict damage to all enemied faction players in radius, since player can damage them_)
* * -> undamageable (all players in radius which **CANNOT** be damaged by enchantment owner. This should be compatible with most plugins) (Example usage: _Can be used to heal all faction members in radius, since player cannot damage them_)
