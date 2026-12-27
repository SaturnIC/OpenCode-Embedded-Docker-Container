# OpenCode Docker Container

Ubuntu-based OpenCode images for local development. Images run with your host UID/GID, mount only the requested workspace and OpenCode configuration/data, and drop Linux capabilities by default. Available images:

- **Ubuntu** (`dockerfile_ubuntu_user`) — general C/C++/Python development
- **Node.js** (`dockerfile_ubuntu_node_user`) — adds Node.js 24, npm, yarn, pnpm
- **Embedded** (`dockerfile_ubuntu_embedded_user`) — adds ARM bare-metal cross toolchain and flash/debug tools
- **Max** (`dockerfile_ubuntu_max_user`) — adds OpenJDK 17, Gradle, Android build prerequisites

## Contents

- [Quick start](#quick-start)
  - [Build](#build)
  - [Run](#run)
  - [Direct Docker command](#direct-docker-command)
  - [Parallel containers](#parallel-containers)
- [Node.js image](#nodejs-image)
- [Embedded image](#embedded-image)
  - [ST-Link and other debug probes](#st-link-and-other-debug-probes)
  - [Serial console (USB CDC)](#serial-console-usb-cdc)
- [Max image](#max-image)
- [Advanced](#advanced)
  - [Custom container username](#custom-container-username)
  - [Running as root](#running-as-root)
  - [CubeIDE and J-Link](#cubeide-and-j-link)
- [Checks](#checks)

## Quick start

### Build

From the repository root, build only the images you need. All four commands use the same build context:

```bash
# General development
docker build -f Dockerfiles/dockerfile_ubuntu_user -t opencode-user .

# General development with Node.js 24
docker build -f Dockerfiles/dockerfile_ubuntu_node_user -t opencode-node-user .

# ARM bare-metal development with flash/debug tools
docker build -f Dockerfiles/dockerfile_ubuntu_embedded_user -t opencode-embedded-user .

# Node.js, OpenJDK 17, Gradle, and Android prerequisites
docker build -f Dockerfiles/dockerfile_ubuntu_max_user -t opencode-max-user .
```

OpenCode is pinned to `2.4.2` in all images. To test another release, pass `--build-arg OPENCODE_VERSION=<version>`. The Ubuntu base and apt packages continue to receive current updates when rebuilt.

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

The launcher preserves configuration in `~/.config/opencode`, authentication/session data in `~/.local/share/opencode`, and cache files in `~/.cache/opencode`. Each workspace gets a state directory at `~/.local/state/opencode/parallel/<workspace>-<key>`, so containers on different projects can run in parallel. Opening the same workspace again uses a throwaway `slot.*` state directory while the first container is running. Set `OPENCODE_STATE_DIR` to an absolute path to choose the state directory explicitly, `OPENCODE_PARALLEL=0` to share the old state directory, or `OPENCODE_IMAGE` to use a different image tag. Custom `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_CACHE_HOME`, and `XDG_STATE_HOME` locations are respected.

### Direct Docker command

The launcher wraps this command. The `mkdir` prefix prevents Docker from creating missing bind-mount directories as root:

```bash
mkdir -p \
    "$HOME/.config/opencode" \
    "$HOME/.local/share/opencode" \
    "$HOME/.cache/opencode" \
    "$HOME/.local/state/opencode/parallel/$(basename "$PWD")" && \
docker run \
    --rm \
    -it \
    --cap-drop=ALL \
    --security-opt=no-new-privileges \
    --user "$(id -u):$(id -g)" \
    -v /etc/passwd:/etc/passwd:ro \
    -v /etc/group:/etc/group:ro \
    -v "$HOME/.config/opencode:$HOME/.config/opencode" \
    -v "$HOME/.local/share/opencode:$HOME/.local/share/opencode" \
    -v "$HOME/.cache/opencode:$HOME/.cache" \
    -v "$HOME/.local/state/opencode/parallel/$(basename "$PWD"):$HOME/.local/state" \
    -v "$PWD:$PWD" \
    --workdir "$PWD" \
    opencode-user
```

### Parallel containers

Each container runs its own OpenCode background service. If two containers share one state directory, they fight over the service registration (`service.json`) and its lock files, and one keeps failing and restarting. The launcher avoids this by giving each workspace its own state directory under `~/.local/state/opencode/parallel/`, so running several `./opencode-docker` instances in parallel is safe:

- Different workspaces get independent persistent UI state and prompt history.
- Opening the same workspace again uses an isolated `slot.*` directory. Empty slots can be deleted once their containers have exited.
- `OPENCODE_STATE_DIR=/absolute/path ./opencode-docker` selects another state root. Never point two running containers at the same state directory.
- `OPENCODE_PARALLEL=0` restores the legacy shared state, for example when diagnosing older launcher behavior.

Persistent UI state (`prompt-history.jsonl`, `model.json`, and `latest/`) is migrated once from the pre-locking launcher or the original shared state. The migration intentionally does not copy obsolete service registrations or lock files.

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

## Embedded image

The Embedded image extends the Ubuntu image with bare-metal ARM toolchains and debug/flash tools for microcontroller work:

- `gcc-arm-none-eabi`, `libnewlib-arm-none-eabi` — ARM cross toolchain (arm-none-eabi-gcc, objcopy, size)
- `openocd`, `stlink-tools` — flashing and debugging over ST-Link, J-Link, CMSIS-DAP
- `gdb-multiarch` — remote debugging against the OpenOCD GDB server (port 3333)
- `pyocd` — Python flash/debug tool for CMSIS-DAP and DAP-Link probes (installed via pip)
- `picocom`, `minicom` — serial monitors for the board's USB CDC port
- Native toolchain from the Ubuntu image: `gcc`/`g++` (build-essential), `clang`, `clang-format`, `clang-tidy`, `cppcheck`, `valgrind`, `gcovr`, `libgtest-dev`, `libgmock-dev`, `cmake`, `ninja-build`, `ccache`, `git`

```bash
docker build -f Dockerfiles/dockerfile_ubuntu_embedded_user -t opencode-embedded-user .
OPENCODE_IMAGE=opencode-embedded-user ./opencode-docker
```

### ST-Link and other debug probes

USB debug probes (ST-Link on Nucleo/Discovery boards, J-Link, CMSIS-DAP) are passed through from the host. On a fresh Ubuntu installation, no udev changes are needed to build or run the container itself; udev rules only matter for letting your non-root user write to the probe. They are equally necessary when running OpenOCD or stlink tools directly on the host. The container cannot bypass missing host permissions, and passing `--group-add` only makes an existing host group visible inside the container.

Most Linux installations with ST-Link, stlink-tools, J-Link or OpenOCD installed already have the required udev rules; do not add new rules unless the probe is not accessible.

Find the probe's USB bus/device node and check its permissions:

```bash
lsusb
# Example finding: Bus 001 Device 047: ID 0483:374e STLINK-V3
ls -l /dev/bus/usb/001/047
getfacl /dev/bus/usb/001/047
```

Grant USB and CDC serial access and pass the `plugdev` and `dialout` groups alongside your host UID/GID. The groups resolve through the mounted `/etc/group`; adjust their names if your distribution uses different groups for these devices. The command expects a Nucleo USB CDC console at `/dev/ttyACM0`; change the device path if your host enumerates yours elsewhere, or remove that `--device` flag if your probe has no serial console:

```bash
mkdir -p \
    "$HOME/.config/opencode" \
    "$HOME/.local/share/opencode" \
    "$HOME/.cache/opencode" \
    "$HOME/.local/state/opencode/parallel/$(basename "$PWD")" && \
docker run \
    --rm \
    -it \
    --cap-drop=ALL \
    --security-opt=no-new-privileges \
    --user "$(id -u):$(id -g)" \
    -v /etc/passwd:/etc/passwd:ro \
    -v /etc/group:/etc/group:ro \
    -v "$HOME/.config/opencode:$HOME/.config/opencode" \
    -v "$HOME/.local/share/opencode:$HOME/.local/share/opencode" \
    -v "$HOME/.cache/opencode:$HOME/.cache" \
    -v "$HOME/.local/state/opencode/parallel/$(basename "$PWD"):$HOME/.local/state" \
    --device-cgroup-rule='c 189:* rmw' \
    --group-add plugdev \
    --group-add dialout \
    --device /dev/ttyACM0 \
    -v /dev/bus/usb:/dev/bus/usb \
    -v "$PWD:$PWD" \
    --workdir "$PWD" \
    opencode-embedded-user
```

If access is still denied, install your distribution's official ST-Link/J-Link udev rules or the official [stlink `49-stlink*.rules`](https://github.com/stlink-org/stlink/tree/master/config/udev/rules.d) on the host. You can also add a restrictive rule matching your actual USB IDs: ST-Link V2-1 uses `0483:374b`; ST-Link V3 commonly uses `0483:374e`. Use `GROUP="plugdev", MODE="0660", TAG+="uaccess"` and reload with `sudo udevadm control --reload && sudo udevadm trigger` before reconnecting the probe. Avoid `MODE="0666"`, which makes the probe world-writable.

For tighter access than the whole USB bus, mount only the current bus/device node and use `--device-cgroup-rule` for its device number (USB major `189`). Reconnecting the probe can change this node, so rerun `lsusb`. Do not use an ST-Link mass-storage symlink instead of the raw USB device node.

Inside the container, verify the probe and flash or debug:

```bash
st-info --probe
openocd -f interface/stlink.cfg -f target/stm32l4x.cfg -c "program build/firmware.elf verify reset exit"
# live debugging:
openocd -f interface/stlink.cfg -f target/stm32l4x.cfg   # GDB server on :3333
gdb-multiarch build/firmware.elf -ex "target remote localhost:3333"
```

Replace `stm32l4x.cfg` with the config matching your MCU (for example `stm32f1x.cfg`, `stm32g0x.cfg`).

`st-flash` supports `--connect-under-reset`, and reconnecting during read operations can hold or reset the target. Repeated `st-flash read` invocations are therefore not passive memory sampling; reconnecting can change the target state. For controlled live inspection, use one OpenOCD/GDB session and explicitly control execution:

```text
(gdb) monitor reset run
(gdb) monitor halt
(gdb) x/8xw 0x20000000
(gdb) monitor resume
```

### Serial console (USB CDC)

The `/dev/bus/usb` passthrough exposes the probe's debug interface, but **not its virtual COM port**. The host kernel creates that port as a separate character device, typically `/dev/ttyACM0`. No udev daemon runs in the container, and a non-root user with dropped capabilities cannot create the node manually. Pass the TTY device and its group additionally:

```bash
--device /dev/ttyACM0 --group-add dialout
```

The `docker run` command above includes the TTY device and `dialout` group for use with `picocom` or `minicom`. On most Debian/Ubuntu systems the host node is `root:dialout` with mode `0660`; confirm the actual device and group with `ls -l /dev/ttyACM*`. The device must exist before the container starts, and reconnecting the probe can change its device number, so restart the container if needed. A `--device-cgroup-rule` only authorizes access to a device; it does not create the device node inside the container.

For a typical 115200-baud console:

```bash
picocom -b 115200 /dev/ttyACM0
```

## Max image

The Max image adds Node.js, OpenJDK 17, Gradle, and Android build prerequisites. It expects an Android SDK at `/opt/android-sdk`:

```bash
docker build -f Dockerfiles/dockerfile_ubuntu_max_user -t opencode-max-user .
mkdir -p \
    "$HOME/.config/opencode" \
    "$HOME/.local/share/opencode" \
    "$HOME/.cache/opencode" \
    "$HOME/.local/state/opencode/parallel/$(basename "$PWD")" && \
docker run \
    --rm \
    -it \
    --cap-drop=ALL \
    --security-opt=no-new-privileges \
    --user "$(id -u):$(id -g)" \
    -v /etc/passwd:/etc/passwd:ro \
    -v /etc/group:/etc/group:ro \
    -v "$HOME/.config/opencode:$HOME/.config/opencode" \
    -v "$HOME/.local/share/opencode:$HOME/.local/share/opencode" \
    -v "$HOME/.cache/opencode:$HOME/.cache" \
    -v "$HOME/.local/state/opencode/parallel/$(basename "$PWD"):$HOME/.local/state" \
    -v "$HOME/Android/Sdk:/opt/android-sdk" \
    -v "$PWD:$PWD" \
    --workdir "$PWD" \
    opencode-max-user
```

Or use the launcher: `OPENCODE_IMAGE=opencode-max-user ./opencode-docker`.

Adjust `$HOME/Android/Sdk` to match your host Android SDK path.

## Advanced

### Custom container username

The images default to a container user named `opencode`. Override it when an image will be used without a host UID/GID override:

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

Mount the tools and USB bus into the container. A cgroup rule grants access to USB devices without making the entire container privileged. Works with any image; use `opencode-embedded-user` if you want OpenOCD and stlink tools available as well:

```bash
docker run --rm -it \
    --cap-drop=ALL \
    --security-opt=no-new-privileges \
    --device-cgroup-rule='c 189:* rmw' \
    --user "$(id -u):$(id -g)" \
    --group-add plugdev \
    -v /etc/passwd:/etc/passwd:ro \
    -v /etc/group:/etc/group:ro \
    -v "$HOME/.config/opencode:$HOME/.config/opencode" \
    -v "$HOME/.local/share/opencode:$HOME/.local/share/opencode" \
    -v /opt/st/stm32cubeide_2.0.0:/opt/st/stm32cubeide_2.0.0 \
    -v /opt/SEGGER:/opt/SEGGER \
    -v /dev/bus/usb:/dev/bus/usb \
    -v "$PWD:$PWD" \
    --workdir "$PWD" \
    opencode-embedded-user
```

For tighter access, mount only the specific USB device node and grant its device number instead of the whole USB bus.

## Checks

```bash
bash -n opencode-docker
shellcheck opencode-docker
hadolint Dockerfiles/dockerfile_ubuntu_user Dockerfiles/dockerfile_ubuntu_node_user Dockerfiles/dockerfile_ubuntu_max_user Dockerfiles/dockerfile_ubuntu_embedded_user
```

CI runs these checks, builds the Ubuntu, Node.js, and Embedded images, and verifies each OpenCode installation.
