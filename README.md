# Easy Vaults

![Easy Vaults banner showing two linked vault cards](docs/vault-banner.svg)

Connect another vault or a local folder and work with its notes from the Obsidian File Explorer you already use. Each connection appears as a card. Opening a linked note takes you to the original file.

[Download Easy Vaults 0.2.0](https://github.com/Markewish/EasyVaults-Releases/releases/tag/0.2.0) · [File Explorer](#file-explorer) · [Compatibility and limits](#compatibility-and-limits)

> [!IMPORTANT]
> Easy Vaults runs in Obsidian Desktop for Windows on fixed local NTFS drives. The minimum Obsidian version is **1.15.1**. This release was verified on Obsidian **1.16.2**.

## What's new in 0.2.0

- Save connections for on-demand activation and pause several sources from Connections.
- Manage disconnects from the graph or File Explorer, with an option to keep the connection in Recovery.
- Compare unsaved drafts with the saved note, transfer blocks or selections, and save the result from the Markdown preview.
- Enable the optional Slate theme in Import settings.

See the [Recovery guide](docs/recovery-guide.md) for the comparison workflow and storage locations.

## File Explorer

| | Open a section |
| --- | --- |
| ↓ | [Install](#install) |
| ▸ | [Main · Connect a vault](#connect-a-vault) |
| ↳ | [Project Atlas · Work with files](#work-with-files) |
| ↳ | [Vault card · Appearance](#appearance) |
| ▸ | [Shared library · Resources](#resources) |
| ▸ | [Recovery · Disconnect and reinstall](#disconnect-and-reinstall) |

### Install

1. Download `main.js`, `manifest.json`, and `styles.css` from the [0.2.0 release](https://github.com/Markewish/EasyVaults-Releases/releases/tag/0.2.0).
2. Put the three files directly in `.obsidian/plugins/easy-vaults/` inside the vault. If you use a custom Obsidian configuration folder, use its `plugins/easy-vaults/` directory.
3. Open **Settings → Community plugins** and enable **Easy Vaults**.

To update, disable Easy Vaults, replace the three files, and enable it again. Keep `data.json` and the rest of the plugin folder. If you are updating from **0.1.2**, copy any unsaved draft text before disabling the plugin. That version keeps drafts in memory.

### Connect a vault

In **Main**, run **Easy Vaults: Connect Vault**. Select **Project Atlas** or use **Add another folder…**. Its card appears at the top of File Explorer.

Use **Connections → Outgoing** to see what you linked here, or **Incoming** to see which vaults link to the current one. **Open vault graph** opens a temporary board. Choose **Save as Canvas…** when you want to keep it as a file.

<details>
<summary>Show Connections in Obsidian</summary>
<p><img src="docs/connections.png" alt="Connections with Outgoing, Incoming, Recovery and Open vault graph"></p>
</details>

### Work with files

![Main opens the original note on D: through the Project Atlas connection](docs/linked-note.svg)

Expand **Project Atlas** and open a note. Edits go to the original file on D:. To change where a note or folder lives, drag it to the destination vault. For a cross-drive move, Easy Vaults checks the copy before removing the original. An existing destination stops the move.

In **Import settings**, choose individual settings or import a profile. Review the changes before applying them. Easy Vaults keeps a backup in its folder in the current vault and skips its own settings during import.

### Appearance

Adjust the card height, border, icon and accent in **Appearance**. The background has three layers, from bottom to top: base fill, image and pattern. The base and pattern support a solid color or a gradient. Use the File Explorer preview to see the result, then save the look as a preset if you want to reuse it.

<details>
<summary>Show the card preview and background controls</summary>
<p><img src="docs/appearance.png" alt="Appearance with the File Explorer card preview"></p>
<p><img src="docs/card-background.png" alt="Background layers and pattern controls"></p>
</details>

### Resources

Choose a local folder in **Resources**. Connect the same folder in a second vault to share presets, icons, patterns and backgrounds. Each vault still chooses its own default preset. Built-in resources have a lock. You can rename or remove your own items. Removing a shared preset leaves the cards that already use it as they are.

If both Recovery copies and your Easy Vaults settings are gone, choose the same resource folder again. Easy Vaults can offer to restore the shared default that this vault saved in the library. A vault whose path has changed may need to select its preset again.

<details>
<summary>Browse the Resource catalog</summary>
<p><strong>Presets</strong><br><img src="docs/catalog-presets.png" alt="Built-in and shared card presets"></p>
<p><strong>Icons</strong><br><img src="docs/catalog-icons.png" alt="Built-in and shared icons"></p>
<p><strong>Patterns</strong><br><img src="docs/catalog-patterns.png" alt="Built-in and shared patterns"></p>
<p><strong>Backgrounds</strong><br><img src="docs/catalog-backgrounds.png" alt="Built-in and shared background images"></p>
</details>

To reuse a custom background, connect the shared library and upload the image under **Background images**. Crop the part you want, apply it in **Appearance**, and save the card as a shared preset. Open the second vault, connect the same library, and select the preset there. **Resource examples** opens sample files for icons, patterns and backgrounds.

<details>
<summary>Show the crop editor</summary>
<p><img src="docs/resource-crop.png" alt="Background crop editor with aspect ratio and zoom controls"></p>
</details>

### Disconnect and reinstall

- Use **Manage connection…** to pause a source, disconnect and keep it in Recovery, or disconnect and forget it. Open tabs and unsaved edits are checked before detaching.
- **Before uninstalling**, open **Connections → Actions → Prepare for removal…** and choose the links to detach. Easy Vaults saves those connections for reinstall.
- **After reinstalling**, accept the startup check or open **Connections → Recovery → Check connections**. Review the saved entries and choose what to restore. Easy Vaults can also reopen the shared library if its original folder is accessible.
- **If the configuration is missing**, use **Find links** and check each detected Windows link against its target. This can recover the connection with default styling.

The separate **Recovery** tab covers local drafts, interrupted source changes and interrupted cross-drive moves. Use **Notifications** to choose which connection notices to show.

<details>
<summary>Show connection recovery</summary>
<p><img src="docs/recovery.png" alt="Connections Recovery with saved records and Windows link search"></p>
</details>

## Compatibility and limits

| Check | What to expect |
| --- | --- |
| Platform | Windows desktop and Obsidian 1.15.1 or later. macOS, Linux, Android and iOS are unsupported. |
| Storage | Both folders must be on accessible fixed local NTFS drives. Network shares, mapped network drives, removable volumes and FAT/exFAT are unsupported. |
| Source folders | Choose a folder outside the current vault. It must neither contain the current vault nor overlap an existing connection. Nested junctions and symbolic links in the source content tree are rejected. |
| Availability | The source drive must be available. Connections are local to one computer. |
| Editing in two windows | Two windows can write different versions of the same note. Easy Vaults can warn about overlapping open vaults. Edit a given note from one vault at a time. |
| Manual recovery | An unavailable or changed source, an occupied link path or a vault open in another window can require a manual check. Back up your notes and resource files separately. |

### Local file access and privacy

| Data | Where it lives or how it is used |
| --- | --- |
| Notes and attachments | In the source folder. Easy Vaults creates a Windows directory junction in the current vault so Obsidian can read and edit the originals. A move can modify the source and destination. |
| Registered vaults | Easy Vaults reads `%APPDATA%\Obsidian\obsidian.json` to list vaults and check for overlapping paths. |
| Imported settings | The plugin reads the selected vault's configuration and writes the approved changes to the current vault. The backup stays in the current plugin folder. |
| Shared resources | The plugin reads and writes assets in the local folder you select. A custom card background requires a connected and available library. |
| Shared default | Optionally stored in the selected library under `.easy-vaults-library/vault-defaults/`. The record contains the shared preset ID. Its filename uses a hash of the vault path, and the record does not include the path itself. |
| Recovery records | `<configDir>/easy-vaults-recovery/connections.json` and `%LOCALAPPDATA%\Easy Vaults`. Records contain absolute paths, including the library path if configured, and can be included in configuration backups. |
| Recovery drafts | `%LOCALAPPDATA%\Easy Vaults\recovery`. Drafts can contain note text. |

Easy Vaults runs locally, without an account, telemetry, a network service or file sync between devices.

### Source and releases

This public repository contains the documentation and installable builds. The source code is maintained in a separate private repository. Use the release page to download the plugin and verify its SHA-256 checksums.

### License

[MIT](LICENSE) © 2026 MarkTechArt.
