# Numpad Macro Manager

A lightweight **AutoHotkey-based macro and shortcut manager** that turns your keyboard **numpad into a programmable macro pad**.

When **NumLock is OFF**, numpad keys trigger custom actions defined in a configuration file.
When **NumLock is ON**, the numpad behaves normally.

The program is designed to be **simple, portable, and easily configurable without recompiling**.

---

## Features

* **Configurable keybinds via `config.txt`**
* **Multiple action types**

  * Launch applications
  * Open URLs
  * Execute keyboard macros
  * Switch audio output devices
* **NumLock layer system**

  * NumLock ON → normal numpad behavior
  * NumLock OFF → macro layer
* **Portable**

  * No installation required
  * Runs as a single executable
* **Modular audio switching**

  * Uses `SoundVolumeView` for fast and reliable device switching

---

## Folder Structure

```
NumpadMacro/
│
├── Macro.exe
├── config.txt
└── audio/
    └── SoundVolumeView.exe
```

---

## Requirements

* Windows 10 / Windows 11
* [AutoHotkey](https://www.autohotkey.com/) (only required for editing or recompiling the script)
* [SoundVolumeView](https://www.nirsoft.net/utils/sound_volume_view.html) for audio switching

Download **SoundVolumeView** and place `SoundVolumeView.exe` inside the `audio` folder.

---

## How It Works

The program reads keybindings from `config.txt` when it starts and dynamically assigns actions to numpad keys.

Example behavior:

| NumLock State | Behavior                  |
| ------------- | ------------------------- |
| ON            | Numpad functions normally |
| OFF           | Numpad executes macros    |

---

## Configuration

All keybindings are defined in `config.txt`.

### Format

```
Key|Type|Value
```

### Supported Types

| Type    | Description                        |
| ------- | ---------------------------------- |
| `audio` | Switch default audio output device |
| `app`   | Launch an application              |
| `url`   | Open a website                     |
| `macro` | Send keyboard input                |

---

### Example Configuration

```
; Audio Devices
Numpad0|audio|Speakers
Numpad1|audio|Headset

; Applications
Numpad4|app|notepad.exe
Numpad5|app|spotify:

; Website
Numpad6|url|https://www.youtube.com

; NVIDIA Overlay
Numpad7|macro|>!n
```

---

## Macro Syntax

Macros use **AutoHotkey SendInput syntax**.

Examples:

| Macro   | Action        |
| ------- | ------------- |
| `^c`    | Ctrl + C      |
| `^v`    | Ctrl + V      |
| `!f4`   | Alt + F4      |
| `>!n`   | Right Alt + N |
| `Hello` | Types text    |

Reference:
https://www.autohotkey.com/docs/v1/lib/Send.htm

---

## Audio Device Names

For `audio` actions, the device name must match the **Name column** in SoundVolumeView.

Example:

```
Numpad0|audio|Speakers
```

---

## Running the Program

1. Place all files in the same folder.
2. Edit `config.txt` with your desired keybindings.
3. Run `Macro.exe`.

No restart is required unless the configuration file changes.

---

## Customization

You can easily modify the behavior by editing:

* `config.txt` → change keybinds
* the AutoHotkey script → add new features

Examples of possible extensions:

* On-screen notifications
* Multiple macro layers
* Profiles (Gaming / Work)
* Config auto-reload
* GUI editor

---

## License

This project uses **NirSoft SoundVolumeView** for audio device switching.

Please review NirSoft licensing terms if redistributing the tool.

https://www.nirsoft.net/

---

## Author

Created as a lightweight **software alternative to a macro keypad or Stream Deck**, using only AutoHotkey and simple configuration files.
