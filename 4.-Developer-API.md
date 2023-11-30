# Dependencies

## Maven
Work in progress.

## Gradle
Work in progress.


# Usage
API provides two things. Methods to manage item signatures, and events to listen to rename/lore/sign commands.
### Signatures:
- `YColorfulItemsAPI.getItemSignature(ItemStack item);` - returns signature UUID or null if none found
- `YColorfulItemsAPI.setItemSignature(ItemStack item, UUID uuid);`
- `YColorfulItemsAPI.removeItemSignature(ItemStack item);`

### Events:
- `ItemLoreChangeEvent`
- `ItemNameChangeEvent`
- `SignEditEvent`
