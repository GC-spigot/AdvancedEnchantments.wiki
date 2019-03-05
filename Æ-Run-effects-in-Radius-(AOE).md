## AdvancedEnchantments Running effects in Radius (AOE)
This addition becomes valid with v5.3.5 update

***
### Examples
* `'POTION:POISON:1:50 <aoe> radius=5 target=all </aoe>'`
* `'POTION:POISON:1:50 <aoe> radius=3 target=enemy </aoe>'`

### Explanation
Basic format for this flag is `<aoe> radius=<radius> target=<target> </aoe>`
* ► Radius: Any number which is > 0, i.e.: (1, 2, ...)
* ► Target: Targetted players, possibile targets:
* * -> all (all players in radius)
* * -> enemy (all enemy players in radius, requires supported Factions plugin)
* * -> ally (all allied players in radius, requires supported Factions plugin)
* * -> neutral (all neutral players in radius, requires supported Factions plugin)
* * -> damageable (all players in radius which can be damaged by enchantment owner. This should be compatible with most plugins)

You can use **%damaged name%** variable to get the damaged player's name