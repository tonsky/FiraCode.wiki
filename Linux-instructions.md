With most desktop-oriented distributions, double-clicking the font file should be enough. If it isn’t (e.g., xubuntu), try this:

1. `mkdir ~/.local/share/fonts`
2. Put font files in that directory.
3. `fc-cache -f`

[More details](https://github.com/tonsky/FiraCode/issues/4)