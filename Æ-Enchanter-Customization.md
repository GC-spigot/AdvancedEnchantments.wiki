## AdvancedEnchantments Enchanter Customization
This addition becomes valid with v4.0.05 update

***

To set up custom items in enchanter that have no functionality is very simple and uses basic item formatting from all AE items:
```yaml
      '3':
        item:
          type: ANVIL
          id: 0
          force-glow: false
        name: '&aOpen Tinkerer'
        lore:
        - '&7Open Tinkerer'
```
***
The item will have no functionality, but in previous case you might want to add item some functionality. We can do this by adding new settings to run a command:
```yaml
      '3':
        item:
          type: ANVIL
          id: 0
          force-glow: false
        name: '&aOpen Tinkerer'
        lore:
        - '&7Open Tinkerer'
        player-command:
          - 'tinkerer'
```
***
player-command will make clicked player run specified commands. You can as well use console-command to run commands from console when player clicks - this is especially useful when selling products in enchanter:
```yaml
      '2':
        item:
          type: PAPER
          id: 0
          force-glow: false
        price: money:400
        name: '&f&lWhitescroll &7(Click to buy)'
        lore:
        - '&fPrevents an item from being destroyed'
        - '&fdue to a failed Enchantment Book.'
        - '&ePlace scroll on items to apply.'
        - ''
        - '&b&lCOSTS &f$400'
        console-command:
          - 'ae giveitem %player% whitescroll 1'
```
***
To simply sell custom enchantment books define group to which it should target:
```yaml
      '4':
        item:
          type: STAINED_GLASS_PANE
          id: 3
          force-glow: false
        enchant-group: ELITE
        price: exp:2500
        name: '&b&lElite Enchantment &7(Right Click)'
        lore:
        - '&7Examine to recieve a random'
        - '&belite &7enchantment book.'
        - ''
        - '&b&lCOST &f2500 EXP'
```
