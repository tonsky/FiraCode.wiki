### Version 2016.2 and later

Proper support for ligatures was added in 2016.2 (incl. font compatibility & better performance). Enable in `Settings` → `Editor` → `Colors & Fonts` → `Font` → `Enable Font Ligatures`

### Prior to 2016.2

This should work for **Fira Code 1.102** and IntelliJ products **v. 15** and later (IDEA, PhpStorm, PyCharm, RubyMine, WebStorm, AppCode, CLion, DataGrip):

- Create `idea.properties` file (see [how and where](https://www.jetbrains.com/idea/help/file-idea-properties.html))
- Add this:
```
editor.enable.optional.ligatures=true
```
- Restart your IDE

_NOTE:_ IDEA support of ligatures is considered experimental. E.g. scroll performance may be very slow. It has been [reported here](https://youtrack.jetbrains.com/issue/IDEA-127539#comment=27-1267636)

_NOTE:_ There’s an issue on OS X when Fira Code Light is used instead of Regular weigth by default ([discussion](https://github.com/tonsky/FiraCode/issues/96#issuecomment-167119788)). To work around that, do not install Light weight at all. **(this is fixed in latest 16 EAP)** Also, installing TTF as opposed to OTF renders better with IntelliJ on the Mac.

_NOTE:_ For latest EAPs of JetBrains products, that file doesn’t matter without setting preference:
`Editor`→`Font`→[`Enable Font Ligatures`](https://confluence.jetbrains.com/display/IDEADEV/Support+for+Ligatures+in+Editor)