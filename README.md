# OpenCode Docker Container

Ubuntu-based OpenCode images for local development. The main images run with your host UID/GID, mount only the requested workspace and OpenCode configuration/data, and drop Linux capabilities by default.

## Quick start

### Build

From this repository:

```bash
docker build -f Dockerfiles/dockerfile_ubuntu_user -t opencode-user .
```

OpenCode is pinned to `2.4.2` in the Ubuntu and Node.js images. To test another release, pass `--build-arg OPENCODE_VERSION=<version>`. The Ubuntu base and apt packages continue to receive current updates when rebuilt.

### Run

Make the launcher executable once, then run it from anywhere:

```bash
chmod +x /path/to/opencode-docker-container/opencode-docker
cd /path/to/your/project
/path/to/opencode-docker-container/opencode-docker
```

Pass another workspace as the first argument. Remaining arguments go to OpenCode:

```bash
./opencode-docker /path/to/your/project --version
./opencode-docker . --continue
```

The launcher preserves configuration in `~/.config/opencode`, authentication/session data in `~/.local/share/opencode`, cache files in `~/.cache/opencode`, and state in `~/.local/state/opencode`. These directories are shared safely by containers running on different projects in parallel. Set `OPENCODE_IMAGE` to use a different image tag. Custom `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_CACHE_HOME`, and `XDG_STATE_HOME` locations are respected.

### Direct Docker command

The launcher wraps this command:

```bash
docker run --rm -it \
    --cap-drop=ALL \
    --security-opt=no-new-privileges \
    --user "$(id -u):$(id -g)" \
    -v /etc/passwd:/etc/passwd:ro \
    -v /etc/group:/etc/group:ro \
    -v "$HOME/.config/opencode:$HOME/.config/opencode" \
    -v "$HOME/.local/share/opencode:$HOME/.local/share/opencode" \
    -v "$HOME/.cache/opencode:$HOME/.cache" \
    -v "$HOME/.local/state/opencode:$HOME/.local/state" \
    -v "$PWD:$PWD" \
    --workdir "$PWD" \
    opencode-user
```

Verify an image without mounting a workspace:

```bash
docker run --rm opencode-user opencode --version
```

## Node.js image

The alternate image adds Node.js 24, npm, yarn, and pnpm:

```bash
docker build -f Dockerfiles/dockerfile_ubuntu_node_user -t opencode-node-user .
OPENCODE_IMAGE=opencode-node-user ./opencode-docker
```

## Android/Max image

The Max image adds Node.js, OpenJDK 17, Gradle, and Android build prerequisites. It expects an Android SDK at `/opt/android-sdk`:

```bash
docker build -f Dockerfiles/dockerfile_ubuntu_max_user -t opencode-max-user .
docker run --rm -it \
    --user "$(id -u):$(id -g)" \
    -v /etc/passwd:/etc/passwd:ro \
    -v /etc/group:/etc/group:ro \
    -v "$HOME/.config/opencode:$HOME/.config/opencode" \
    -v "$HOME/.local/share/opencode:$HOME/.local/share/opencode" \
    -v "$HOME/Android/Sdk:/opt/android-sdk" \
    -v "$PWD:$PWD" \
    --workdir "$PWD" \
    opencode-max-user
```

Adjust `$HOME/Android/Sdk` to match your host Android SDK path.

## Advanced

### Custom container username

The Ubuntu and Node.js images default to a container user named `opencode`. Override it when an image will be used without a host UID/GID override:

```bash
docker build --build-arg APP_USER="$(whoami)" \
    -f Dockerfiles/dockerfile_ubuntu_user -t opencode-user .
```

### Running as root

Avoid this for normal development because files created in the workspace may be root-owned. For a one-off root shell:

```bash
docker run --rm -it --user root opencode-user bash
```

Or in an already running container:

```bash
docker exec -u root <container> bash
```

### CubeIDE and J-Link

Mount the tools and USB bus into the container. A cgroup rule grants access to USB devices without making the entire container privileged:

```bash
docker run --rm -it \
    --cap-drop=ALL \
    --security-opt=no-new-privileges \
    --device-cgroup-rule='c 189:* rmw' \
    --user "$(id -u):$(id -g)" \
    -v /etc/passwd:/etc/passwd:ro \
    -v /etc/group:/etc/group:ro \
    -v "$HOME/.config/opencode:$HOME/.config/opencode" \
    -v "$HOME/.local/share/opencode:$HOME/.local/share/opencode" \
    -v /opt/st/stm32cubeide_2.0.0:/opt/st/stm32cubeide_2.0.0 \
    -v /opt/SEGGER:/opt/SEGGER \
    -v /dev/bus/usb:/dev/bus/usb \
    -v "$PWD:$PWD" \
    --workdir "$PWD" \
    opencode-user
```

For tighter access, mount only the specific USB device node and grant its device number instead of the whole USB bus.

## Checks

```bash
bash -n opencode-docker
shellcheck opencode-docker
hadolint Dockerfiles/dockerfile_ubuntu_user Dockerfiles/dockerfile_ubuntu_node_user
```

CI runs these checks, builds the Ubuntu and Node.js images, and verifies each OpenCode installation.
