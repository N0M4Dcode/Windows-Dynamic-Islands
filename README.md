# Windows Dynamic Islands

### Less taskbar. More desktop.

**Current version: 0.0.9.3.4**

Transform the traditional Windows taskbar into independently animated glass islands, designed to complement your desktop rather than dominate it.

Windows Dynamic Islands combines a minimalist, modern appearance with the familiar functionality of the native Windows 11 taskbar.

---

## Showcase

### Minimal by design
When not in use, both islands collapse into subtle illuminated indicators, keeping your desktop clean and unobstructed.

<!-- Add screenshots/taskbar-collapsed.png here -->

### Reveal on demand
Hover over either island to reveal your applications or system tray through a smooth, curved expansion animation.

<!-- Add screenshots/taskbar-expanded.png here -->

### Your desktop. Your colours.
Personalise your islands with custom outline colours, adjustable opacity and animated glass reflections.

<!-- Add screenshots/liquid-glass.png here -->

---

## Features

### Dynamic Islands
- Independently animated application and system tray islands.
- Smooth expansion and collapse animations.
- Curved glass-inspired geometry.
- Minimal illuminated indicators when idle.
- Dynamic sizing based on native taskbar content.

### Native Windows Integration
- Genuine Windows application icons.
- Native system tray and notification controls.
- Existing application previews and context menus.
- No imitation taskbar icons or separate application launcher.

### Personalisation
- Automatic light and dark theme detection.
- Custom HEX outline colours.
- Independent idle and hovered outline opacity.
- Animated glass glare.
- Custom HEX glare colours.
- Adjustable glare speed and repeat intervals.
- Optional glare animation.

### Desktop Experience
- Multi-monitor support.
- Independent island behaviour.
- Fullscreen application and game detection.
- Experimental click-through support.

---

## Customisation

Open the Settings tab to personalise your islands.

| Setting | Description |
|---|---|
| Outline colour mode | Automatic theme detection or custom HEX |
| Custom outline colour | Your preferred outline colour |
| Idle outline opacity | Outline visibility while collapsed |
| Hovered outline opacity | Outline visibility while expanded |
| Animated glass glare | Enable or disable reflections |
| Glare colour | Custom reflection colour |
| Glare sweep duration | Speed of the travelling reflection |
| Glare repeat interval | Time between reflection starts |

### Colour presets

| Theme | Outline | Glare |
|---|---|---|
| Frosted Glass | `#FFFFFF` | `#FFFFFF` |
| Cosmic Purple | `#B794F6` | `#D580FF` |
| Glacier Blue | `#60A5FA` | `#BAE6FD` |
| Cyber Cyan | `#22D3EE` | `#A5F3FC` |
| Emerald Glass | `#34D399` | `#A7F3D0` |
| Sunset | `#FB923C` | `#FDE68A` |
| Rose Quartz | `#F472B6` | `#FBCFE8` |

Select Custom HEX mode before applying a custom outline colour.

### Animation timing

Animation timing is measured in milliseconds.

- 1000 ms = 1 second
- Lower sweep duration = faster reflection
- Higher sweep duration = slower reflection

For a balanced glass reflection, try a sweep duration
of 2500 ms and a repeat interval of 5000 ms.

---

## Recommended Configuration

- Disable Windows automatic taskbar hiding.
- Disable Windows 11 Taskbar Styler to avoid conflicts.
- Configure your preferred colours and animation timing.
- Enable experimental click-through support if required.

Windows Dynamic Islands is currently in active development.
Some behaviours may vary between Windows 11 builds and
multi-monitor configurations.

---

## Media Island

A third island shows compatible Windows media sessions, album artwork,
track and artist, playback controls, progress and an audio peak visualiser.
Choose Automatic, Lavender, KITT red, Ice cyan, Spotify green, Amber,
Pink, Electric blue or Custom HEX, with adjustable accent intensity.
The accent applies to the visualiser and progress, not the glass itself.

## Appearance and animations

Original, Liquid Glass inspired (60% default), Frosted and Solid styles.
Lighting: sweep, KITT, breathing, RGB spectrum, comet, dual scanner,
aurora, approximate edge comet or none. Adjust speed, intensity, trail,
colour, direction and synchronisation.

## Settings organisation

General, Taskbar Island, Tasktray Island, Media Island, Shared Appearance,
Animated Lighting and Advanced. Taskbar and tray have independent motion
settings. Appearance and lighting remain shared. Existing flat settings
may need to be re-entered after upgrading.

## Known limitations

Audio visualisation is peak-based, not FFT. Media hover expansion and
seeking are not implemented. Media may hide when space is insufficient.
Disable Windows auto-hide and the original Taskbar Styler. Taskbar auto-hide
when maximized in Never auto-hide mode is a tested companion configuration.

## Installation

Open Windhawk, create a local mod, replace its source with `windows-dynamic-islands.wh.cpp`, then compile and enable it. See the recommended configuration above.

See [CHANGELOG.md](CHANGELOG.md) for release history. Media control fixes require runtime verification.

## Development

Windows Dynamic Islands is an independent project developed
by N0M4Dcode, with a focus on modern desktop personalisation
and preserving native Windows functionality.

Feedback, suggestions and bug reports are welcome.

## Credits

**N0M4Dcode**
Windows Dynamic Islands design and development.

**m417z**
Original Windows 11 Taskbar Styler and underlying
XAML styling framework.

**Ramen Software**
Windhawk modding platform.

## Licence

Released under the GNU General Public License v3.0.

Based on Windows 11 Taskbar Styler 1.11.2.

---

**Windows Dynamic Islands — Less taskbar. More desktop.**
