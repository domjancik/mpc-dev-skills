---
name: mpc-standalone-testing
description: Build, install, and verify third-party standalone VST2 plugins on an Akai MPC. Use for plugin discovery, native skin and Q-Link checks, project round trips, or hardware input and output spikes.
---

# Standalone MPC plugin testing

1. Record the hardware model, firmware, SDK revision, plugin UID and build version. Preserve the UID during compatible upgrades so existing projects can resolve the plugin.
2. Cross-build and validate the real ARM package. Run host tests for DSP and graph state, then test the same binary on the device. A simulator does not confirm skin rendering, touchscreen hit targets or hardware controls.
3. Install the full SDK package under `VST2 Plugins` on a drive whose discovery has already worked. On one Gen 1 Key 37 running 3.10.1.12, the SD card worked and a full reboot was needed to discover the new package. Verify the files on disk and the version loaded by the host separately.
4. Use a dedicated XPJ copy with lighting or other external output disarmed. After edits, reload the project and check state by effect parameter and by observable behavior. Keep companion project data with the copy.
5. Capture the MPC Remote Screen Viewer screenshot before and after the interaction. Record the exact visible change and any physical input that remains untested.

## Native editor checks

- The SDK skin binds to fixed parameter indices. For dynamic content, keep stable touch slots and update bound state and parameter display strings. Verify empty slots, selection refresh, and insertion in the actual host.
- SDK `set()` invokes `parameterChanged` for internal updates. Distinguish worker-driven selection from host input before using that callback to end a controller mode. Test the cursor after it moves to a different block.
- Time-critical audio callbacks should publish compact data and leave graph changes, file I/O and networking to a worker. Test changes while stopped and playing as applicable.
- Check Q-Link mapping on the device in the intended bank. An accepted Q-Links.json file establishes the mapping declaration.
- For draggable editors and momentary controls, read the [Key 37 touch probe results](references/key37-touch.md). The SDK's axis reset was enough for a single-contact drag with a bounded drop region.
- Use fixed parameter identities for host automation. Two fixed macro lanes passed Write, Read, and XPJ save on the Key 37. A context-sensitive knob that targets whichever property is selected makes a poor automation lane.
- Instruments receive track MIDI. Effects receive no MIDI, and the documented MPC host discards plugin MIDI output. Test physical pad LED feedback independently.

## External controller checks

- A temporary listener is a useful hardware probe. For routine use, launch the bridge from the plug-in and verify it starts again with the saved project after an app restart. Use a read-only ALSA subscription to confirm actual note numbers, channel, and release order before debugging editor behavior.
- For the M-VAVE SMC-PAD Pocket, BLE MIDI carries notes and a separate GATT service carries RGB. On the tested Key 37, a single volatile RGB write and its restoration both passed readback. Confirm the active bank and preserve existing color bytes before exercising a full palette. [Pocket Bluetooth protocol](https://github.com/SageSchiller/thump#how-the-pad-lights-work)
- For an explicit ALSA round trip, route out and back via named sequencer ports and rediscover addresses on reconnect. A Key 37 test recovered after another client took the old numeric address. Test a held chord through both hardware STOP and MMC Stop, and check that all notes clear. Tracks merged on the same port and channel lose their track identity.

## Performance checks

Measure audio callback time and native display cost separately. A Key 37 scope test showed little change in isolated callback time while actual MPC playback became substantially heavier with scope updates. The changing test waveform drove about 844 host parameter notifications per second. Count notifications as well as redraws, diff display frames, and compare with the Remote Screen Viewer both connected and disconnected. Keep graph preparation and display publication off the audio callback.

## Repeatable project workflows

Separate fixture preparation from the feature under test. For UI tests, use known project copies and a local script that waits for recognized viewer states, verifies the requested filename, stops on unfamiliar prompts, and records timings. Preserve the native Save or Load path when that path is the feature under test.

To open a saved fixture without remote screen control, use the [SSH project loader](scripts/load_project.py). On the tested Gen 1 Key 37, the stock launcher's `--project` option opens an absolute XPJ path. Run the loader with `--check` first. Use `--restart` when the current project is saved and an app restart is authorized. The script verifies the reported project path and removes its temporary runtime override. Verify the expected plug-in is loaded and record which physical or visual checks remain.

For offline edits, use the [XPJ fixture workflow](../mpc-xpj-fixtures/SKILL.md). It covers version checks, the nested state wrapper, and companion assets.

Use the [SDK documentation](https://github.com/inmusic-software/mpc-plugin-builder-sdk) as the source for the host contract and package checks.
