Add `"editor.fontLigatures": true` to `settings.json`:

![](https://code.visualstudio.com/images/January_editor-ligatures.png)



To open `settings.json`, from the `File` menu choose `Preferences`, `Settings` or use keyboard shortcut <kbd>Ctrl</kbd>+<kbd>,</kbd>. Then paste the following lines and restart VS code:
```json
    "editor.fontFamily": "Fira Code",
    "editor.fontSize": 14,
    "editor.fontLigatures": true
```

If this doesn't work for you, wrap the "Fira Code" section with additional apostrophes like so:
```json
    "editor.fontFamily": "'Fira Code'",
    "editor.fontSize": 14,
    "editor.fontLigatures": true
```