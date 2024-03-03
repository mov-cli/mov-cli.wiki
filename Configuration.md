<div align="center">

  <img width="800px" src="https://github.com/mov-cli/mov-cli/assets/66202304/7aef4d7c-d209-4bc9-ab06-70654c58d638">

</div>

## Introduction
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

## TOML Keys & CLI Options

### Version
As the config file might change in the future we added a ``version`` key in the case we perform large breaking changes.
```toml
[mov-cli]
version = 1
```