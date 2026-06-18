# PSYCHRONIC_RaveLighting

**RPG Maker MZ Plugin**

Adds customizable lighting effects to events with various patterns and controls, featuring enhanced bloom effects for a more heavenly glow.

## What It Does

PSYCHRONIC_RaveLighting.js allows you to add dynamic and customizable lighting effects to events within your RPG Maker MZ game. With support for various light types and patterns, along with the ability to define custom light behaviors, you can create immersive environments and atmospheres.

## Plugin File

- `PSYCHRONIC_RaveLighting.js`
- Version: `1.3.0`
- Target: RPG Maker MZ
- Author: Psychronic
- URL: https://psychronic.itch.io

## Plugin Commands

### Turn On Light

- Command: `TurnOnLight`
- Description: Turns on the light with the specified ID.

Arguments:

- `lightId` (Light ID) - type: number; default: 1: The unique ID of the light you wish to turn on.

### Turn Off Light

- Command: `TurnOffLight`
- Description: Turns off the light with the specified ID.

Arguments:

- `lightId` (Light ID) - type: number; default: 1: The unique ID of the light you wish to turn off.

### Set Beam Target Player

- Command: `SetBeamTargetPlayer`
- Description: Make a beam light track the player.

Arguments:

- `lightId` (Light ID) - type: number; default: 1

### Set Beam Target Event

- Command: `SetBeamTargetEvent`
- Description: Make a beam light track a specific event on the map.

Arguments:

- `lightId` (Light ID) - type: number; default: 1
- `eventId` (Event ID) - type: number; default: 1: The ID of the event to track.

### Clear Beam Target

- Command: `ClearBeamTarget`
- Description: Removes any tracking from the specified beam light.

Arguments:

- `lightId` (Light ID) - type: number; default: 1

### Set Flashlight Target Player

- Command: `SetFlashlightTargetPlayer`
- Description: Make a flashlight light track the player.

Arguments:

- `lightId` (Light ID) - type: number; default: 1

### Set Flashlight Target Event

- Command: `SetFlashlightTargetEvent`
- Description: Make a flashlight light track a specific event on the map.

Arguments:

- `lightId` (Light ID) - type: number; default: 1
- `eventId` (Event ID) - type: number; default: 1

### Clear Flashlight Target

- Command: `ClearFlashlightTarget`
- Description: Removes any tracking from the specified flashlight light.

Arguments:

- `lightId` (Light ID) - type: number; default: 1

### Add Light to Character

- Command: `AddLightToCharacter`
- Description: Add a standard circular light to an event or player (event ID 0).

Arguments:

- `eventId` (Event ID) - type: number; default: 0: 0 = Player, 1+ = Event ID
- `lightId` (Light ID) - type: number; default: 1
- `radius` (Radius) - type: number; default: 300
- `color` (Color) - type: text; default: #FFFFFF
- `offsetX` (Offset X) - type: number; default: 0
- `offsetY` (Offset Y) - type: number; default: 0

### Add Pulsate Light to Character

- Command: `AddPulsateToCharacter`
- Description: Add a pulsating light to an event or player.

Arguments:

- `eventId` (Event ID) - type: number; default: 0
- `lightId` (Light ID) - type: number; default: 1
- `color` (Color) - type: text; default: #FFFFFF
- `speed` (Speed) - type: number; default: 0.5
- `minRadius` (Min Radius) - type: number; default: 250
- `maxRadius` (Max Radius) - type: number; default: 350
- `offsetX` (Offset X) - type: number; default: 0
- `offsetY` (Offset Y) - type: number; default: 0

### Add Flicker Light to Character

- Command: `AddFlickerToCharacter`
- Description: Add a flickering light to an event or player.

Arguments:

- `eventId` (Event ID) - type: number; default: 0
- `lightId` (Light ID) - type: number; default: 1
- `radius` (Radius) - type: number; default: 300
- `color` (Color) - type: text; default: #FFFFFF
- `interval` (Interval) - type: number; default: 120
- `offsetX` (Offset X) - type: number; default: 0
- `offsetY` (Offset Y) - type: number; default: 0

### Add Flashlight to Character

- Command: `AddFlashlightToCharacter`
- Description: Add a flashlight cone to an event or player.

Arguments:

- `eventId` (Event ID) - type: number; default: 0
- `lightId` (Light ID) - type: number; default: 1
- `width` (Width (squares)) - type: number; default: 8
- `length` (Length (squares)) - type: number; default: 12
- `color` (Color) - type: text; default: #FFFFFF
- `offsetX` (Offset X) - type: number; default: 0
- `offsetY` (Offset Y) - type: number; default: 0

### Add Phase Light to Character

- Command: `AddPhaseToCharacter`
- Description: Add a color-cycling phase light to an event or player.

Arguments:

- `eventId` (Event ID) - type: number; default: 0
- `lightId` (Light ID) - type: number; default: 1
- `radius` (Radius) - type: number; default: 300
- `speed` (Speed (frames)) - type: number; default: 60
- `colors` (Colors) - type: text[]; default: ["#FFFFFF","#FF0000"]
- `offsetX` (Offset X) - type: number; default: 0
- `offsetY` (Offset Y) - type: number; default: 0

### Add Fire Light to Character

- Command: `AddFireToCharacter`
- Description: Add a flickering fire light to an event or player.

Arguments:

- `eventId` (Event ID) - type: number; default: 0
- `lightId` (Light ID) - type: number; default: 1
- `radius` (Radius) - type: number; default: 300
- `color` (Color) - type: text; default: #FF6600
- `flickerSpeed` (Flicker Speed) - type: number; default: 2
- `minAlpha` (Min Alpha) - type: number; default: 0.5
- `maxAlpha` (Max Alpha) - type: number; default: 0.9
- `offsetX` (Offset X) - type: number; default: 0
- `offsetY` (Offset Y) - type: number; default: 0

### Add Beam Light to Character

- Command: `AddBeamToCharacter`
- Description: Add a directional beam light to an event or player.

Arguments:

- `eventId` (Event ID) - type: number; default: 0
- `lightId` (Light ID) - type: number; default: 1
- `width` (Width (pixels)) - type: number; default: 50
- `length` (Length (pixels)) - type: number; default: 200
- `opacity` (Opacity) - type: number; default: 1.0
- `colorSpeed` (Color Speed) - type: number; default: 0
- `count` (Beam Count) - type: number; default: 1
- `spinRate` (Spin Rate) - type: number; default: 0
- `colors` (Colors) - type: text[]; default: ["#FFFFFF"]
- `offsetX` (Offset X) - type: number; default: 0
- `offsetY` (Offset Y) - type: number; default: 0

### Remove Light from Character

- Command: `RemoveLightFromCharacter`
- Description: Remove a specific light from an event or player.

Arguments:

- `eventId` (Event ID) - type: number; default: 0: 0 = Player, 1+ = Event ID
- `lightId` (Light ID) - type: number; default: 1: The ID of the light to remove.

### Remove All Lights from Character

- Command: `RemoveAllLightsFromCharacter`
- Description: Remove all dynamic lights from an event or player.

Arguments:

- `eventId` (Event ID) - type: number; default: 0: 0 = Player, 1+ = Event ID

### Add Custom Light to Character

- Command: `AddCustomLightToCharacter`
- Description: Add a custom light type (from plugin parameters) to an event or player.

Arguments:

- `eventId` (Event ID) - type: number; default: 0: 0 = Player, 1+ = Event ID
- `customLightName` (Custom Light Name) - type: text: The name of the custom light type defined in plugin parameters.
- `lightId` (Light ID) - type: number; default: 1: Base ID for this custom light (sub-lights will use sequential IDs).

## Parameter Summary

- lightBuffer: Buffer area in pixels around the screen where lights remain active.
- darknessGamma: Gamma correction value for darkness. Values >1 make darkness stronger.
- Player Light Settings: Configure a light that follows the player.
- Custom Light Types: Base ID for this custom light (sub-lights will use sequential IDs).

## Installation

1. Download `PSYCHRONIC_RaveLighting.js`.
2. Place it in your RPG Maker MZ project's `js/plugins/` folder.
3. Enable it from the RPG Maker Plugin Manager.
4. Configure any plugin parameters or commands listed below.

## Full Plugin Help

PSYCHRONIC_RaveLighting.js

### Introduction

PSYCHRONIC_RaveLighting.js allows you to add dynamic and customizable
lighting effects to events within your RPG Maker MZ game. With support for
various light types and patterns, along with the ability to define custom
light behaviors, you can create immersive environments and atmospheres.

This plugin provides THREE ways to add lights:
1. Event Notes - Static lights defined in event note boxes
2. Plugin Parameters - Configure a light that follows the player
3. Plugin Commands - Dynamically add/remove lights during gameplay

### Event Note Syntax (For Static Lights on Events)

To add a lighting effect to an event, use the following syntax in the
event's note box:

[lightType] [required parameters] [optional offsetX offsetY] [ID]

Components:
- lightType: The type of light (light, pulsate, flicker, flashlight,
phase, fire, beam, or any custom type name)
- required parameters: Specific to each light type (see below)
- offsetX/offsetY: (OPTIONAL) Pixel offset from event position
- ID: Unique identifier for this light (used for on/off commands)

### Light Types and Parameters

### LIGHT (Standard circular light)
Syntax: light [radius] [color] [offsetX] [offsetY] [ID]
Minimal: light [radius] [color] [ID]

Example: light 300 #FFFFFF 1
Example with offset: light 300 #FFFFFF 0 -20 1

Parameters:
- radius: Size in pixels (e.g., 300)
- color: Hex color code (e.g., #FFFFFF for white, #FF0000 for red)
- offsetX/Y: Optional position adjustment
- ID: Light identifier

### PULSATE (Growing/shrinking light)
Syntax: pulsate [color] [speed] [minRadius] [maxRadius] [offsetX] [offsetY] [ID]
Minimal: pulsate [color] [speed] [minRadius] [maxRadius] [ID]

Example: pulsate #FF0000 0.5 250 350 2
Example with offset: pulsate #FF0000 0.5 250 350 10 0 2

Parameters:
- color: Hex color code
- speed: How fast it pulsates (0.5 = moderate)
- minRadius: Smallest size in pixels
- maxRadius: Largest size in pixels
- offsetX/Y: Optional position adjustment
- ID: Light identifier

### FLICKER (Random opacity changes)
Syntax: flicker [radius] [color] [interval] [offsetX] [offsetY] [ID]
Minimal: flicker [radius] [color] [interval] [ID]

Example: flicker 300 #FFAA00 120 3
Example with offset: flicker 300 #FFAA00 120 0 15 3

Parameters:
- radius: Size in pixels
- color: Hex color code
- interval: Frames between flicker changes (60 = 1 second at 60fps)
- offsetX/Y: Optional position adjustment
- ID: Light identifier

### FLASHLIGHT (Directional cone beam)
Syntax: flashlight [widthSquares] [lengthSquares] [color] [offsetX] [offsetY] [ID]
Minimal: flashlight [widthSquares] [lengthSquares] [color] [ID]

Example: flashlight 8 12 #FFFFFF 4
Example with offset: flashlight 8 12 #FFFFFF 0 10 4

Parameters:
- widthSquares: Cone width in map tiles (1 tile = 48 pixels)
- lengthSquares: Cone length in map tiles
- color: Hex color code
- offsetX/Y: Optional position adjustment (default Y is 24)
- ID: Light identifier

NOTE: Flashlight faces the character's direction by default. Use the
"Set Flashlight Target" commands to make it track the player or an event.

### PHASE (Color-cycling light)
Syntax: phase [radius] [speed] [color1] [color2] [...colors] [offsetX] [offsetY] [ID]
Minimal: phase [radius] [speed] [color1] [color2] [ID]

Example: phase 300 20 #0000FF #FF0000 5
Example with 3 colors: phase 300 30 #FF0000 #00FF00 #0000FF 5
Example with offset: phase 300 20 #0000FF #FF0000 100 50 5

Parameters:
- radius: Size in pixels
- speed: Frames per color transition (lower = faster)
- colors: Two or more hex color codes to cycle through
- offsetX/Y: Optional position adjustment
- ID: Light identifier

### FIRE (Realistic fire effect)
Syntax: fire [radius] [color] [flickerSpeed] [minAlpha] [maxAlpha] [offsetX] [offsetY] [ID]
Minimal: fire [radius] [color] [ID]

Example: fire 300 #FF6600 6
Example full: fire 300 #FF6600 2 0.5 0.9 0 0 6
Example with offset: fire 300 #FF6600 2 0.5 0.9 0 -10 6

Parameters:
- radius: Size in pixels
- color: Hex color code (orange/red recommended for fire)
- flickerSpeed: How fast it flickers (2.0 = default)
- minAlpha: Minimum opacity 0.0-1.0 (0.5 = default)
- maxAlpha: Maximum opacity 0.0-1.0 (0.9 = default)
- offsetX/Y: Optional position adjustment
- ID: Light identifier

### BEAM (Directional light beam)
Syntax: beam [width] [length] [opacity] [colorSpeed] [count] [spinRate] [colors...] [offsetX] [offsetY] [ID]
Minimal: beam [width] [length] [opacity] [colorSpeed] [count] [spinRate] [color] [ID]

Example: beam 50 200 1.0 0 1 0 #FFFFFF 7
Example spinning: beam 50 200 1.0 0 3 2 #FFFFFF 7
Example with colors: beam 50 200 1.0 60 1 0 #FF0000 #00FF00 7
Example with offset: beam 50 200 1.0 0 1 0 #FFFFFF 0 10 7

Parameters:
- width: Beam width in pixels
- length: Beam length in pixels
- opacity: 0.0-1.0 (1.0 = fully visible)
- colorSpeed: Frames for color cycling (0 = no color change)
- count: Number of beams (multiple beams spread evenly in circle)
- spinRate: Degrees per frame rotation (0 = faces character direction)
- colors: One or more hex color codes
- offsetX/Y: Optional position adjustment
- ID: Light identifier

NOTE: Beam faces the character's direction by default. Use spinRate > 0
for spinning beams, or use "Set Beam Target" commands for tracking.

### Player Light Configuration

In Plugin Parameters, find "Player Light Settings" to configure a light
that automatically follows the player:

1. Set "Enable Player Light" to true
2. Choose a "Light Type" from the dropdown
3. Set a "Light ID" (default 999) - use this ID with TurnOnLight/TurnOffLight
4. Configure the settings for your chosen light type
5. Only the settings matching your chosen type will be used

The player light is created automatically when the game starts and follows
the player everywhere. You can turn it on/off using plugin commands:
- TurnOnLight with the Light ID you set
- TurnOffLight with the Light ID you set

### Custom Light Types (Plugin Parameters)

Create reusable light combinations in Plugin Parameters under
"Custom Light Types":

1. Click "Custom Light Types" array
2. Add a new entry and give it a unique Name (e.g., "Campfire")
3. Add sub-lights using the appropriate arrays:
- "Light Lights" for standard circular lights
- "Pulsate Lights" for pulsating lights
- "Flicker Lights" for flickering lights
- "Flashlight Lights" for flashlight beams
- "Phase Lights" for color-cycling lights
- "Fire Lights" for fire effects
- "Beam Lights" for beam lights
4. Each sub-light has its own parameter fields - no syntax needed!

Using Custom Lights in Event Notes:
Just type the name and ID: Campfire 1

Using Custom Lights in Plugin Commands:
Use "Add Custom Light to Character" command with the custom light name

Example: A "Campfire" custom light might have:
- Fire Lights array: One fire light (radius 250, orange color)
- Flicker Lights array: One flicker light (radius 300, yellow color)
Both lights will be applied together when you use "Campfire 1"

NOTE: When using custom lights via plugin commands, sub-lights get
sequential IDs. If base ID is 100 and you have 3 sub-lights, they'll
use IDs 100, 101, and 102.

### Plugin Commands - Dynamic Light Creation

Create lights during gameplay without using event notes!
All commands use Event ID: 0 = Player, 1+ = Event ID on current map

### BASIC LIGHT COMMANDS
Add Light to Character
Add Pulsate Light to Character
Add Flicker Light to Character
Add Flashlight to Character
Add Phase Light to Character
Add Fire Light to Character
Add Beam Light to Character

Each command shows parameter fields - just fill them in!
Much easier than remembering syntax!

### CUSTOM LIGHT COMMAND
Add Custom Light to Character
- Event ID: Which character gets the light
- Custom Light Name: Name from your Plugin Parameters
- Light ID: Base ID (sub-lights use sequential IDs)

### MANAGEMENT COMMANDS
Remove Light from Character
- Removes a specific light by ID

Remove All Lights from Character
- Clears all dynamic lights from a character

TurnOnLight / TurnOffLight
- Toggle any light by ID (works for both static and dynamic lights)

### TRACKING COMMANDS (Beam)
Set Beam Target Player - Makes a beam track the player
Set Beam Target Event - Makes a beam track a specific event
Clear Beam Target - Stops beam tracking

### TRACKING COMMANDS (Flashlight)
Set Flashlight Target Player - Makes flashlight track the player
Set Flashlight Target Event - Makes flashlight track a specific event
Clear Flashlight Target - Stops flashlight tracking

### Usage Examples

### EXAMPLE 1: Torch on the Wall (Event Note)
In the event note box: flicker 280 #FF8800 90 1

This creates a flickering orange torch light with:
- 280 pixel radius
- Orange color
- Flickers every 90 frames
- ID 1 (use TurnOnLight/TurnOffLight with ID 1)

### EXAMPLE 2: Police Car Siren (Event Note)
In the event note box: phase 350 15 #0000FF #FF0000 2

This creates a red/blue flashing light:
- 350 pixel radius
- Changes color every 15 frames (fast!)
- Cycles between blue and red
- ID 2

### EXAMPLE 3: Player Holding Lantern (Plugin Parameters)
In Plugin Parameters > Player Light Settings:
- Enable: true
- Light Type: light
- Light ID: 999
- Light Settings > Radius: 400
- Light Settings > Color: #FFDD88
- Light Settings > Offset Y: -10

In events, use plugin commands:
- TurnOnLight (ID: 999) when player gets lantern
- TurnOffLight (ID: 999) when player loses lantern

### EXAMPLE 4: Dynamic Flashlight (Plugin Command)
Plugin Command: Add Flashlight to Character
- Event ID: 0 (player)
- Light ID: 50
- Width: 8
- Length: 12
- Color: #FFFFFF
- Offset X: 0
- Offset Y: 0

Then use: Set Flashlight Target Player (ID: 50)
Now an enemy's flashlight will always point at the player!

### EXAMPLE 5: Rotating Disco Ball (Event Note)
In event note: beam 40 300 0.8 30 12 3 #FF0000 #00FF00 #0000FF 3

This creates a spinning multi-colored disco effect:
- 40 pixel wide beams
- 300 pixel long beams
- 80% opacity
- Changes colors every 30 frames
- 12 beams in a circle
- Spins 3 degrees per frame
- Cycles through red, green, blue
- ID 3

### EXAMPLE 6: Campfire (Custom Light)
In Plugin Parameters > Custom Light Types:
- Name: Campfire
- Fire Lights: Add one entry
- Radius: 250
- Color: #FF6600
- Flicker Speed: 2.5
- Min Alpha: 0.6
- Max Alpha: 0.95
- Offset Y: -20
- Light Lights: Add one entry
- Radius: 300
- Color: #FFAA44
- Offset Y: -20

In event note: Campfire 1
Both lights apply at once for a realistic campfire!

Or use Plugin Command: Add Custom Light to Character
- Event ID: 5
- Custom Light Name: Campfire
- Light ID: 100
This adds the campfire to event 5 (sub-lights use IDs 100 and 101)

### Tips and Best Practices

### COLOR CODES
- Use hex color codes: #RRGGBB
- Common colors: #FFFFFF (white), #FF0000 (red), #00FF00 (green),
#0000FF (blue), #FFFF00 (yellow), #FF00FF (magenta), #00FFFF (cyan)
- Warm light: #FFDD88 (candle), #FF8800 (torch), #FF6600 (fire)
- Cool light: #88CCFF (moonlight), #AAAAFF (magic)
- Use color picker tools online for perfect colors!

LIGHT IDs:
- Each light needs a unique ID
- Use IDs consistently: 1-100 for static lights, 101-200 for dynamic, etc.
- Player light default ID: 999
- Use TurnOnLight/TurnOffLight commands to toggle lights by ID

### PERFORMANCE
- More lights = more processing
- Use Light Buffer parameter to control when lights render
- Beam lights are more intensive than simple lights
- Test on your target hardware!

### OFFSETS
- Offset X/Y moves light from event center
- Positive X = right, Negative X = left
- Positive Y = down, Negative Y = up
- Use for lights on walls, ceiling fixtures, etc.
- Example: offsetY -30 for ceiling light

### DARKNESS
- Use "Change Screen Color Tone" event command with negative RGB values
- Example: R:-255, G:-255, B:-255 for pure darkness
- Lights will "cut through" the darkness
- Adjust "Darkness Gamma" parameter for darkness intensity

### TRACKING
- Beam and Flashlight can track player or events
- Great for searchlights, enemy vision cones, spotlights
- Set target with plugin commands
- Clear target to return to normal direction-based rotation

### CUSTOM LIGHTS
- Perfect for reusable complex effects
- Combine multiple light types for unique effects
- Name them descriptively: "Campfire", "StreetLamp", "MagicOrb"
- Build a library of lights for your game!

### Notes

- Ensure unique IDs for each light to avoid conflicts
- Lights are visible only when their containing event is visible
- Dynamic lights (from plugin commands) persist until removed
- Event note lights are recreated when events reset
- Adjust lightBuffer and darknessGamma parameters to fine-tune performance
- All lights use additive blending for realistic light overlapping

### Support

For support, updates, and more plugins, visit:
https://psychronic.itch.io

### Changelog

Version 1.3.0:
- Added player light configuration
- Added plugin commands for dynamically creating lights
- Added plugin command to apply custom lights to characters
- No more syntax memorization needed!

Version 1.2.0:
- Redesigned plugin parameters for easier custom light creation
- Separated parameters by light type for clarity
- No more manual syntax typing required

Version 1.1.0:
- Added support for Custom Light Types.
- Enhanced documentation.

Version 1.0.0:
- Initial release.

## Source

This standalone repository is generated from the latest PSYCHRONIC plugin source in the RPG Reactor Complex template.

## License

MIT. See `LICENSE`.
