## Installing with a Package Manager

### Ubuntu Zesty (17.04), Debian Stretch (9) or newer

1. Make sure that the `universe` (for Ubuntu) or `contrib` (for Debian) repository is enabled (see [how-to for Ubuntu](https://askubuntu.com/questions/148638/how-do-i-enable-the-universe-repository) or [Debian docs](https://wiki.debian.org/SourcesList#Component))
2. Install `fonts-firacode` package either by executing `sudo apt install fonts-firacode` in the terminal or via GUI tool (like “Software Center”)

### Arch Linux

FiraCode is now in official Arch Linux community repository!

```bash
$ sudo pacman -S otf-fira-code ttf-fira-code
```
Several variants of Fira Code package is available in the AUR: [otf-fira-code](https://aur.archlinux.org/packages/otf-fira-code/), [ttf-fira-code](https://aur.archlinux.org/packages/ttf-fira-code/), [otf-fira-code-git](https://aur.archlinux.org/packages/otf-fira-code-git/).

### Gentoo

```bash
emerge -av media-fonts/fira-code
```

## Manual Installation

With most desktop-oriented distributions, double-clicking each font file in the ttf folder and selecting “Install font” should be enough. If it isn’t, create and run download_and_install.sh script:

```bash
#!/bin/bash

fonts_dir="~/.local/share/fonts"
if [ ! -d ${fonts_dir} ]; then
    echo "mkdir -p $fonts_dir"
    mkdir -p ${fonts_dir}
else
    echo "Found fonts dir $fonts_dir"
fi

for type in Bold Light Medium Regular Retina; do
    file_path="~/.local/share/fonts/FiraCode-${type}.ttf"
    file_url="https://github.com/tonsky/FiraCode/blob/master/distr/ttf/FiraCode-${type}.ttf?raw=true"
    if [ ! -e ${file_path} ]; then
        echo "wget -O $file_path $file_url"
        wget -O ${file_path} ${file_url}
    else
	echo "Found existing file $file_path"
    fi;
done

echo "fc-cache -f"
fc-cache -f
```


[More details](https://github.com/tonsky/FiraCode/issues/4)