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

- Sets the collapsed panel width, padding, and gap.
- Adjusts tab, button, and workspace icon sizes.
- Adjusts tab, button, workspace-button, and pinned-tab section sizes.
- Optionally replaces the collapsed toolbar background color.
- Optionally hides the pinned-tab section separator.
- Keeps the expanded sidebar at its normal width.

## Modes

The **Enabled** dropdown has three states:

| Label | Preference value | Behavior |
| --- | --- | --- |
| Only in compact mode | `enabled` | Applies only while Zen is in compact mode. |
| Always when the sidebar is collapsed | `enabledwithoutcompact` | Applies whenever the sidebar is collapsed. |
| Disabled | `false` | Turns the styling off. |

## Settings

| Setting | Preference | Default |
| --- | --- | --- |
| Enabled | `mod.devdinc.collapsed-styling.enabled` | `enabledwithoutcompact` |
| Panel width | `mod.devdinc.collapsed-styling.panel-width` | `36px` |
| Padding size | `mod.devdinc.collapsed-styling.padding-size` | `4px` |
| Gap between elements | `mod.devdinc.collapsed-styling.gap` | `0px` |
| Tab icon size | `mod.devdinc.collapsed-styling.tab-icon-size` | `16px` |
| Button icon size | `mod.devdinc.collapsed-styling.button-icon-size` | `16px` |
| Workspace icon size | `mod.devdinc.collapsed-styling.workspace-icon-size` | `14px` |
| Tab height | `mod.devdinc.collapsed-styling.tab-height` | `36px` |
| Button height | `mod.devdinc.collapsed-styling.button-height` | `36px` |
| Workspace button height | `mod.devdinc.collapsed-styling.workspace-button-height` | `20px` |
| Enable custom background | `mod.devdinc.collapsed-styling.background.enabled` | `true` |
| Background color | `mod.devdinc.collapsed-styling.background` | `var(--zen-main-browser-background-toolbar)` |
| Disable pinned-tab section separator | `mod.devdinc.collapsed-styling.disable-pin-seperator` | `false` |

The preference key `disable-pin-seperator` keeps its historical spelling so existing installs keep working.

## Notes

- Built for [Zen Browser](https://zen-browser.app/).
- If settings do not seem to apply after installing, toggle the mod off and on in Sine to refresh its styles.
- If you rename the mod, update the `#theme-Collapsed-Toolbar-Size-Styling` selectors in `chrome.css` to match the new mod name.

## Contributing

Issues and pull requests are welcome. Please include your Zen Browser version and a short description of the problem when reporting a bug.

## License

[MIT](LICENSE) © devdinc
