Use the [docker-fish image](https://github.com/colstrom/docker-fish) might be useful for developing/testing:

```
docker pull colstrom/fish
docker run -it colstrom/fish
```

Then in the docker:

```
apk-install  curl git
curl -Ls https://raw.github.com/rafaelrinaldi/pure/master/installer.fish > /tmp/pure_installer.fish
source /tmp/pure_installer.fish; and install_pure
```

Above command work fine:

```

Installing Pure theme
        Set environment variable: $FISH_CONFIG_DIR
        Set environment variable: $PURE_INSTALL_DIR
        Checking for git availability ✔
        Fetching theme's source ✔
        Backuping existing theme
 ✔
        Enabling autoloading for pure's functions on shell init ✔
        Enabling theme ✔
        Cleaning after install ✔
```