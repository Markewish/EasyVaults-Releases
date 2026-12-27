# Recovery

Run **Easy Vaults: Recover an unsaved edit**. Select a draft and choose **Compare…**. The left column shows the note on disk. The right column shows the Recovery draft. Each column has its own Text/Preview switch.

- Click a changed block or use its transfer icon to take the entire block. Select text and use the floating action to take only that fragment. Click a line number and Shift-click another to select a range within a block.
- Use **Take all changes** in the Recovery draft header to apply the entire draft, including deletions. Undo individual transfers or undo all transfers before saving.
- The **Resolved text** switch swaps the editor and Markdown preview in the same panel. Review links and attachments, then choose **Save resolved text**. Saving is available from either mode.
- If a draft has no verifiable source, copy its text. Existing or newly changed note content is checked before Easy Vaults writes the result.
- **Ignore** keeps the draft for later. The Recovery tab also lists interrupted operations separately.

Drafts are stored locally under **%LOCALAPPDATA%\Easy Vaults\recovery**. Connection recovery is stored in the vault configuration folder and in local Easy Vaults data. Keep these files and the plugin's **data.json** when updating. They can contain note text or local paths.
