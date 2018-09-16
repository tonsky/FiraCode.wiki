Add `"editor.fontLigatures": true` to `settings.json`:

![](https://code.visualstudio.com/images/January_editor-ligatures.png)



To open `settings.json`, from the `File` menu choose `Preferences`, `Settings` or use keyboard shortcut <kbd>Ctrl</kbd>+<kbd>,</kbd> (<kbd>Cmd</kbd>+<kbd>,</kbd> on Mac). Then paste the following lines and save the file.
```json
"editor.fontFamily": "Fira Code",
"editor.fontLigatures": true,
```

If this doesn't work for you, you can try:
1. restarting VS Code;
1. wrapping the "Fira Code" section with additional apostrophes:
    ```json
    "editor.fontFamily": "'Fira Code'",
    "editor.fontLigatures": true,
    ```
### Font weights
To achieve different weights add one of the following (verified on Mac):
```json
    "editor.fontWeight": "300" // Light
    "editor.fontWeight": "400" // Regular
    "editor.fontWeight": "500" // Medium
    "editor.fontWeight": "600" // Retina, Bold font must not be installed!
    "editor.fontWeight": "600" // Bold
```