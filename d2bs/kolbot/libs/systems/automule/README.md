# AutoMule

Moves items from a farming character to mule characters when its storage fills up.

## Setup

1. Run `setup.bat` once. It copies the templates to `libs/systems/automule/config/`.
2. Create a profile in the manager that uses `D2BotMule.dbj`.
3. Fill in `config/MuleConfig.js`. The most important settings:

| Setting | Meaning |
|---|---|
| `muleProfile` | Name of the mule profile |
| `accountPrefix`, `accountPassword`, `charPrefix`, `realm` | How mule accounts and characters are created |
| `expansion`, `ladder`, `hardcore` | Must match the farming characters |
| `muleGameName` | `["game name", "password"]` of the mule game |
| `enabledProfiles` | Farming profiles that may mule, or `["all"]` |
| `usedStashTrigger`, `usedInventoryTrigger` | Muling starts when **both** percentages are reached |
| `muleOrphans` | Also mule stashed items that are no longer in the pickit |

Annihilus and Hellfire Torch have their own file, `config/TorchAnniMules.js`.

## How it works

1. **Farming game:** the bot decides which items can be muled. It refreshes the runeword and cubing lists first, then
   saves the result to `logs/MuleHandoff.<profile>.json`. If there is nothing to mule, no mule game starts.
2. **Mule game:** the bot drops exactly the saved items and does not evaluate them again. It tries up to three times.
3. **Afterwards** the file is deleted.

The decision is made only once because the mule game can give a different answer: it is usually on normal difficulty,
and some rules depend on the difficulty. The bot then dropped nothing and started muling again after every game.

If the file is missing, broken or belongs to another character, the mule game evaluates the items itself.

## Which items are muled

Items needed for cubing, runewords or the crafting system stay on the character, even if your pickit lists them.
You can adjust this in the character config:

| Setting | Effect |
|---|---|
| `Config.AutoMule.Trigger` | Start muling as soon as one of these items is found |
| `Config.AutoMule.Force` | Mule these items even if cubing or runewords need them |
| `Config.AutoMule.Exclude` | Never mule these items |

Each list takes item ids and pickit lines.

## SoloPlay

SoloPlay also keeps gear, charms and socketables it wants for the character or the mercenary. `Force` and `Trigger`
do not override gear and charms that autoequip wants.

To use your own pickit as well:

1. Copy `libs/SoloPlay/Config/<Class>.js` to `<Class>.<Profile>.js` in the same folder, for example
   `Sorceress.MyProfile.js`. SoloPlay loads this file first, and updates do not overwrite it.
2. Add `Config.PickitFiles.push("my.nip");` to the copy and put `my.nip` in the `pickit` folder.
3. SoloPlay never mules the runes El to Lem. To allow it, set `Config.AutoMule.Exclude = [];` in the copy, below
   `SetUp.config();`. Runes that SoloPlay has reserved still stay.

## Troubleshooting

| Console message | Meaning |
|---|---|
| `No items to mule.` | Everything in storage is needed, excluded or not in the pickit |
| `AutoMule: Couldn't find ...` | A saved item was not found again in the mule game and is skipped |
| `AutoMule: Failed to drop ...` | The item could not be dropped after three attempts |
