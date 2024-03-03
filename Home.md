<div align="center">

  <img src="https://github.com/mov-cli/mov-cli/assets/132799819/a23bec13-881d-41b9-b596-b31c6698b89e" alt="Logo" width="200">

</div>

> [!WARNING]
> This wiki is **NOT** for `v3`, this is for the new **`v4`** of mov-cli.

> [!NOTE]
> This wiki is a work in progress.

## Installation 🛠️
For mov-cli installation instructions visit the [readme](https://github.com/mov-cli/mov-cli/tree/v4?tab=readme-ov-file#installation-%EF%B8%8F) first then you may head back here.

### Plugins
Here's the steps to installing a plugin into mov-cli.

> [!Warning]
> This is just an example. These exact commands won't actually work, "{package_name}" is not an actual package.

1. Install the python package with pip.
```sh
pip install {package_name}
```
2. Then add the plugin to your mov-cli config.
```sh
mov-cli -e
```
```toml
[mov-cli.plugins]
test = "mov-cli-test"
namespace = "package_name" # this is our plugin here
```
> *"namespace" can be named anything, you will just need to remember that name for when you invoke the scraper.*

3. The scraper in that plugin can now be invoked like so.
```sh
mov-cli abc --scraper {namespace}.{scraper}
```

> Like if you had a plugin assigned to the namespace ``nas`` and that plugin has a scraper called ``plex`` you would do:
> ```sh
> mov-cli abc --scraper nas.plex
> ```
> **Cool shortcut:** If the namespace of a plugin has the same name as a scraper inside it, instead of ``{namespace}.{scraper}`` you can just do ``{namespace}``, in our case ``mov-cli abc --scraper nas``.
> 
> 

<br>

Wanna use a different provider check out the [provider section]() below.