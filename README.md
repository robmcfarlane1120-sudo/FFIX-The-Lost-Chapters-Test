# The Lost Chapters - 1.4 test build

[Download the test release](https://github.com/robmcfarlane1120-sudo/FFIX-The-Lost-Chapters-Test/releases/tag/test-2026-11-28). Existing release and download links are retained.

Public test snapshot of The Lost Chapters 1.4, packaged from the installed mod on December 5, 2026.

## Latest changes
- Kumot sells Excalibur II for 5,000 gil.
- Eiko can equip Alexandrite and learn Alexander. Casting animations and camera follow the summoner.
- All five PEF encounter monsters have 54 Speed; their configured attack powers are reduced by 10%, rounded to whole numbers.
- Added AP+ body-armour enchantment: +4 maximum magic stones, increasing to +8 with late-game enchantments. Capacity turns blue; Help shows the current bonus.
- Crit quadruples natural critical-hit chance and supports Freya's Jump and Zidane's Dyne abilities.
- Fixed Bubble leaving HP blue after direct HP loss.
- Fixed Petrified Plant Brain's adds appearing as targets before summoning and removed summon waits that could stall the battle.

## Included 1.4 changes
- Enchant and Corrupt in Moogle menus, with live shard counts, grey windows, and zero-shard checks.
- Choose available enchantments directly and read their effects in Help.
- Corruption has a 13% sealing chance instead of destruction, with unlimited attempts until sealed.
- Mystic and Saint enchantments, plus updates to Vital, Highwind, Thorns and Hex.
- Corruption Shards cost 6,000 gil; Enchantment Shards cost 9,000 gil.
- Updated tutorial splashes and changelog; includes installed custom fields, battles, assets and runtime helpers.

## Installation
Install Memoria for the Steam version of FINAL FANTASY IX. Close the game and back up your existing mod folder and saves. Extract `FFIX.The.Lost.Chapters.Test.zip` into the FINAL FANTASY IX installation directory. It contains a top-level `The Lost Chapters` folder. Replace your existing Lost Chapters installation and enable it in the Memoria mod manager; do not enable a second copy.

Automatic archive updates are disabled in this test package. Existing development configuration is preserved. Source files, debug symbols, backups and the loose editing mesh are excluded.

## Validation and limits
Both updated runtime DLLs compiled and their installed hashes were verified. The archive passed CRC and per-file SHA-256 checks. See `SHA256SUMS.txt` for the ZIP checksum. In-game testing is still needed.

Pending HWS workspace edits, including Dream World map reward/counter removal, the CIC first-entry trigger and Zombie Sea Lion recovery, have not been verified exported. This package contains the installed field assets and does not claim those pending edits are included.