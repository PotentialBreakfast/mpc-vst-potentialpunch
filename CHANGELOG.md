# Changelog

## 1.8.0 (2026-12)
- Bigger buttons, easier to tap: every button, preset and switch on the screen is now at least 48 pixels each way (the size Akai recommends), and a switch now flips wherever you touch its box, its name included.
- Control names under knobs and switches are bigger (22 px) and easier to read from arm's length.
- Built and checked with Akai's MPC Plugin SDK 1.2.
- The sound, the Q-Links, your USER slots and saved projects are unchanged.
- MPC Sample: works as a Knob FX (firmware 1.4.0 or later, Custom Plug-In Support on). Knobs: Attack, Sustain, Mix. With SHIFT: Preset, Speed, Output.

## 1.7.0 (2026-11)
- New **Hi-Fi** look (the fifth on the LOOK selector, from PotentialBox): walnut cheeks, a brushed charcoal faceplate, raised panels, domed knobs lit in the plugin's colour, moulded cream keys and green glass displays.
- The LOOK selector now has five looks: Print Plate, Night Rack, Colour Block, Vintage and Hi-Fi.


## 1.6.1 (2026-11-15)

- Fixed: the third row of presets hung over the bottom edge of the PRESETS frame.
## 1.6.0 (2026-11-15)

- A fourth look, **Vintage** (Potential1200's late-80s drum-machine look), on the LOOK keys.

## 1.5.1 (2026-11-14)
- **Fixed: SAVE, then a USER slot, saved nothing.** One touch on the SAVE button reaches the plugin as two quick flips (on, then straight back off), so SAVE switched itself off before you tapped a slot. The second flip is now ignored: SAVE stays lit ("NOW TAP A SLOT") until you tap a slot, empty or full. Tap SAVE again to cancel.
- Sound, controls, saved projects and your USER slots are unchanged.

## 1.5.0 (2026-11)
- **USER presets.** A new USER page with 8 slots: tap **SAVE**, then a slot, to keep the sound you have now; tap a slot to bring it back. Filled slots read USER 1 to USER 8, empty ones EMPTY, and the slot you loaded last is lit. No typing.
- The slots are kept in a file beside your VST2 Plugins folder (`PotentialSuite Presets/PotentialPunch.txt`), so every project and every copy of the plugin sees the same slots, and updating the plugin keeps them.
- Use the same slot number in PotentialPatina, PotentialHeat, PotentialGrit and PotentialBleed to keep a chain of your own.
- **MANUAL page.** The plugin's manual is now on the MPC's screen: tap **MANUAL**, then the page buttons along the top (what it does, the controls, presets, the FX chains and their insert order, USER presets). The full PotentialSuite manual is on the [PotentialSuite page](https://github.com/PotentialBreakfast/potential-plugins).
- Ten parameters were added at the end of the list (Save User Preset, User 1 to User 8, Manual Page); saved projects open as before.

## 1.4.0 (2026-11)
- FX chain presets: 90s Stab, Break Bus and Dub Drums. Pick the same name in PotentialPatina, PotentialGrit and PotentialBleed to load the whole chain (see the PotentialSuite page).
- The PRESETS buttons are now three rows, to make room.

## 1.3.0 (2026-11)
- **AUTO LEVEL** (OUTPUT panel): measures how loud the sound is going in and coming out (over about a second) and evens them up, so a punchier setting isn't just louder. On for a new copy; projects saved before 1.3.0 keep it off so they sound as they did.
- **Drum-bus pair presets**: Boom Bap Bus, Lo-Fi Bus, Modern Bus and Glue Bus. They're in PotentialHeat 1.3.0 too, made to work together: put Punch first and Heat after it on your drum bus and pick the same name in each.
- The preset keys are a little narrower to fit the four new ones. One parameter was added at the end of the list (Auto Level); saved projects open as before.

## 1.2.0 (2026-11)
- **ROLL**: one tap for a random setting that still sounds good: attack, sustain, speed, focus and mix. **MILD**, **MEDIUM** or **WILD** under it sets how far it goes (MILD adds a little snap, WILD can carve the hits right up). OUTPUT is kept at 0 dB. Keep rolling until you like it, then fine-tune.
- The preset keys are a little narrower to make room for it. Two parameters were added at the end of the list (Roll, Roll Wildness); saved projects open as before.

## 1.1.2 (2026-11)
- **CPU figure recorded.** Measured on an MPC One with the Open MPC bench: **PASS**, 3.0% of an audio block at the 99th percentile and 4.7% at worst, so it runs comfortably alongside a full project. It shows on the catalog card and in INSTALL.md.
- Nothing else changed: same sound, controls and saved projects as 1.1.1.

## 1.1.1 (2026-11)
- **Ready for MPC OS 3.10.1's plugin folders.** Every download now carries the `plugin.json` that MPC OS 3.10.1 looks for, so the plugin folder can be copied by hand straight into `VST2 Plugins`.
- **Gen2 MPCs in the Open MPC catalog.** A separate 64-bit download (`-mpc-aarch64.zip`), so the Plugin Manager can install it on Gen2 MPCs, and the catalog's 3.10.1 download (`-mpc-sdk.zip`).
- Built with the current Open MPC kit. Sound, controls and saved projects are unchanged.

## 1.1.0 (2026-11)
- **Three looks.** A new default look, **Print Plate** (a warm printed panel), plus **Night Rack** (dark rack unit) and **Colour Block** (flat, big type), each in PotentialPunch's own colour. Pick one with the big LOOK keys on the SETTINGS page; it shows the next time the plugin loads (take it off and add it again, or load your project again), and it is remembered on your MPC for every project.
- Sound, controls and saved projects are unchanged. One parameter was added at the end of the list (LOOK); it is never saved in a project.
- **Akai's plugin folder format** for MPC OS 3.10.1 and later: a second download (`-akai-vst2.zip`) with 32-bit and 64-bit builds, so it now also runs on Gen2 MPCs. Copy the folder into `VST2 Plugins` and turn on External Plugin Support: no hacking needed.

## 1.0.2 (2026-11)
- Fixed: pressing **STOP** or **Overdub** while the MPC was playing could reload the preset and undo your ATTACK / SUSTAIN / MIX tweaks. The MPC's host briefly changes a plugin's first parameter when it re-prepares audio, and that was PRESET. That first slot now does nothing; PRESET is a new parameter at the end (same menu, same Q-Link). Saved projects open with their preset and settings as before.

## 1.0.1 (2026-11)
- Fixed: the MPC's PRESET menu kept closing (and its list flickered) while the plugin was open. The live meter no longer makes the MPC redraw its screen. The line above the meter is now a short tip instead of live numbers; the meter shows the same thing.

## 1.0.0 (2026-11)
- First release: ATTACK and SUSTAIN shaping (level-independent, up to ±18 dB), SPEED, FOCUS, soft CLIP, MIX and OUTPUT, a live meter and readout, and 12 one-tap presets.
