<div align="center">

  <img src="https://github.com/mov-cli/mov-cli/assets/132799819/a23bec13-881d-41b9-b596-b31c6698b89e" alt="Logo" width="200">

</div>

> [!NOTE]
> This wiki is a work in progress.

## Introduction
For persistent configuration, we use a toml file located at the following locations:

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