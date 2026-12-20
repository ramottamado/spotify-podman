# Run Spotify in a container

Runs the Spotify desktop client in a rootless Podman container on a Wayland (GNOME) host. The images are built by Podman Quadlet units under systemd `--user`, and a launcher script starts the container with a filtered D-Bus session bus.

## Requirements

- Podman (with Quadlet support) and a systemd `--user` session
- A Wayland or X11 session (`WAYLAND_DISPLAY` and/or `XAUTHORITY`) with PipeWire/PulseAudio
- `xdg-dbus-proxy`, `make`

## Install

```sh
make install            # quadlet + launcher + desktop + icons + timer; builds the images only if missing
make install BUILD=yes  # same, but always rebuild the images
```

This installs:

- the Quadlet build units and build context in `~/.config/containers/systemd/`
- the launcher at `~/.local/bin/spotify`
- the `.desktop` file and icons, extracted from the built image
- `spotify-build.timer`, a weekly rebuild that picks up Spotify updates

Then start Spotify from your app launcher, or run `spotify [args]`. If it's already running, the args are forwarded to the running instance.

## Make targets

| Target | Description |
| --- | --- |
| `quadlet` | Render `quadlet/*.build.in` and install the units plus the `image/` build context |
| `build` | Build the base and Spotify images |
| `timer` | Install and enable the weekly rebuild timer |
| `launcher` | Install `bin/spotify` and create the data directory |
| `desktop`, `icons` | Extract the `.desktop` file and icons from the image |
| `uninstall` | Remove the container, images, units, launcher, `.desktop`, icons and timer |
| `clean` | Remove the `build/` scratch directory |

Inside a toolbox container, `podman` and `systemctl` run on the host through `flatpak-spawn` (auto-detected; override with `IN_TOOLBOX=yes|no`).

After editing anything under `image/`, run `make build`. Build logs: `journalctl --user -u spotify-build -f`.

## Layout

```
bin/spotify                  host launcher
image/                       container build context (Containerfiles, entrypoint, helpers)
quadlet/*.build.in           Quadlet build unit templates
systemd/spotify-build.timer  weekly rebuild timer
Makefile
```

## How it works

- **Images:** `Containerfile.base` is Ubuntu plus the Spotify apt repo (`stable` channel) and runtime dependencies. `Containerfile` builds on it with `--no-cache` and creates the UID 1000 `spotify` user.
- **Sandbox:** the container runs with `--userns=keep-id` and `--cap-drop=all`. It gets only the Wayland, audio and GPU devices it needs, plus read-only XDG user dirs.
- **D-Bus:** one `xdg-dbus-proxy` filters both buses. Only the allowlisted names in `bin/spotify` are reachable. On the session bus: MPRIS, notifications, the desktop portals, the Secret Service and the GNOME session manager inhibitor. On the system bus: read-only NetworkManager state and logind's suspend inhibitor and `PrepareForSleep` signal.
- **Suspend inhibit:** `spotify-inhibitor.py` blocks suspend on the host while anything is playing.

## Data

Profile data is kept in `~/.local/share/spotify` (mounted as the container's `/home/spotify`). `make uninstall` does not delete it.

## License

See [LICENSE](LICENSE).
