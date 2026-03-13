# Flythroughs

Flythroughs are scripted camera movements. Write commands in the text editor, one per line, then click Execute.

Freecam is automatically enabled when a flythrough starts and disabled when it ends.

## Camera Commands

### glideto
Smoothly moves the camera from one position to another.
```
glideto x1 y1 z1 x2 y2 z2 yaw roll pitch time [focus_x focus_y focus_z]
```
- `x1 y1 z1` — Starting position
- `x2 y2 z2` — Ending position
- `yaw roll pitch` — Camera orientation
- `time` — Duration in seconds
- `focus_x focus_y focus_z` — (Optional) Point to look at during movement

### rotatingglideto
Camera movement with simultaneous rotation.
```
rotatingglideto x1 y1 z1 x2 y2 z2 time [pitch_deg roll_deg yaw_deg]
```
- `pitch_deg roll_deg yaw_deg` — Degrees of rotation during movement (default 0)

### orbit
Orbits the camera around a center point.
```
orbit x1 y1 z1 x2 y2 z2 degrees time
```
- `x1 y1 z1` — Camera starting position
- `x2 y2 z2` — Center point to orbit around
- `degrees` — Total degrees of rotation
- `time` — Duration in seconds

### lookat
Points the camera at a position.
```
lookat x y z
```

### setpos
Sets the camera position instantly.
```
setpos x y z
```

### setorient
Sets the camera orientation instantly.
```
setorient yaw roll pitch
```

## Web Source Commands

Load flythrough commands from a URL:

| Command | Description |
|---------|-------------|
| `webpage <url>` | Fetches commands from the URL and inserts them |
| `pull <url>` | Same as webpage |
| `embed <url>` | Same as webpage |

The fetched text is parsed as additional flythrough commands.

## Import / Export

- **Import** — Load a flythrough from a `.txt` file
- **Export** — Save the current flythrough to a `.txt` file