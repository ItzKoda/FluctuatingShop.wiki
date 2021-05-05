# **DailyShop**
The DailyShop is a unique function of this plugin, or at least I believe it is. It allows the server to to enter an infinite number of possible items, for the day. The plugin will automatically rotate the prices and items every day, or however long they're set to on your server (default = 1 day). There is only 1 DailyShop allowed, and the file must be name "dailyshop.yml" otherwise the plugin will not recognize it as a DailyShop.

### **Default DailyShop File**
```YAML
# This Shop is a unique feature of this plugin!
# The file name must be "daily.yml" otherwise the randomizing function of the plugin may not work!

# The interval refers to the time before the items rotate | 1 day = 86400
interval: 86400
# If 'prevent-higher-sell' is set to true, it will prevent the sell price from being higher than the buy price | Ex. 'buy: 1, sell: 2'
prevent-higher-sell: true
# send a message to every player on the server that there are new items, 
broadcast-rotate: true
# The message that will be sent when daily items rotate | only works if 'broadcast-message: true'
broadcast-message: '&8New Arrivals in the DailyShop!'
daily-items:
  '0':
    item:
      material: iron_ingot
      display-name: none
      lore:
        - '&8Left Click to purchase for &2$%buy%'
        - '&8Right Click to sell for &2$%sell%'
    max-sell-price: 1000
    min-sell-price: 100
    max-buy-price: 1000
    min-buy-price: 100
  '1':
    item:
      material: gold_ingot
      lore:
        - '&8Left Click to purchase for &2$%buy%'
        - '&8Right Click to sell for &2$%sell%'
    max-sell-price: 1000
    min-sell-price: 100
    max-buy-price: 1000
    min-buy-price: 100
  '2':
    item:
      material: diamond
      lore:
        - '&8Left Click to purchase for &2$%buy%'
        - '&8Right Click to sell for &2$%sell%'
    max-sell-price: 2500
    min-sell-price: 250
    max-buy-price: 250
    min-buy-price: 250
  '3':
    item:
      material: emerald
      lore:
        - '&8Left Click to purchase for &2$%buy%'
        - '&8Right Click to sell for &2$%sell%'
    max-sell-price: 5000
    min-sell-price: 500
    max-buy-price: 5000
    min-buy-price: 5000
  '4':
    item:
      material: netherite_ingot
      lore:
        - '&8Left Click to purchase for &2$%buy%'
        - '&8Right Click to sell for &2$%sell%'
    max-sell-price: 500000
    min-sell-price: 50000
    max-buy-price: 500000
    min-buy-price: 50000
  '5':
    item:
      material: obsidian
      lore:
        - '&8Left Click to purchase for &2$%buy%'
        - '&8Right Click to sell for &2$%sell%'
    max-sell-price: 1000
    min-sell-price: 100
    max-buy-price: 1000
    min-buy-price: 100
  '6':
    item:
      material: nether_star
      lore:
        - '&8Left Click to purchase for &2$%buy%'
        - '&8Right Click to sell for &2$%sell%'
    max-sell-price: 1000000
    min-sell-price: 100000
    max-buy-price: 1000000
    min-buy-price: 100000
  '7':
    item:
      material: wither_skeleton_skull
      lore:
        - '&8Left Click to purchase for &2$%buy%'
        - '&8Right Click to sell for &2$%sell%'
    max-sell-price: 100000
    min-sell-price: 10000
    max-buy-price: 100000
    min-buy-price: 10000
  '8':
    item:
      material: egg
      lore:
        - '&8Left Click to purchase for &2$%buy%'
        - '&8Right Click to sell for &2$%sell%'
    max-sell-price: 100
    min-sell-price: 10
    max-buy-price: 100
    min-buy-price: 10
  '9':
    item:
      material: netherite_scrap
      lore:
        - '&8Left Click to purchase for &2$%buy%'
        - '&8Right Click to sell for &2$%sell%'
    max-sell-price: 100000
    min-sell-price: 10000
    max-buy-price: 100000
    min-buy-price: 10000
  '10':
    item:
      material: beacon
      lore:
        - '&8Left Click to purchase for &2$%buy%'
        - '&8Right Click to sell for &2$%sell%'
    max-sell-price: 1000000
    min-sell-price: 750000
    max-buy-price: 1000000
    min-buy-price: 750000
gui:
  size: 27
  title: '&9Daily Items'
  items:
    '0':
      item:
        material: cyan_stained_glass_pane
        slot: 0
        display-name: none
      function: none
    '1':
      item:
        slot: 1
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '2':
      item:
        slot: 2
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '3':
      item:
        slot: 3
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '4':
      item:
        slot: 4
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '5':
      item:
        slot: 5
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '6':
      item:
        slot: 6
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '7':
      item:
        slot: 7
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '8':
      item:
        slot: 8
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '9':
      item:
        slot: 9
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '10':
      item:
        slot: 10
      function: daily-item
    '11':
      item:
        slot: 11
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '12':
      item:
        slot: 12
      function: daily-item
    '13':
      item:
        slot: 13
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '14':
      item:
        slot: 14
      function: daily-item
    '15':
      item:
        slot: 15
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '16':
      item:
        slot: 16
      function: daily-item
    '17':
      item:
        slot: 17
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '18':
      item:
        slot: 18
        material: cyan_stained_glass_pane
        display-name: none
      function: previous_page
    '19':
      item:
        slot: 19
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '20':
      item:
        slot: 20
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '21':
      item:
        slot: 21
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '22':
      item:
        slot: 22
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '23':
      item:
        slot: 23
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '24':
      item:
        slot: 24
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '25':
      item:
        slot: 25
        material: cyan_stained_glass_pane
        display-name: none
      function: none
    '26':
      item:
        slot: 26
        material: cyan_stained_glass_pane
        display-name: none
      function: none
```