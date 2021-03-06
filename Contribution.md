## Language contribution

### Do's and Dont's
#### Do's
- Get the latest `en_us.json` to make sure, you're editing the latest version.
- Only change the values behind the `: `.
- Stick as close as possible to the real Minecraft translations.
- Stick to my styling inside the values, like `§4`.
- Correct some else's spelling errors via Pull-Requests.

#### Dont's
- Request a Pull Request without making sure all keys/values are present and provided. 
- Change the `key` of the entries (example: `"enchantment.deaths_wish.soul_absorb": `).
- Use personal idea's or totally not accurate translations.
- Not taking this seriously.

#### Extra
Mistakes can happen, typo's are not a shame.  
But try to check your changes double before doing a Pull Request.

### English example
The below JSON file can be found at [here](https://github.com/gaycookie/Deaths-Wish/blob/master/src/main/resources/assets/deaths_wish/lang/en_us.json).  

```json
{
  "death.announcement": "%s took the easy way out!",
  "item.deaths_wish.potion_of_demise": "§4Potion of Demise",
  "item.deaths_wish.totem_of_dying": "§4Totem of Dying",
  "item.deaths_wish.scroll_of_demise": "§4Scroll of Demise",
  "item.deaths_wish.block_of_undying": "§eBlock of Undying",
  "enchantment.deaths_wish.keep_inventory": "Keep Inventory",
  "enchantment.deaths_wish.keep_inventory.desc": "Keep your inventory when you demise by using this item.",
  "enchantment.deaths_wish.soul_absorb": "Soul Absorb",
  "enchantment.deaths_wish.soul_absorb.desc": "Has a chance to charge up your Block of Undying when killing enemies.",
  "item.deaths_wish.potion_of_demise.tooltip": "Take the easy way out!",
  "item.deaths_wish.totem_of_dying.tooltip": "Take the easy way out!",
  "item.deaths_wish.scroll_of_demise.tooltip": "Take the easy way out!",
  "item.deaths_wish.block_of_undying.tooltip": "Cheating death was never this easy.",
  "item.deaths_wish.block_of_undying.tooltip2": "§6Charges left:§r §e%s§r"
}
```
*as of version 1.3.3, always make sure to check the original inside the repository*

## Code contribution
*More on this will follow*