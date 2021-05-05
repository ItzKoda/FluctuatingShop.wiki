# **Creating Custom Shop Files**
Creating new shops is a breeze, however Java does not know how to detect where an error in the .yml file is. Making new custom shops is also a very tedious process. To prevent any material error, a link to the Javadoc's with the material list is here.. [Spigot Material Javadocs](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) 

## **Creating the yml file**
The First thing that needs to be done is creating an empty .yml file. To do this make a normal .txt file on your desktop, open the file and go to file -> save as -> enter your file name followed by .yml.. example. "woolshop.yml".

## **Shop Format, title, and size**
The shop files follow a **STRICT** format. The first thing you should do is copy and paste the following into the .yml file.
```YAML
gui:
  title:
  size:
  items:
```
The Title is going to be the name of the inventory when the player opens it, and the size is going to be inventory size 9,18,27,36,45,54. The title supports '&' color codes.

Continuing with the above example, I will set mine as the following
```YAML
gui:
  title: '&9Wool Shop'
  size: 27
  items:
```

## **Adding Items**
For adding items, it's as simple as creating a section. The plugin uses numbers for default files, and is how I would recommend to make it.. However it does not matter as long as each item has it's own unique section, as below.
```YAML
'1':
  item:
    material:
    slot:
  buy:
  sell:
```
**sell = player -> server**

**buy = server -> player**

If you wish to make the item not sellable do not include the sell section, as below.
```YAML
'1':
  item:
    material:
    slot:
  buy:
```
And the same for buying the item, however if you do not want either you must create the item as a button.

If an items slot section is missing the plugin will not error, because the item will be set to no inventories and won't appear in any either. When choosing a slot remember that it will start with 0 instead of 1, meaning that a 27 slot inventory goes from 0-26 instead of 1-27.

If you wish to have multiple pages of items simply, add "page:" under "slot:", default page is always set to 1.

The items are very configurable.. however any name and lore will not be on the item that the player receives, nor will it have to be on the item the player is selling

A complete item will go under the 'items:' section in the original format, as below
```YAML
gui:
  title: '&9Wool Shop'
  size: 27
  items:
    '1':
      item:
        material: WHITE_WOOL
        slot: 0
      buy: 10
      sell: 5
```
## **Creating Buttons**
A button is almost identical to a buy or sellable item, except it is neither. Instead of having "buy:" and/or "sell:" use "button: none", as below
```YAML
'1':
  item:
    material:
    slot:
  button: none
```
Buttons have the same, name and lore options as an item. Buttons can bet set to any of the following.
| Button | Function |
|--------|----------|
|none|will act as a filler|
|next_page|will bring the player to the next page of items|
|previous_page|will bring the player to the previous_page of items/menu|