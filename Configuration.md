<div align="center">

  <img width="800px" src="https://github.com/mov-cli/mov-cli/assets/66202304/7aef4d7c-d209-4bc9-ab06-70654c58d638">

</div>

# Introduction
For persistent configuration, we have a ``config.toml`` file located at the following locations:

> [!Note]
> Let us know if these paths are incorrect and if we should change them.
> 
> Also note: MacOS is not completely supported in mov-cli yet.

| OS | Config Path |
|----------|----------|
| iOS | ``~/Library/mov-cli/config.toml`` |
| Linux | ``~/.config/mov-cli/config.toml`` |
| Android | ``~/.config/mov-cli/config.toml`` |
| Windows | ``C:\Users\{USER}\AppData\Local\mov-cli\config.toml`` |
| MacOS | ``~/Library/Application Support/mov-cli/config.toml`` |

Although you actually don't need to know this to access it. We have a command for that. ✨
```sh
mov-cli -e
```
> or ``mov-cli --edit``

<br>

# TOML Keys & CLI Options
> [!NOTE]
> CLI options will take priority over the toml config.

## Version
As the config file might change in the future we added a ``version`` key in the case we perform large breaking changes.
```toml
[mov-cli]
version = 1
```

## Player
This is where you can specify to mov-cli which player it should stream media to. Custom players are now supported, so you can set any player under the ``player`` key and it will be called like so: ``{player} {url}``. The **default player is ``mpv``** although there's **first-party** support for vlc too.

| Default | Options |
|----------|----------|
| ``mpv`` | **Anything** |

```toml
[mov-cli]
player = "mpv"
```

> CLI Options:
> ```
> mov-cli chuunibyou demo take on me --player vlc
> ```
> ***or***
> ```
> mov-cli -p vlc chuunibyou demo take on me
> ```

## Debug
With the ``debug`` key set to true mov-cli will log a lot more details to the console. This is very useful when reporting bugs.

| Default | Options |
|----------|----------|
| ``false`` | "true", "false" |

```toml
[mov-cli]
debug = false
```

> CLI Options:
> ```
> mov-cli naruto --debug
> ```

## Parser
Force set's the parser [beautifulsoup](https://pypi.org/project/beautifulsoup4/) should use. Defaults to `lxml` if it's available as it's faster, overwise it defaults to `html`.

| Default | Options |
|----------|----------|
| ``lxml`` | "lxml", "html" |

```toml
[mov-cli]
parser = "lxml"
```

## Editor
Specifies to mov-cli the editor the config file should be opened in with ``mov-cli -e`` / ``mov-cli --edit``. Defaults to the platform specific editor.

| OS | Default Editor |
|----------|----------|
| iOS | ``nano`` |
| Linux | ``vi`` |
| Android | ``nano`` |
| Windows | ``notepad.exe`` |
| MacOS | ``nano`` |

```toml
[mov-cli]
editor = "nano"
```