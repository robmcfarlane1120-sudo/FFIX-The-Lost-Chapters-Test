# The Lost Chapters — test build 2026-11-28

Public test snapshot of the installed 1.3.2 development build. This is a prerelease for testing, not a stable release.

## Included changes
- Cure Sword checks Steiner's effective MP cost before allowing selection.
- Antlion (battle 300): 1 Corruption Shard and 1 Enchantment Shard on victory.
- Beatrix (battle 299): 5 Enchantment Shards and 1 Corruption Shard on victory.
- Includes the other currently installed Lost Chapters assets and runtime helpers.

## Install
1. Install Memoria for the Steam version of FINAL FANTASY IX.
2. Close the game and back up your saves and existing The Lost Chapters folder.
3. Extract FFIX.The.Lost.Chapters.Test.zip into the FINAL FANTASY IX installation folder. The archive contains a top-level The Lost Chapters folder.
4. Enable The Lost Chapters in the Memoria launcher/mod manager and restart the game.

Use this build in place of the existing Lost Chapters installation, not as a second enabled copy. Automatic archive update checks are disabled in this test package.

## Validation and limits
The C# scripts compiled successfully and the installed DLL matched the compiled output. The latest changes still need in-game testing.
The Zombie Sea Lion field 6003 recovery changes were prepared in HWS's editable workspace; their application/export into the installed field assets has not been verified. This release packages the current installed field assets and does not claim those pending workspace edits are included.

The existing development configuration is preserved. Release packaging excludes C# source, debug symbols, backup files, and the loose riverbank editing mesh.