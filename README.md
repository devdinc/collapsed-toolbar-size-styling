# Collapsed Toolbar Size Styling

[![Sine mod](https://img.shields.io/badge/Sine-mod-blue)](https://github.com/CosmoCreeper/Sine)
[![Zen Browser](https://img.shields.io/badge/Zen%20Browser-mod-teal)](https://zen-browser.app/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A Sine mod for Zen Browser that resizes and restyles the collapsed sidebar and toolbar.

![Collapsed sidebar size comparison: Zen default, Fit, and Petite](image.png)

## Installation

### Via Sine (recommended)

1. Open Zen Browser and go to **Settings → Sine Mods**.
2. Paste this repository URL into the install field:

   ```text
   https://github.com/devdinc/collapsed-toolbar-size-styling
   ```

3. Click **Install**.

### Manual

Copy `chrome.css`, `preferences.json`, `theme.json`, `image.png`, and `README.md` into:

```text
<Zen profile>/chrome/sine-mods/collapsed-toolbar-size-styling/
```

## Features

- Ships with **Fit**, **Petite**, and **Zen Default (Fattie)** size presets, plus a **Custom** mode.
- Sets the collapsed panel width, padding, and gap.
- Adjusts tab, button, and workspace icon sizes.
- Adjusts tab, button, workspace-button, and pinned-tab section sizes.
- Optionally moves pinned tabs to the bottom of the workspace.
- Optionally hides the workspace indicator.
- Optionally replaces the collapsed toolbar background color, opacity, and corner radius.
- Optionally hides the pinned-tab section separator.
- Optionally hides the vertical new-tab button.
- Keeps the expanded sidebar at its normal width.
- Keeps a configurable gap (default 4px) between the collapsed toolbar and the window edge in compact mode, plus a configurable top margin (default 0px).

## Modes

The **Enabled** dropdown has three states:

| Label | Preference value | Behavior |
| --- | --- | --- |
| Only in compact mode | `enabled` | Applies only while Zen is in compact mode. |
| Always when the sidebar is collapsed | `enabledwithoutcompact` | Applies whenever the sidebar is collapsed. |
| Disabled | `false` | Turns the styling off. |

## Size presets

Choose a preset from the **Size preset** dropdown. The individual size settings are only shown when **Custom** is selected.

| Preset | Behavior |
| --- | --- |
| **None (untouched Zen)** | Skips the mod's base styling and sizing rules, leaving Zen's default collapsed styling untouched. The optional sidebar tweaks still follow their checkboxes. |
| **Fit** (default) | Mod default compact sizing. |
| **Petite** | Compact sizing matching the screenshot. |
| **Zen Default (Fattie)** | Applies Zen's stock size values through the mod's layout rules. |
| **Custom** | Uses the individual size settings below. |

| Preset | Panel width | Padding | Gap | Tab icon | Button icon | Workspace icon | Tab height | Button height | Workspace button height |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Fit** (default) | `36px` | `4px` | `0px` | `16px` | `16px` | `14px` | `36px` | `36px` | `20px` |
| **Petite** | `22px` | `2px` | `0px` | `10px` | `10px` | `10px` | `24px` | `36px` | `20px` |
| **Zen Default (Fattie)** | `66px` | `8px` | `8px` | `16px` | `16px` | `14px` | `40px` | `40px` | `28px` |
| **Custom** | user-defined | user-defined | user-defined | user-defined | user-defined | user-defined | user-defined | user-defined | user-defined |

## Settings

| Setting | Preference | Default |
| --- | --- | --- |
| Enabled | `mod.devdinc.collapsed-styling.enabled` | `enabledwithoutcompact` |
| Size preset | `mod.devdinc.collapsed-styling.preset` | `fit` |
| Panel width | `mod.devdinc.collapsed-styling.panel-width` | `36px` |
| Padding size | `mod.devdinc.collapsed-styling.padding-size` | `4px` |
| Gap between elements | `mod.devdinc.collapsed-styling.gap` | `0px` |
| Tab icon size | `mod.devdinc.collapsed-styling.tab-icon-size` | `16px` |
| Button icon size | `mod.devdinc.collapsed-styling.button-icon-size` | `16px` |
| Workspace icon size | `mod.devdinc.collapsed-styling.workspace-icon-size` | `14px` |
| Tab height | `mod.devdinc.collapsed-styling.tab-height` | `36px` |
| Button height | `mod.devdinc.collapsed-styling.button-height` | `36px` |
| Workspace button height | `mod.devdinc.collapsed-styling.workspace-button-height` | `20px` |
| Compact mode edge margin | `mod.devdinc.collapsed-styling.compact-margin` | `4px` |
| Compact mode top margin | `mod.devdinc.collapsed-styling.top-margin` | `0px` |
| Move pinned tabs to bottom | `mod.devdinc.collapsed-styling.pinned-at-bottom` | `true` |
| Hide workspace indicator | `mod.devdinc.collapsed-styling.hide-workspace-indicator` | `true` |
| Enable custom background | `mod.devdinc.collapsed-styling.background.enabled` | `true` |
| Background color | `mod.devdinc.collapsed-styling.background` | `var(--zen-main-browser-background-toolbar)` |
| Background opacity | `mod.devdinc.collapsed-styling.background.opacity` | `1` |
| Collapsed toolbar corner radius | `mod.devdinc.collapsed-styling.background.radius` | `0px` |
| Disable pinned-tab section separator | `mod.devdinc.collapsed-styling.disable-pin-seperator` | `false` |
| Hide vertical new-tab button | `mod.devdinc.collapsed-styling.hide-newtab-button` | `true` |

The preference key `disable-pin-seperator` keeps its historical spelling so existing installs keep working.

The individual size preferences are only used when **Size preset** is set to **Custom**. The edge margin, top margin, corner radius, and new-tab button toggle apply independently of the selected size preset. Background opacity only applies while **Enable custom background** is on.

Upgrading from an earlier version? Your saved individual size values are kept. Choose **Petite** for the compact values used in the screenshot, or choose **Custom** to keep using your own values.

## Notes

- Built for [Zen Browser](https://zen-browser.app/).
- If settings do not seem to apply after installing, toggle the mod off and on in Sine to refresh its styles.
- If you rename the mod, update the `#theme-Collapsed-Toolbar-Size-Styling` selectors in `chrome.css` to match the new mod name.

## Contributing

Issues and pull requests are welcome. Please include your Zen Browser version and a short description of the problem when reporting a bug.

## License

[MIT](LICENSE) © devdinc
