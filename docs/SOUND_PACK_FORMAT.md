# Shooting Keyboard — Sound Pack Format Specification

This document details the file structure and schema for creating custom sound packs in Shooting Keyboard.

---

## Directory Structure

Sound packs are discovered in the following locations (in priority order; if two packs share the same `id`, the first discovered pack wins):
1. **User Directory**: `%AppData%/ShootingKeyboard/packs/<PackName>/`
2. **Executable `sound-packs` Directory**: `<AppDirectory>/sound-packs/<PackName>/`
3. **App Bundled Directory**: `<AppDirectory>/Resources/DefaultSounds/<PackName>/`

Each sound pack folder must contain a `pack.json` descriptor file along with the associated audio files (`.wav`, `.mp3`, or `.ogg`).

```text
MyCustomPack/
├── pack.json
├── primary_shot.wav
├── primary_shot_var1.wav
├── primary_shot_var2.wav
├── space_shot.wav
├── enter_explosion.wav
├── wasd_burst.wav
├── combo_tier1.wav
├── combo_tier2.wav
├── combo_tier3.wav
└── combo_tier4.wav
```

---

## `pack.json` Schema

```json
{
  "id": "unique-pack-id",
  "name": "Human Readable Pack Name",
  "author": "Creator Name",
  "description": "Short description of the theme and audio effects.",
  "defaults": {
    "volume": 0.8,
    "comboWindowMs": 400
  },
  "sounds": [
    {
      "id": "sound_id_1",
      "displayName": "Primary Shot",
      "file": "primary_shot.wav",
      "variants": ["primary_shot_var1.wav", "primary_shot_var2.wav"],
      "group": null,
      "volume": 1.0,
      "isComboVariant": false
    },
    {
      "id": "sound_id_space",
      "displayName": "Heavy Shotgun Blast",
      "file": "space_shot.wav",
      "group": "Space",
      "volume": 1.0,
      "isComboVariant": false
    },
    {
      "id": "sound_id_enter",
      "displayName": "Rocket Explosion",
      "file": "enter_explosion.wav",
      "group": "Enter",
      "volume": 1.0,
      "isComboVariant": false
    },
    {
      "id": "sound_id_combo1",
      "displayName": "Enhanced Fire (Tier 1)",
      "file": "combo_tier1.wav",
      "isComboVariant": true,
      "comboTier": 1
    }
  ]
}
```

### Schema Fields

- **Top-level**:
  - `id` *(string, required)*: Unique identifier for the pack (case-insensitive).
  - `name` *(string, required)*: Display name shown in the Sound Packs window and tray menu.
  - `author` *(string, optional)*: Pack creator name.
  - `description` *(string, optional)*: Short summary of the pack theme.
  - `defaults` *(object, optional)*: Pack-level defaults (`volume` from `0.0` to `1.0`, `comboWindowMs` from `50` to `2000`).
  - `sounds` *(array, required)*: Non-empty list of sound entry objects.
- **Sound entry (`sounds[]`)**:
  - `id` *(string, required)*: Unique sound identifier within the pack.
  - `file` *(string, required)*: Relative path (from the pack folder) or absolute path to the primary audio file.
  - `displayName` *(string, optional)*: Human-readable label shown in UI lists.
  - `variants` *(string[], optional)*: Additional audio file paths used as randomized playback variants.
  - `group` *(string or null, optional)*: Target key group name from the supported list below, or `null` for a general/default sound.
  - `volume` *(number, optional)*: Per-sound volume multiplier from `0.0` to `1.0` (defaults to `1.0`).
  - `isComboVariant` *(boolean, optional)*: Set to `true` when the entry is triggered by a typing combo tier.
  - `comboTier` *(integer, optional)*: Required to be `1`–`4` when `isComboVariant` is `true` (`0` otherwise).

---

## Supported Key Groups

When assigning sound entries to logical groups in `group`, use any of the standard logical group names:

| Group Name | Affected Keys |
|---|---|
| `Letters` | Alphabetical keys A-Z (excluding WASD) |
| `WASD` | W, A, S, D |
| `Numbers` | Numeric keys 0-9 |
| `Arrows` | Up, Down, Left, Right arrows |
| `FKeys` | Function keys F1 through F24 |
| `Space` | Spacebar key |
| `Enter` | Enter / Return key |
| `Modifiers` | Shift, Ctrl, Alt, Windows keys |
| `Navigation` | Insert, Delete, Home, End, PageUp, PageDown |
| `Numpad` | Numeric keypad keys |
| `Punctuation` | Punctuation and symbols |

---

## Audio Recommendations

- **Format**: 44.1 kHz, 16-bit PCM WAV (or standard MP3)
- **Channels**: Mono or Stereo (stereo recommended for immersive effects)
- **Duration**: 80ms – 400ms for regular keystrokes; up to 800ms for Enter/Space explosions
- **Attack/Transient**: Sharp attack (< 5ms) for imperceptible latency
