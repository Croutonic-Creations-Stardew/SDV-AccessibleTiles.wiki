# Explanation

The Object Tracker allows you to find objects in the world without any visuals, by using a screen reader. The backbone of this feature is the accessibility mod [Stardew Access](https://stardew-access.github.io/). Accessible Tiles gets it's screen reader and most of the tracked objects in the tracker utility directly from Stardew Access.

# Features

## Object Tracker Menu

The menu consists of a list of categories, all of which will contain at least one object.

### Menu Navigation

| Default Input Button | Description |
|---|---|
| `Left Control + Page Up` | Cycle Up Category |
| `Left Control + Page Down` | Cycle Down Category |
| `Page Up` | Cycle Up Object |
| `Page Down` | Cycle Down Object |
| `Tilde` | Toggle proximity sorting vs alphabetical |

### Menu Actions

| Default Input Button | Description |
|---|---|
| `Home` | Read info about the currently selected object. |
| `End` | Read info about the currently selected objects tile location.<br>Can be used to read info about the currently selected object with different verbosity |
| `Page Down` | Cycle Down Object |
| `Left Control + Home` | Move to the currently selected object using Auto Walking. |
| `Escape` | Manually stop Auto Walking. (Only active during auto walking) |

### Verbosity

Accessible Tiles allows you to customize exactly how the screen reader reads information about objects to you.

Once the config file has been generated, you can provide the fields `OTReadSelectedObjectText` and `OTReadSelectedObjectTileText` with a string that has placeholders in it to customize exactly what the screen reader says.

These are the placeholders you can use for these config options.

| Placeholder | Description |
|---|---|
| `{object}` | The name of the currently selected object |
| `{objectX}` | The X coordinate of the currently selected object |
| `{objectY}` | The Y coordinate of the currently selected object |
| `{playerX}` | The X coordinate of the player |
| `{playerY}` | The Y coordinate of the player |
| `{direction}` | The cardinal direction the object is from the player |
| `{distance}` | The distance in tiles the player is from the object |

## Default Config

```
{
  "GridMovementActive": true,
  "ToggleGridMovementKey": "I",
  "GridMovementOverrideKey": "LeftControl",
  "OTCycleUpCategory": "LeftControl + PageUp",
  "OTCycleDownCategory": "LeftControl + PageDown",
  "OTCycleUpObject": "PageUp",
  "OTCycleDownObject": "PageDown",
  "OTMoveToSelectedObject": "LeftControl + Home",
  "OTReadSelectedObject": "Home",
  "OTReadSelectedObjectTileLocation": "End",
  "OTCancelAutoWalking": "Escape",
  "OTSwitchSortingMode": "OemTilde",
  "OTReadSelectedObjectText": "{object} is at {objectX},{objectY}, player at {playerX},{playerY}",
  "OTReadSelectedObjectTileText": "{object} is at {objectX},{objectY}, player at {playerX},{playerY}"
}
```
