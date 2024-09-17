## macOS

In the [downloaded TTF folder](https://github.com/tonsky/FiraCode/releases):

1. Select all font files
1. Right click and select `Open` (alternatively `Open With Font Book`)
1. Select "Install Font"

*or*

- Use [brew](http://brew.sh) and [cask](https://caskroom.github.io): 

  *Not officially supported, might install outdated version*
  ```bash
  brew install font-fira-code
  ```

## Linux

- Install a package available for your distribution following [the instructions](https://github.com/tonsky/FiraCode/wiki/Linux-instructions#installing-with-a-package-manager)

*or*

- In the ttf folder double-click each font file and click “Install font”; see [“Manual Installation”](https://github.com/tonsky/FiraCode/wiki/Linux-instructions#manual-installation) if double-clicking doesn't work


## FreeBSD

- Using pkg(8): `pkg install firacode`

*or*

- Using ports: `cd /usr/ports/x11-fonts/firacode && make install clean`

## Windows

- Download the latest font zip file [Fira_Code_v6.2.zip](https://github.com/tonsky/FiraCode/releases/download/6.2/Fira_Code_v6.2.zip)
- Windows 10: unzip it into real folder
- Windows 10: "Unblock" each font file before installing (Right-click each font file -> Properties -> check Unblock next to Security at the bottom of the General tab -> Click OK) _Note: Skipping this step may cause the Fira Code fonts to intermittently stop working in VS Code, even though the fonts still appear in other programs._
- In the ttf folder, double-click each font file, click “Install font”; to install all at once, select all files, right-click, and choose “Install”

*or*

- Use [chocolatey](https://chocolatey.org): `choco install firacode`

- Use [scoop](https://github.com/lukesampson/scoop):

  *Run as administrator*
  ```
  scoop bucket add nerd-fonts
  scoop install firacode
  ```
