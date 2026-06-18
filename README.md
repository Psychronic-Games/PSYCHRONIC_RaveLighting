# PSYCHRONIC_RaveLighting

Adds customizable lighting effects to events with various patterns and controls, featuring enhanced bloom effects for a more heavenly glow.

## What It Does

PSYCHRONIC_RaveLighting.js allows you to add dynamic and customizable lighting effects to events within your RPG Maker MZ game. With support for various light types and patterns, along with the ability to define custom light behaviors, you can create immersive environments and atmospheres. This plugin provides THREE ways to add lights:.

## Highlights

- lightType: The type of light (light, pulsate, flicker, flashlight,
- required parameters: Specific to each light type (see below)
- offsetX/offsetY: (OPTIONAL) Pixel offset from event position
- ID: Unique identifier for this light (used for on/off commands)
- radius: Size in pixels (e.g., 300)
- color: Hex color code (e.g., #FFFFFF for white, #FF0000 for red)
- offsetX/Y: Optional position adjustment
- ID: Light identifier
- color: Hex color code
- speed: How fast it pulsates (0.5 = moderate)

## Plugin Commands

- TurnOnLight
- TurnOffLight
- SetBeamTargetPlayer
- SetBeamTargetEvent
- ClearBeamTarget
- SetFlashlightTargetPlayer
- SetFlashlightTargetEvent
- ClearFlashlightTarget
- AddLightToCharacter
- AddPulsateToCharacter
- AddFlickerToCharacter
- AddFlashlightToCharacter
- AddPhaseToCharacter
- AddFireToCharacter
- AddBeamToCharacter
- RemoveLightFromCharacter
- RemoveAllLightsFromCharacter
- AddCustomLightToCharacter

## Basic Usage

EXAMPLE 1: Torch on the Wall (Event Note)
In the event note box: flicker 280 #FF8800 90 1
This creates a flickering orange torch light with:
- 280 pixel radius
- Orange color
- Flickers every 90 frames
- ID 1 (use TurnOnLight/TurnOffLight with ID 1)
EXAMPLE 2: Police Car Siren (Event Note)

## Compatibility

- RPG Maker MZ
- JavaScript plugin for `js/plugins/`

## Installation

1. Download `PSYCHRONIC_RaveLighting.js`.
2. Place it in your RPG Maker MZ project's `js/plugins/` folder.
3. Enable it from the RPG Maker Plugin Manager.

## Source

This version was exported from the RPG Reactor Complex template source plugin folder.

## Author

Psychronic

https://psychronic.itch.io

## License

MIT. See `LICENSE`.
