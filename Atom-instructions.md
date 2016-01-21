## Installation

`CTRL ,` to open 'Settings', 'Settings' in left-tab, scroll to 'Editor Settings', then quote `"Fira Code"`.
![quoted font name](https://cloud.githubusercontent.com/assets/1308419/12472464/b0dae1da-bfc5-11e5-9047-6d1bfd98c220.gif)

## Ligatures

To enable ligatures, Menu → Open your stylesheet and add `text-rendering` to `atom-text-editor`:

```
atom-text-editor {
  text-rendering: optimizeLegibility;
}
```

You’ll need Atom 1.1 or newer.

Beware that in some syntaxes **selected ligatures might not work**. This is usually a syntax parser/tokenization issue (e.g. `->` breaks into two symbols by JS/Ruby syntax highlighter). See issues [#63](https://github.com/tonsky/FiraCode/issues/63) and [#69](https://github.com/tonsky/FiraCode/issues/69)

To turn off ligatures inside of strings and regular expressions you can add this to your stylesheet:

```
atom-text-editor::shadow .string.quoted,
atom-text-editor::shadow .string.regexp {
  -webkit-font-feature-settings: "liga" off, "calt" off;
}
```

If there is any other place that you find you do not want to see ligatures, place your cursor on the location, hit `Ctrl+Alt+Shift+P` and add the bottom-most selector listed in the popup notification to the rule above.