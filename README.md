# AirportCEOMailControl

A BepInEx mod for Airport CEO that provides control over email notifications.

## Features

- Control which emails you receive in-game
- Disable contract negotiation reminder emails
- Disable financial report emails
- Disable operational report emails

## Installation

1. Install [BepInEx 5.x](https://github.com/BepInEx/BepInEx/releases) for Airport CEO
2. Download the latest release from the [Releases page](../../releases)
3. Extract the DLL to `Airport CEO\BepInEx\plugins\`
4. Launch the game

## Configuration

After first launch, configuration options will be available in `BepInEx\config\org.airportceomailcontrol.zeke.cfg`

## Dependencies

- BepInEx 5.x
- Airport CEO (tested on Unity 2019.4.40)
- AirportCEOModLoader

## Building

1. Clone this repository
2. Copy required game DLLs to `AirportCEOMailControl\lib\`:
   - `AirportCEOModLoader.dll`
   - `Assembly-CSharp.dll`
   - `Assembly-CSharp-firstpass.dll`
   - `Unity.Mathematics.dll`
   - `Unity.TextMeshPro.dll`
   - `UnityEngine.UI.dll`
3. Open the solution in Visual Studio
4. Build the project

## License

Copyright © Humoresque, Ezekiel Ward 2026

## Credits

- Original author: Zeke
- Contributors: [List contributors here]
