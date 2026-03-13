# Camera

## Position

Set the camera position directly using these fields:

| Field | Description |
|-------|-------------|
| X | Camera X position |
| Y | Camera Y position (vertical) |
| Z | Camera Z position |
| Yaw | Camera horizontal rotation |
| Roll | Camera roll rotation |
| Pitch | Camera vertical rotation |

Press **Update** to apply the entered values. All fields support equations (e.g. `100 + 50`, `pi deg`, `sqrt`).

## Entity Anchor

Anchors the camera to follow a specific entity. Enter an entity name — vague matching is supported, so partial names will work.

## Collision

Toggles camera collision on/off. When disabled, the camera can pass through walls and terrain.

## Distance

| Field | Description |
|-------|-------------|
| Current | The current camera follow distance |
| Min | Minimum allowed zoom distance |
| Max | Maximum allowed zoom distance |

Press **Set** to apply. Supports equations in all fields.

## Utils

| Button | Description |
|--------|-------------|
| Populate | Reads the current camera values and fills them into the position fields |
| Copy Cam Pos | Copies the current camera position to clipboard |

## Equation Support

All numeric input fields support mathematical expressions:

- Arithmetic: `+`, `-`, `*`, `/`, `//`, `**`, `mod`
- Functions: `sqrt`, `abs`, `floor`, `ceil`, `sin`, `cos`, `tan`
- Conversions: `deg` (radians→degrees), `rad` (degrees→radians)
- Constants: `pi`, `tau`, `e`

Example: entering `360 rad` converts 360 degrees to radians.