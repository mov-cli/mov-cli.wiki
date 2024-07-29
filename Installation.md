**To install mov-cli** on your system you require a few things, a python interpreter, a media player and the optional requirement fzf. These have been linked on the readme. The steps below will guide you step by step on installing these.

> Third-party packages are available but they are ***third-party*** packages and some are currently ***experimental*** so if they break it's expected and we are not responsible unless it's our package (AUR package).
> 
> [![packaging_status](https://repology.org/badge/vertical-allrepos/mov-cli.svg?minversion=4.4.3)](https://repology.org/project/mov-cli/versions)

# 🪟 Windows
If you prefer a video tutorial, watch this [YouTube guide](https://youtu.be/Kj6e4dBkAcQ).

> [!NOTE]
> Ensure you have [scoop](https://scoop.sh/) installed on your system before proceeding.

1. Install the prerequisites.

Open your terminal and run the following commands:
```sh
scoop install git python
scoop bucket add extras
scoop install mpv fzf
```

2. Install mov-cli.

Use pip to install mov-cli:
```sh
pip install mov-cli -U
```

3. Then [install a plugin](https://github.com/mov-cli/mov-cli/wiki/Plugins#%EF%B8%8F-how-to-install-plugins) of your choice.

# 🐧 Linux
Installing mov-cli v4 on Linux is quite simple but not as straightforward at the moment on all distros and we currently do not offer distro packages. I'm going to assume you know a bit about your system or particular distro.

1. Install the prerequisites.

<details>
  <summary>Arch Linux</summary>

  ```sh
  sudo pacman -S fzf mpv
  ```
</details>

<details>
  <summary>Ubuntu / Debian</summary>

  ```sh
  sudo apt install fzf mpv 
  ```
</details>

<details>
  <summary>Fedora</summary>

  ```sh
  sudo dnf install fzf mpv
  ```
</details>

2. Install mov-cli.

Now this is where we hit a roadblock. You may notice that the command below will give you an error like ``error: externally-managed-environment`` or if you don't even have pip installed: ``pip: command not found``.
```
pip install mov-cli -U
```

This is because many major Linux distros have switched to [disabling pip](https://packaging.python.org/en/latest/specifications/externally-managed-environments/#externally-managed-environments) following [PEP 668](https://peps.python.org/pep-0668/) to save you from breaking your system. *(simply put)*

### How to fix?
To fix this it's recommended to install a tool that can manage your python packages externally a such as [pipx](https://pipx.pypa.io/stable/) or [poetry](https://python-poetry.org/). We're gonna be using pipx in this tutorial.

1. Install pipx from your package manager.

<details>
  <summary>Arch Linux</summary>

  ```sh
  sudo pacman -S python-pipx
  ```
</details>

<details>
  <summary>Ubuntu / Debian</summary>

  ```sh
  sudo apt install pipx
  ```
</details>

<details>
  <summary>Fedora</summary>

  ```sh
  sudo dnf install pipx
  ```
</details>

3. Then you'll be able to install mov-cli with pipx.
```
pipx install mov-cli
```
> [!NOTE]
> Now **remember** because this is key. Wherever we mention pip in the wiki, **in your case** this means your **variation** of pip.

4. To install plugins use the `inject` sub command like so:
```
pipx inject mov-cli {package_name}
```
> More on that over [here](https://github.com/mov-cli/mov-cli/wiki/Plugins#%EF%B8%8F-how-to-install-plugins).

> [!NOTE]
> Also with a tool like pipx remember to use ``pipx upgrade <package> --include-injected`` when updating mov-cli so it also updates your plugins. ✨

Then that's all, have a nice day. 🌈

# Arch Linux
Installing mov-cli on Arch is very simple with the help of an AUR helper. We'll use yay for this example.

```
yay -S mov-cli
```

# 🍎 MacOS

> [!NOTE]
> Ensure you have [homebrew](https://brew.sh/) installed on your system before proceeding.

1. Install the prerequisites.

Open your terminal and run the following commands:
```sh
brew install python fzf pipx
```

2. Install mov-cli
Use pipx to install mov-cli:
```sh
pipx install mov-cli
```
> [!NOTE]
> Now **remember** because this is key. Wherever we mention pip in the wiki, **in your case** this means your **variation** of pip.

3. Choose and install a media player.
iina is one media player you can use that has great support over many Macintosh devices and generally recommended by the community. It is mpv under the hood. However you may use vanilla mpv if you want.

### iina player
```sh
brew install --cask iina
```
Then be sure to set iina as you default player.
```sh
mov-cli -e
```
```toml
[mov-cli]
player = "iina"
```

### mpv player
To use mpv, you may need to install it from [macports](https://ports.macports.org/port/mpv/). mov-cli should default to mpv so you won't need to tinker with the config.

4. Now [find a plugin](https://github.com/topics/mov-cli-plugin) of your chose and install it with pipx using the `inject` sub command like so:
```sh
pipx inject mov-cli {package_name}
```
> [!NOTE]
> Also with a tool like pipx remember to use ``pipx upgrade <package> --include-injected`` when updating mov-cli so it also updates your plugins. ✨

# 🤖 Android (via [Termux](https://termux.dev/en/))

To begin, install [Termux](https://termux.dev/en/) and [mpv](https://play.google.com/store/apps/details?id=is.xyz.mpv) onto your Phone.

1. Once Termux is installed, open the app and enter the following commands.
```sh
pkg update
pkg install python fzf
```

2. Install mov-cli via pip.
```sh
pip install mov-cli -U
```

3. Then [install a plugin](https://github.com/mov-cli/mov-cli/wiki/Plugins#%EF%B8%8F-how-to-install-plugins) of your choice.

### Known issues and fixes.

- #### Repository is under maintenance or down.

  If you installed the Play Store version of Termux you may get an error similar to the one below.
  ```
  E: The repository 'https://dl.bintray.com/grimler/game-packages-24 games Release' does not have a Release file.
  N: Metadata integrity can't be verified, repository is disabled now.
  N: Possible cause: repository is under maintenance or down (wrong sources.list URL?).
  E: The repository 'https://dl.bintray.com/grimler/science-packages-24 science Release' does not have a Release file.
  N: Metadata integrity can't be verified, repository is disabled now.                             
  N: Possible cause: repository is under maintenance or down (wrong sources.list URL?).
  ```

  To fix this remove these two packages:
  ```sh
  pkg remove game-repo science-repo
  ```
  Then try the install commands again.

# 🍎 iOS (via [iSH Shell](https://ish.app/))

To begin, install [iSH](https://apps.apple.com/us/app/ish-shell/id1436902243) and [VLC](https://apps.apple.com/us/app/vlc-media-player/id650377962) onto your iPhone.

1. Once iSH is installed, open the app and enter the following commands.
```
apk update && apk upgrade

apk add python3 py3-pip fzf
```

2. Install mov-cli via pip.
```
pip3 install mov-cli
```

3. Then [install a plugin](https://github.com/mov-cli/mov-cli/wiki/Plugins#%EF%B8%8F-how-to-install-plugins) of your choice.

4. Then lastly set VLC as your default media player in the mov-cli config.
```sh
mov-cli -e
```
```toml
[mov-cli]
player = "vlc"
```