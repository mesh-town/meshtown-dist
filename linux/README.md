# Mesh Town for Linux

Static (musl) builds of [Mesh Town](https://github.com/mesh-town/meshtown) for x86_64 and aarch64:
`meshtown-linux-<arch>.tar.gz` (with the tray icon) and `meshtown-cli-linux-<arch>.tar.gz` (console only, with the virtual network mode). The files
without a version are the latest version (0.3.859 at the last publication).

Earlier versions are attached to the [releases](https://github.com/mesh-town/meshtown-dist/releases) of this repository.

## Install with one command

```sh
curl -fsSL https://mesh-town.github.io/meshtown-dist/linux/install.sh | sh
```

The script needs no root. It installs the program into `~/.local/bin` and runs the node as a systemd user service.
The window of the app needs the `libwebkit2gtk-4.1-0` library. Without it, the app opens the page in the browser.
Run it again to update. To remove Mesh Town, run `curl -fsSL https://mesh-town.github.io/meshtown-dist/linux/install.sh | sh -s -- --uninstall`.

On a Steam Deck the service also runs in game mode. The tray icon shows only in desktop mode.

## Install by hand

Unpack an archive with `tar xzf <file>` and run the program from the folder it creates.

Run only one of the two builds at a time: they share their settings.

Check the download against `SHA256SUMS` (`sha256sum -c SHA256SUMS --ignore-missing`) before running it.

## Debian and Ubuntu

The [`debian/`](debian/README.md) folder is an apt repository with a signed `.deb` package for amd64 and arm64.

## Install with Flatpak

```sh
flatpak install --user https://mesh-town.github.io/meshtown-dist/linux/flatpak/io.github.mesh_town.MeshTown.flatpakref
```

The Flatpak package exists for x86_64 and aarch64. The Flatpak repository is signed. Update with `flatpak update`.

On a Steam Deck the node runs only while the tray app is open. For game mode, use the install script above.

## Files

| File | Link |
|---|---|
| `install.sh` | https://github.com/mesh-town/meshtown-dist/raw/main/linux/install.sh |
| `meshtown-cli-linux-aarch64.tar.gz` | https://github.com/mesh-town/meshtown-dist/raw/main/linux/meshtown-cli-linux-aarch64.tar.gz |
| `meshtown-cli-linux-x86_64.tar.gz` | https://github.com/mesh-town/meshtown-dist/raw/main/linux/meshtown-cli-linux-x86_64.tar.gz |
| `meshtown-linux-aarch64.tar.gz` | https://github.com/mesh-town/meshtown-dist/raw/main/linux/meshtown-linux-aarch64.tar.gz |
| `meshtown-linux-x86_64.tar.gz` | https://github.com/mesh-town/meshtown-dist/raw/main/linux/meshtown-linux-x86_64.tar.gz |
| `meshtown.svg` | https://github.com/mesh-town/meshtown-dist/raw/main/linux/meshtown.svg |
