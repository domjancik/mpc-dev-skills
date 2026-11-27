---
name: mpc-xpj-fixtures
description: Prepare MPC XPJ copies for reproducible plugin tests while preserving companion assets and unrelated plugin state. Use when routine fixture setup would otherwise require repeated Save Project As and UI editing.
---

# Offline MPC test fixtures

For a Gen 1 Key 37 saved on firmware 3.10.1.12, the tested XPJ decompressed as an ACVS header followed by a JSON project. Keep its companion `<name>_[ProjectData]` folder with it. The JSON held VST state as a JUCE MemoryBlock string, with the decoded bytes wrapping the plugin's chunk in a VST bank.

1. Read a known-good copy and recognize the header, plugin UID and precise state wrapper. Inspect the plugin's own state version and declared lengths. Refuse unknown versions and ambiguous matches.
2. Replace only the intended plugin instance's state. For a role-based plugin, identify the instance from its persisted role rather than its order in the JSON. Preserve other plugin states and project fields.
3. Use a new basename and copy the matching companion data. Preserve referenced assets, including assets outside the companion folder where applicable. Keep external output disarmed.
4. Decode the result again and compare the expected state and untouched records. Load the project on the physical MPC and check a distinctive property and graph. This confirmed offline fixture preparation for one custom VST on a Key 37.

The inMusic SDK framework documents its own state chunk layout. Other plugins can use different formats. Keep native Save, Load, and round-trip checks when the project lifecycle itself is under test.

See [the tested XPJ and VST bank layout](references/key37-xpj-layout.md) for the exact header, encoding, lengths, and preservation checks.

[inMusic Open SDK](https://github.com/inmusic-software/mpc-plugin-builder-sdk)
