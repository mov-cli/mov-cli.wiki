<div align="center">

  <img width="800px" src="https://github.com/mov-cli/mov-cli/assets/132799819/ccec716b-8882-4fbe-b96e-29a24457da2e">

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
| Windows | ``%LocalAppData%\mov-cli\config.toml`` |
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
> mov-cli  --debug
> ```

## Parser
Force set's the parser [beautifulsoup](https://pypi.org/project/beautifulsoup4/) should use. Defaults to `lxml` if it's available as it's faster, otherwise it defaults to `html.parser`.

| Default | Options |
|----------|----------|
| ``lxml`` | "lxml", "html.parser" |

```toml
[mov-cli]
parser = "lxml"
```

## Editor
Specifies to mov-cli the editor the config file should be opened in with ``mov-cli -e`` / ``mov-cli --edit``. Defaults to the platform specific editor.

| OS | Default Editor |
|----------|----------|
| iOS | ``vi`` |
| Linux | ``nano`` |
| Android | ``nano`` |
| Windows | ``notepad.exe`` |
| MacOS | ``nano`` |

```toml
[mov-cli]
editor = "nano"
```

## Skip update checker
Force set's if the update checker should skip or not.

| Default | Options |
|----------|----------|
| ``false`` | "false", "true" |

```toml
[mov-cli]
skip_update_checker = false
```

## fzf Configuration

This section allows you to specify whether mov-cli should utilize fzf for the media selection interface. By default, mov-cli will use fzf for the media selector if it's available. Which can be overwritten if set to `false`.

| Default | Options |
|----------|----------|
| `true` | "false", "true" |

```toml
[mov-cli.ui]
fzf = true
```

## Plugins Configuration

This section allows you to specify the installed plugins for mov-cli.

List your plugins under the `[mov-cli.plugins]` by providing the plugin namespace and its corresponding package name.

```toml
[mov-cli.plugins] # Example: namespace = "package-name"
test = "mov-cli-test"
```

## Scrapers

Specify a default scraper for mov-cli, simplifying its usage with a straightforward command format: `mov-cli {query}`.

| Default | Options |
|----------|----------|
| `films` | **Anything** |

```toml
[mov-cli.scrapers]
default = "films"
```

Choose the appropriate scraper based on your needs, ensuring compatibility with the type of data you intend to retrieve.

## HTTP Headers

Force set custom HTTP headers for mov-cli to use. By default, mov-cli will use its own predefined set of headers. However, you can override these defaults.

> [!WARNING]
> Don't mess with it if you don't know what you are doing!!!

```toml
[mov-cli.http]
headers = { User-Agent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/117.0" }
```
## Downloads Configuration

Specify a download location where media will be saved when using the `-d` option with mov-cli.

> [!NOTE]
> Please use forward slashes (/) instead of backslashes (\\) in the file path.

```toml
[mov-cli.downloads]
save_path = "~/Downloads"
```
## Quality

Specify a preferred resolution for media. mov-cli will prioritize media streams of the specified resolution, provided the returned URL is in the m3u8 format.
scraping operations with mov-cli
> [!NOTE]
> This setting is applicable only when the returned URL is in the m3u8 format.

```toml
[mov-cli.quality]
resolution = 720
```

Ensure the specified resolution aligns with your preferences and device capabilities for optimal viewing experience.
