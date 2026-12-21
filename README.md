# Marat Gad Islands

A light and dark theme for Obsidian. The active tab joins the editor, while the file explorer, graph and outline sit in separate rounded panels. Warm headings and a brief highlight help you find your place after jumping to a section.

**[Download 2.1.1 (ZIP)](https://github.com/Gajimuradov/obsidian-islands/releases/download/2.1.1/Marat-Gad-Islands-2.1.1.zip)** · [Русская версия](README.ru.md) · [Settings](#settings) · [Release notes](https://github.com/Gajimuradov/obsidian-islands/releases/tag/2.1.1)

| Dark | Light |
| :---: | :---: |
| [![Dark mode with a route table, local graph and outline](screenshots/dark.jpg)](screenshots/dark.jpg) | [![Light mode with the same note and navigation panels](screenshots/light.jpg)](screenshots/light.jpg) |

Open either screenshot for a closer look. Both show the desktop layout in Obsidian 1.15.1 on macOS. On mobile, the theme keeps the native pane layout and skips desktop edge lighting.

## Install from GitHub

**Want the 13 new animations?** They are on `main` and are not included in the 2.1.1 release. Download the [source ZIP](https://github.com/Gajimuradov/obsidian-islands/archive/refs/heads/main.zip), extract it and copy only `theme.css` and `manifest.json` into the **Marat Gad Islands** folder shown below. Create the folder if needed.

**For the stable release**, follow these steps.

1. Download [Marat-Gad-Islands-2.1.1.zip](https://github.com/Gajimuradov/obsidian-islands/releases/download/2.1.1/Marat-Gad-Islands-2.1.1.zip) and extract it.
2. In your vault, open **Settings → Appearance** and click the folder icon next to **Themes**.
3. Copy the extracted **Marat Gad Islands** folder into the themes folder.
4. Select **Marat Gad Islands** in **Appearance**. Choose **Light**, **Dark** or **Adapt to system** as the base color scheme.

If you prefer the two standalone release files, place them directly in this folder.

```text
.obsidian/themes/Marat Gad Islands/
├── manifest.json
└── theme.css
```

### Updating from Islands 2.1.0 or earlier

This project was previously distributed as **Islands**. Install it under the new name and select **Marat Gad Islands**. The Style Settings identifiers are unchanged. Keep your old folder until you have checked your settings and saved any CSS edits. A separate theme named Islands exists in the community directory.

For subsequent manual updates, replace both files in the **Marat Gad Islands** folder.

## Settings

No plugins are required. For more control, install and enable [Style Settings](https://github.com/mgmeyers/obsidian-style-settings), then open **Style Settings → Marat Gad Islands**.

| Section | Controls |
| --- | --- |
| Color and layout | Blue, mint or custom accents for each mode, density, corner radius, gaps and glow intensity |
| Notes and navigation | Note path, file and folder icons, colored headings and current line highlight |
| Light and motion | Motion mode, speed, 20 independent effects, Aurora and icon glow |

For custom colors, set **Accent** to **Custom**. The theme adjusts the brightness of custom accents for contrast against each background.

### Motion

Open **Style Settings → Marat Gad Islands → Light and motion**. The first seven switches are available in 2.1.1. The version on `main` adds 13 more in three expandable groups. All 20 effects are enabled by default.

| Action | Feedback |
| --- | --- |
| Switch tabs | A short glint across the top of the selected tab |
| Expand a folder | The arrow turns and files fade in |
| Focus a pane | The edge of the active pane lights up briefly |
| Select a file | The row fills with the accent color |
| Press a button or flip a switch | The button compresses slightly or the switch slides |
| Hover over a link or focus it with Tab | An underline grows from left to right |
| Jump from the Outline or follow a heading link | The target heading lights up in reading view and in the editor |

#### Navigation and notes

| Action | Feedback |
| --- | --- |
| Hover over a toolbar icon | The icon rises slightly. **Icon glow** controls the halo separately. |
| Open a new tab | The label expands into place without shifting adjacent tabs. |
| Open a note | A new reading or editing view fades in. Reusing the same view may skip the fade. |
| Complete a task | The checkmark pops and the strikethrough fades in. |
| Fold a section or list | The arrow turns and the folded heading briefly lights up. Nested lists in reading view animate their height where supported. Obsidian hides heading contents immediately. |
| Select text | Selection fades in as the editor draws it, or when you release the mouse in reading view. |

#### Menus, search and colors

| Action | Feedback |
| --- | --- |
| Open a context menu | Obsidian menus expand from a corner. To see the effect on macOS, turn off native menus under **Settings → Interface**. |
| Search the vault | New results fade in. |
| Switch between light and dark | A brief tint fades away over the new colors, keeping text readable. |

#### Island effects

| Switch | Feedback |
| --- | --- |
| **Aurora Focus** | A glint travels once around the newly focused pane, independently of the continuous **Aurora** effect. |
| **Liquid Selection** | The highlight slides between rows in the quick switcher, file explorer and other lists. Older versions without CSS anchor positioning use a color fade. |
| **Glass Ripple** | A ring spreads from the center of the button when you release it. |
| **Island Lift** | The active pane casts a deeper shadow. |

The pane effects and moving row highlight are desktop features.

#### Mode and speed

**Full** enables spring effects and moving Aurora highlights. **Subtle** softens transitions, keeps Aurora still and replaces moving row highlights with a color fade. **Off** disables theme animations. Obsidian may still animate native controls.

Speed ranges from 50% to 175% in 5% steps. At 50%, transitions take twice as long as at the default 100%. The system preference for reduced motion takes precedence.

## Credits and license

The panel layout was inspired by [VS Code Islands](https://github.com/jotmaster/vscode-islands). Marat Gad Islands is an independent community project, distributed under the [MIT License](LICENSE).
