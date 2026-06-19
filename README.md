# Clarity Ebb

![Clarity Ebb Interface](ClarityEbb_exemple.jpg) **Clarity Ebb** is an advanced graphics configuration mod for *Esoteric Ebb*, built on the MelonLoader framework. It provides an absolute GUI to bypass Il2Cpp stripping, giving you granular control over Unity's Universal Render Pipeline (URP) settings to optimize both visual fidelity and performance.

## Features

* **In-Game UI:** Press `F10` to toggle the configuration menu (pauses the game automatically).
* **Anti-Aliasing:** Switch between None, FXAA, SMAA, and TAA.
* **Upscaling:** Support for AMD FSR 1.0 and standard Linear upscaling.
* **Render Scale:** Manual control from `0.5x` to `2.0x` (acts as supersampling > `1.0x`). Automatically manages scale when FSR is active.
* **Anisotropic Filtering:** Force enable for sharper oblique textures.
* **VSync:** Toggle vertical synchronization on or off.
* **Shadow Distance:** Manually reduce shadow rendering range to save CPU/GPU overhead.
* **Persistent Settings:** Automatically saves and loads your configuration via `MelonPreferences`.

## Requirements

* [MelonLoader](https://melonloader.co/) installed on your *Esoteric Ebb* game directory.

## Installation

1. Ensure **MelonLoader** is properly installed for *Esoteric Ebb*.
2. Download the latest `ClarityEbb.dll`.
3. Drop the `ClarityEbb.dll` file into the `Mods` folder located in your game directory.
4. Launch the game.

## Usage

* Press **`F10`** at any time during gameplay to open the Clarity Ebb menu.
* The game time will pause while the menu is open.
* Adjust your settings. Changes are applied instantly and saved automatically.
* Press **`F10`** again to close the menu and resume playing.

## Recommended Presets

* **Low End:** FXAA | FSR ON | Render Scale AUTO | Anisotropic ON | VSync OFF
* **Mid Range:** SMAA | Linear ON | Render Scale 1.0x | Anisotropic ON | VSync ON
* **High End:** TAA | Linear ON | Render Scale 2.0x | Anisotropic ON | VSync ON
