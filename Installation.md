# 🐧 Linux
Installing mov-cli v4 on Linux is quite simple but not as straightforward at the moment on all distros and we currently do not offer distro packages. I'm going to assume you know a bit about your system or particular distro.

You may notice that the command below will give you an error like ``error: externally-managed-environment`` or if you don't even have pip installed: ``pip: command not found``.
```
pip install mov-cli -U
```

This is because many major Linux distros have switched to [disabling pip](https://packaging.python.org/en/latest/specifications/externally-managed-environments/#externally-managed-environments) following [PEP 668](https://peps.python.org/pep-0668/) to save you from breaking your system. *(simply put)*

### How to fix?
To fix this it's recommended to install a tool that can manage your python packages externally a such as [pipx](https://pipx.pypa.io/stable/) or [poetry](https://python-poetry.org/).

Then you'll be able to install mov-cli with that tool. 😊
```
pipx install mov-cli
```

However when you install plugins you must install them with your chosen tool in a specific way; like with pipx you would have to use their `inject` sub command like so:
```
pipx inject mov-cli mov-cli-test
```

> [!NOTE]
> Also on a tool like pipx remember to use ``pipx upgrade <package> --include-injected`` when updating mov-cli so it also updates your plugins. ✨

Then that's all, have a nice day. 🌈

# 🤖 Android (via [Termux](https://termux.dev/en/))

To begin, install [Termux](https://termux.dev/en/) and [mpv](https://play.google.com/store/apps/details?id=is.xyz.mpv) onto your Phone.

Once Termux is installed, open the app and enter the following commands:

```
pkg up && pkg rei libexpat

pkg install python fzf
```

Once these commands have executed, you can install mov-cli by running:

```
pip3 install mov-cli
```

This may or may not work.

# 🍎 iOS (via [iSH Shell](https://ish.app/))

To begin, install [iSH](https://apps.apple.com/us/app/ish-shell/id1436902243) and [VLC](https://apps.apple.com/us/app/vlc-media-player/id650377962) onto your iPhone.

Once iSH is installed, open the app and enter the following commands:

```
apk update && apk upgrade

apk add python3 py3-pip fzf
```

Once these commands have executed, you can install mov-cli by running:

```
pip3 install mov-cli
```

For further instructions on installing plugins, please refer to the [wiki](https://github.com/mov-cli/mov-cli/wiki#plugins-).