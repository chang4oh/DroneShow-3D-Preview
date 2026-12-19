# DroneShow 3D Preview

A browser-based 3D viewer for drone-show trajectories. Load a CSV or JSON file to inspect drone positions, LED colors, motion, and separation over time.

## Files

| File | Description |
| --- | --- |
| `index (2).html` | Standalone HTML viewer. |
| `sample_drone_show.csv` | Example trajectory for nine drones over 12 seconds. |

## Quick Start

1. Download `index (2).html` and `sample_drone_show.csv` into the same folder.
2. Open `index (2).html` in a modern browser.
3. Click **Open** (or drag and drop the CSV onto the page).
4. Select `sample_drone_show.csv`, then press **Play** (`Space`).
5. Use the **Front**, **Top**, and **Right** camera presets to inspect the formation.

No installation or server is needed for manual file loading.

## Input Formats

### CSV

One row per drone per timestamp, with this exact header:

```csv
drone_id,t,x,y,z,r,g,b
1,0.00,0.00,0.00,0.12,0,0,0
1,0.10,0.00,0.00,0.16,0,120,255
2,0.00,0.80,0.00,0.12,0,0,0
2,0.10,0.80,0.00,0.16,0,120,255
```

- `drone_id`: numeric drone identifier
- `t`: time in seconds
- `x`, `y`, `z`: position in meters (`z` is up)
- `r`, `g`, `b`: red, green, and blue light values (0–255)

Keep timestamps ordered or sortable for each drone. For reliable playback, use the same timestamps and number of samples for every drone.

### JSON

```json
{
  "drones": [
    {
      "id": 1,
      "waypoints": [
        { "t": 0, "x": 0, "y": 0, "z": 0.12, "color": [0, 0, 0] },
        { "t": 1, "x": 0, "y": 0, "z": 1.0, "color": [0, 120, 255] }
      ]
    }
  ]
}
```

The JSON parser expects a top-level `drones` array, each containing an `id` and `waypoints`; every waypoint needs `t`, `x`, `y`, `z`, and `color` (RGB array).

## Viewer Features

- **3D camera:** perspective/orthographic views; orbit, pan, zoom, and focus on the fleet.
- **Playback:** play/pause, scrub, frame stepping, playback speed, and looping.
- **Visualization:** ground grid, LED glow, drone IDs, past trails, and future paths.
- **Inspection:** live fleet statistics, drone selection, follow-camera mode, and separation display.
- **Export:** use **Shot** to save a screenshot.

### Useful Controls

| Control | Action |
| --- | --- |
| `Space` | Play / pause |
| `←` / `→` | Step one frame |
| `Shift` + `←` / `→` | Step ten frames |
| `Home` / `End` | Jump to start / end |
| `1` / `3` / `7` (numpad) | Front / Right / Top view |
| Mouse wheel | Zoom |
| Middle-mouse drag | Orbit |
| Right-mouse drag | Pan |
| `0` | Frame all drones |
| `Esc` | Stop following a drone |

## Example Show

`sample_drone_show.csv` provides a simple nine-drone test sequence with takeoff, illuminated character formations, and descent. It is intended to exercise the viewer's timeline, colors, camera controls, and motion display.

## Limitations

This viewer **visualizes supplied trajectories**; it does not simulate drone physics, generate collision-free flight plans, or send commands to real drones. Separation indicators are visualization aids, not physical safety certification. Do not use the sample trajectory as a validated plan for flying Crazyflie drones.
