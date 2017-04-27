There's no straightforward way to enable font ligatures in RStudio even if it's supposed to support them. Use the following workaround to enable font ligatures:

1. Close RStudio
2. Open <samp>[RStudio dir]/www/index.html</samp>
3. Add following code between `<body>` and `</body>`:

    ```html
    <style>*{text-rendering: optimizeLegibility;}</style>
    ```

4. Restart RStudio

Source: [How to enable font ligatures in Rstudio?](https://stackoverflow.com/questions/34548194/rstudio-how-to-enable-font-ligatures-in-rstudio/34714296#34714296)