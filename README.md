# VS Code Keybindings

Custom VS Code keybindings for macOS, paired with a compact HTML cheatsheet.

The goal is simple: keep a practical set of shortcuts that feels close to Sublime Text for day-to-day editing, navigation, and file management in VS Code.

## What's Included

- `vscode-keybindings.jsonc` contains the custom keyboard shortcut definitions.
- `vscode-cheatsheet.html` is a printable one-page shortcut reference for the most useful bindings.

## Install

1. Open VS Code.
2. Open the Command Palette with `Cmd+Shift+P`.
3. Run `Preferences: Open Keyboard Shortcuts (JSON)`.
4. Copy the contents of `vscode-keybindings.jsonc` into your keybindings file.
5. Save the file to apply the shortcuts.

If you already have personal bindings, merge them carefully instead of replacing the whole file.

## Customization

The keybindings file uses JSONC, so comments are allowed and the file is easy to tweak.

Common ways to customize it:

- Change any `key` value to match your preferred shortcut.
- Remove bindings you do not use or that conflict with existing workflows.
- Adjust `when` clauses to limit shortcuts to specific contexts such as the editor, explorer, or terminal.
- Keep the cheatsheet in sync if you change shortcuts that are already listed in the HTML reference.

For example, if a shortcut conflicts with a built-in command you want to keep, remove the custom binding or remap it to another key combination.

## Cheatsheet

Open `vscode-cheatsheet.html` in a browser to view the reference sheet.

It is designed to work both on screen and as a print-friendly one-page handout.

## Screenshot

The project includes a built HTML cheatsheet rather than a separate image asset. To preview it:

1. Open `vscode-cheatsheet.html` in your browser.
2. Use the browser's print preview if you want to check the final one-page layout.

If you want a static screenshot in the README later, capture the cheatsheet view and add an image file to the repository.