# Run Tank Arena in a container (Docker or Podman)

With a container, you do not install Python or any packages on your computer. The image has
the game, the default map pack, the trained AI partner and the training tools.

**By default the container serves the browser version** of the game: open
<http://localhost:8000>. This works on Linux, macOS and Windows (Docker Desktop or Podman
Desktop). The `play` command opens the game in a **window** instead; this works on **Linux**
only (X11). Training and benchmarks without a window work on all systems.

Browser or window?

| | Browser (default, `web`) | Window (`play`) |
|---|---|---|
| Systems | Linux, macOS, Windows | Linux with X11 or XWayland |
| Sound, gamepads, AI partner | yes | yes (gamepads: `TA_GAMEPAD=1`) |
| Map packs from the data folder, `--record`, game options | no: the default pack, options on the title screen | yes |
| Internet | the page loads its Python runtime from the pygbag web site | no |

- [Quick start](#quick-start)
- [What you can do](#what-you-can-do)
- [Where your data goes](#where-your-data-goes)
- [Your own maps and models](#your-own-maps-and-models)
- [Settings](#settings)
- [Ready images and new versions](#ready-images-and-new-versions)
- [Without the script](#without-the-script)
- [Problems](#problems)

## Quick start

You need **one** of these:

- **Nix** (easiest): the script runs itself inside `nix develop`, which gives Podman.
  Nothing else to install.
- **Podman** or **Docker**, installed on your computer.

Then, in the repository folder:

```sh
./container.sh pull       # one time; gets the ready image (about 2 GB)
./container.sh            # play in your browser: open http://localhost:8000
./container.sh play       # or: play in a window, with sound (Linux)
```

Without the script (also on macOS and Windows):

```sh
docker run --rm -it --init -p 127.0.0.1:8000:8000 ghcr.io/saar/tank-arena:latest
```

Or make the image yourself from the code in your folder (a few minutes):

```sh
./container.sh build
```

Keys and game options are the same as in the [README](../README.md#how-to-play). In the
browser, press Ctrl+C in the terminal to stop the server. In a window, close the window, press
Esc on the title screen, or press Ctrl+C in the terminal.

`127.0.0.1` in `-p 127.0.0.1:8000:8000` means: only your computer can open the page. Another
port: `-p 127.0.0.1:9000:8000` (with the script: `TA_PORT=9000 ./container.sh`).

Podman runs without root. It needs user ID ranges for your user in `/etc/subuid` and
`/etc/subgid` (most Linux systems add them when they make a user; check with
`grep $USER /etc/subuid`), and the `newuidmap` program (Debian/Ubuntu package `uidmap`).

If you do not need the AI partner, use the smaller image (about 600 MB):

```sh
./container.sh pull latest-noai      # or: ./container.sh build --no-ai
```

After you change the code, run `./container.sh build` again. The code is copied into the image.
`pull` and `build` both make the local image `tank-arena`; the last one wins.

## What you can do

`./container.sh COMMAND [options]`. The options go to the program, as in the README.

| Command | What it does | Example |
|---|---|---|
| `web` | The game in your browser (default command) | `./container.sh` |
| `play` | The game in a window (Linux) | `./container.sh play --players 2 --stage 5` |
| `play --ai-partner` | Play with the AI partner | `./container.sh play --ai-partner` |
| `play --ai-watch` | Watch the AI play | `./container.sh play --ai-watch --speed 4 --record` |
| `replay FILE` | Play a recording again, or make an animation | `./container.sh replay /data/recordings/FILE.rec.json.gz` |
| `train` | Train your own AI (no window) | `./container.sh train --run ml/runs/my-ai --hours 1` |
| `evaluate MODEL` | Measure a model | `./container.sh evaluate ml/runs/my-ai/latest.pt --partner bot` |
| `benchmark MODEL...` | 135 fixed games per model | `./container.sh benchmark /app/models/partner.pt` |
| `compare MODEL...` | Same stage for each model, as animations | `./container.sh compare ml/runs/my-ai --stage 1` |
| `make-maps` | Make map packs | `./container.sh make-maps --out /data/new-pack` |
| `test` | Logic tests and a short run without a window | `./container.sh test` |
| `shell` | A shell inside the container | `./container.sh shell` |
| `help` | This list | `./container.sh help` |

Training uses the CPU only. A training keeps running until its time is over; to stop it
earlier, press Ctrl+C. To continue it later: `./container.sh train --run ml/runs/my-ai --hours 1 --resume`.
More about training: [TRAINING.md](TRAINING.md).

## Where your data goes

The container forgets everything when it stops, except one folder: **the data folder**.
On your computer it is `~/.local/share/tank-arena/`. This is the same folder that the game uses
without a container, so both see the same installed map packs and settings.

| On your computer (`~/.local/share/tank-arena/`) | In the container | What is in it |
|---|---|---|
| `maps/` | `/data/maps/` | Installed map packs |
| `settings.json` | `/data/settings.json` | The map pack you chose last |
| `models/` | `/data/models/` | Your own AI models |
| `recordings/` | `/data/recordings/` | Recorded games (`--record`) |
| `runs/` | `/data/runs/` | Training runs (`ml/runs/NAME` in the container) |

Inside the container, `ml/runs/` and `recordings/` point to the data folder. So the commands of
the README and TRAINING.md work without a change, and the results stay on your computer.

The files belong to your user, not to root.

**Your current folder** is also visible in the container, read-only, at `/work`. Use it to
give files to the game (see below).

## Your own maps and models

**Install a map pack** (copies it into the data folder):

```sh
cd folder/with/my-pack
/path/to/container.sh play --install-maps /work/my-pack --name mine
/path/to/container.sh play --list-maps
```

You can also copy a pack folder directly into `~/.local/share/tank-arena/maps/`.
To use a pack folder without installing it: `./container.sh play --maps /work/my-pack`.

**Use your own AI model:** put the `.pt` file into `~/.local/share/tank-arena/models/`, then:

```sh
./container.sh play --ai-partner /data/models/my-model.pt
```

The built-in model is `/app/models/partner.pt` (the file from the GitHub release page). Without
`--ai-partner MODEL`, the game uses this one.

A model that you trained in the container is in `~/.local/share/tank-arena/runs/NAME/latest.pt`
(in the container: `ml/runs/NAME/latest.pt`).

## Settings

Set these environment variables before the command, for example
`TA_DATA=~/tank-data ./container.sh play`.

| Variable | What it does | Default |
|---|---|---|
| `TA_DATA` | The data folder on your computer | `~/.local/share/tank-arena` |
| `TA_MAPS` | Another folder for installed map packs | `$TA_DATA/maps` |
| `TA_MODELS` | Another folder for your models | `$TA_DATA/models` |
| `TA_RECORDINGS` | Another folder for recordings | `$TA_DATA/recordings` |
| `TA_RUNS` | Another folder for training runs | `$TA_DATA/runs` |
| `TA_GAMEPAD=1` | Use gamepads (see [Problems](#problems)) | off |
| `TA_ENGINE` | `podman` or `docker`. When set, the script does not use `nix develop` | Podman from Nix if Nix is installed, else the installed `podman`, else `docker` |
| `TA_IMAGE` | The image name | `tank-arena` |
| `TA_WINDOW` | `1`: always open a window; `0`: never | window for `play`, `replay`, `shell` |
| `TA_PORT` | The port on your computer for the browser version | `8000` |

Example: keep the training runs on a big disk:

```sh
TA_RUNS=/mnt/big/tank-runs ./container.sh train --run ml/runs/long --hours 8
```

**Build options** (for `./container.sh build`, or `--build-arg` of `docker build`):

| Option | What it does |
|---|---|
| `--no-ai` | No PyTorch and no AI model: a small image, the game only |
| `--build-arg MODEL_URL=URL` | Put another model file into the image (empty: no model) |
| `--build-arg WEB_MODEL_URL=URL` | The model of the browser version (empty: the same as `MODEL_URL`) |

## Ready images and new versions

The ready images are on the GitHub package registry: `ghcr.io/saar/tank-arena`.

| Tag | What it is |
|---|---|
| `latest` | The newest version, with the AI partner |
| `0.2.0`, `0.2` | One version, with the AI partner |
| `latest-noai`, `0.2.0-noai` | The same without the AI (small) |
| `sha-abc1234` | The image of one commit |

`./container.sh pull TAG` gets one of them (default `latest`).

Each image is for `linux/amd64` (most PCs) and `linux/arm64` (Apple Silicon Macs, Raspberry Pi
and other ARM computers). Docker and Podman pick the right one by themselves.

**Publish a new version** (maintainers). GitHub Actions builds and publishes the images
(`.github/workflows/container.yml`) and the online page <https://saar.github.io/tank-arena/>
(`.github/workflows/pages.yml`) when you push a version tag:

```sh
git tag v0.2.0
git push origin v0.2.0
```

The build takes about 10 minutes; see the **Actions** tab. To build without a new tag: Actions,
**Container image**, **Run workflow** (this gives the `latest` and `sha-...` tags).

The package is linked to this public repository, so it is public too: anyone can pull it
without a login. After a change of the repository or the workflow, check this one time on the
package page (your GitHub profile, **Packages**, `tank-arena`): it must show **Public**.

The image contains the AI model of the release in the Dockerfile (`MODEL_URL`). When you
publish a new model, change `MODEL_URL` too. The browser version (in the image and on GitHub
Pages) uses `WEB_MODEL_URL`: now the small v0.1.0 model, because the browser runs the network
with numpy in WebAssembly and the big network is much slower there. Measure the browser speed
before you change it.

Recordings made in the container save the code version (the git commit of the image).

## Without the script

You do not need the script or a clone of the repo. The script only adds the right options to
`podman run` or `docker run`; each part of `container.sh` has a comment. Docker and Podman get
the image from ghcr.io by themselves at the first run.

```sh
# The browser version (default command): open http://localhost:8000
docker run --rm -it --init -p 127.0.0.1:8000:8000 ghcr.io/saar/tank-arena:latest

# Training or tests (no window)
docker run --rm -it --init --user "$(id -u):$(id -g)" \
    -v ~/.local/share/tank-arena:/data \
    ghcr.io/saar/tank-arena:latest train --run ml/runs/my-ai --hours 1

# Play (X11 window and PulseAudio/PipeWire sound)
docker run --rm -it --init --user "$(id -u):$(id -g)" \
    -v ~/.local/share/tank-arena:/data \
    -e DISPLAY -e SDL_VIDEODRIVER=x11 -v /tmp/.X11-unix:/tmp/.X11-unix:ro \
    -e XAUTHORITY=/tmp/.Xauthority -v "${XAUTHORITY:-$HOME/.Xauthority}:/tmp/.Xauthority:ro" \
    -e PULSE_SERVER=unix:/run/pulse/native -v "$XDG_RUNTIME_DIR/pulse/native:/run/pulse/native" \
    ghcr.io/saar/tank-arena:latest play

# Get a newer version of the image
docker pull ghcr.io/saar/tank-arena:latest
```

With Podman, write `podman` for `docker` and `--userns=keep-id` for `--user ...`.

| Option | Why |
|---|---|
| `-v ~/.local/share/tank-arena:/data` | Keeps maps, models, recordings and training runs on your computer |
| `--user ...` / `--userns=keep-id` | The files belong to you, not to root |
| `--init`, `-it` | Ctrl+C in the terminal stops the game |
| `DISPLAY`, `XAUTHORITY`, `/tmp/.X11-unix` | The window |
| `PULSE_SERVER` and the `pulse/native` socket | Sound (leave out, and add `--mute` after `play`, for no sound) |
| `-p 127.0.0.1:8000:8000` | The browser version: the page on port 8000, for this computer only |
| `:latest` / `:latest-noai` | With the AI partner / small image without it |

To use an image that you built yourself (`docker build -t tank-arena .`), write `tank-arena`
for `ghcr.io/saar/tank-arena:latest`.

The first word after the image name is the command (see [What you can do](#what-you-can-do)).
Any other first word runs as a program, for example `ghcr.io/saar/tank-arena:latest python3 ml/benchmark.py --help`.

## Problems

| Problem | What to do |
|---|---|
| The browser shows nothing at `localhost:8000` | Did you add `-p 127.0.0.1:8000:8000`? Is port 8000 free? Use another port: `-p 127.0.0.1:9000:8000`, then open `localhost:9000`. |
| The page stays black or loads forever | The browser needs the internet: the page loads its Python runtime from `pygame-web.github.io`. Click into the page once (browsers start sound only after a click). |
| No AI partner in the browser | The small image (`-noai`) has no model. Use `:latest`. |
| `No DISPLAY: cannot open a window` | You are not in a desktop session (for example over SSH). Use commands without a window (`train`, `test`, `benchmark`). |
| The window does not open, `Authorization required` | Your desktop does not let the container use the display. Run `xhost +SI:localuser:$(whoami)` one time, then try again. |
| No sound | The script needs the PulseAudio or PipeWire socket (`$XDG_RUNTIME_DIR/pulse/native`). It tells you when it does not find it. Play with `--mute` to hide the message. |
| The gamepad does not work | Start with `TA_GAMEPAD=1`. The gamepad must be connected **before** the start. This gives the container read access to all input devices of your computer (also the keyboard). |
| `permission denied ... docker.sock` | Your user may not use Docker. Use Podman (no root needed), or ask the admin. Note: the `docker` group gives root access to the computer. |
| Podman: `cannot find newuidmap` or `no subuid ranges found` | Install `uidmap` and add the ID ranges: `sudo usermod --add-subuids 100000-165535 --add-subgids 100000-165535 $USER`, then log in again. |
| Podman: `Error: open /etc/containers/policy.json` | Make the file one time: `mkdir -p ~/.config/containers && echo '{"default":[{"type":"insecureAcceptAnything"}]}' > ~/.config/containers/policy.json` |
| Docker and Podman have different images | Each tool keeps its own images. Build with the tool that you run with. |
| Messages `MESA: error: Failed to query drm device` | Normal. The container draws without the GPU; the game is 2D and does not need it. |
| `NO AI MODEL` on the title screen | The image was built with `--no-ai`, or the model file is missing. Build again without `--no-ai`. |
