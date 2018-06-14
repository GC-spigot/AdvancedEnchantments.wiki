## AdvancedEnchantments Timed Enchantments
This addition becomes valid with v3.4.0 update

***

```yaml
feed:
  display: '%group-color%Feed'
  description: 'Chance to feed 1 bar of food every few seconds.'
  applies-to: 'Helmets'
  type: 'REPEATING'
  time: 5
  group: 'SIMPLE'
  applies:
    - ALL_HELMET
  levels:
    1:
      chance: 30
      cooldown: 10
      effects:
        - 'MESSAGE:&aYou have been fed!'
        - 'ADD_FOOD:1'
```

Setting enchantment type to '**REPEATING**', you unlock access to another flag '**time: (seconds)**', which let's set period in-between each enchantment activation. 

This also allows setting **chances for activation** as shown in forward example:
```yaml
     chance: 30
```
each time it runs (in this case, every 5 seconds), it has 30/100 chance (30%) to activate and run.

Enchantment type allows setting **cooldown **as well, so in case timer activated it and chance allowed it to run, it will not be ran for next (_in this case 10 seconds_).