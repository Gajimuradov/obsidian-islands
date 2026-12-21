# Marat Gad Islands

A light and dark theme for Obsidian. The active tab joins the editor, while the file explorer, graph and outline sit in separate rounded panels. Warm headings and a brief highlight help you find your place after jumping to a section.

**[Download 2.1.1 (ZIP)](https://github.com/Gajimuradov/obsidian-islands/releases/download/2.1.1/Marat-Gad-Islands-2.1.1.zip)** · [Русская версия](README.ru.md) · [Settings](#settings) · [Release notes](https://github.com/Gajimuradov/obsidian-islands/releases/tag/2.1.1)

| Dark | Light |
| :---: | :---: |
| [![Dark mode with a route table, local graph and outline](screenshots/dark.jpg)](screenshots/dark.jpg) | [![Light mode with the same note and navigation panels](screenshots/light.jpg)](screenshots/light.jpg) |

Open either screenshot for a closer look. Both show the desktop layout in Obsidian 1.15.1 on macOS. On mobile, the theme keeps the native pane layout and skips desktop edge lighting.

## Install from GitHub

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
| Light and motion | Motion mode, speed, seven individual effects, Aurora and icon glow |

For custom colors, set **Accent** to **Custom**. The theme adjusts the brightness of custom accents for contrast against each background.

### Motion

Each of the seven effects has its own switch.

| Action | Feedback |
| --- | --- |
| Switch tabs | A short glint across the top of the selected tab |
| Expand a folder | The arrow turns and files fade in |
| Focus a pane | The edge of the active pane lights up briefly |
| Select a file | The row fills with the accent color |
| Press a button or flip a switch | The button compresses slightly or the switch slides |
| Hover over a link or focus it with Tab | An underline grows from left to right |
| Jump from the Outline or follow a heading link | The target heading lights up in reading view and in the editor |

**Full** enables spring effects and moving Aurora highlights. **Subtle** softens transitions and keeps Aurora still. **Off** disables theme animations. Obsidian may still animate native controls.

Speed ranges from 50% to 175% in 5% steps. At 50%, transitions take twice as long as at the default 100%. The system preference for reduced motion takes precedence.

## Credits and license

The panel layout was inspired by [VS Code Islands](https://github.com/jotmaster/vscode-islands). Marat Gad Islands is an independent community project, distributed under the [MIT License](LICENSE).
