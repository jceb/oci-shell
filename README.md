# oci-shell

A Nushell utility for inspecting, extracting, and opening an interactive shell
inside the extracted filesystem of Docker / OCI images without running the
container.

## Prerequisites

- [Nushell](https://www.nushell.sh/) (`nu`)
- [Docker](https://www.docker.com/) (`docker`)
- `tar` and `mktemp`

## Installation

Place `oci-shell` somewhere in your `$PATH` and ensure it is executable:

```sh
chmod +x oci-shell
```

## Usage

```sh
oci-shell <subcommand> [flags] <image>
```

Running `oci-shell` with no arguments displays the help message.

### Subcommands

#### `open` (alias: `o`)

Extract an image to a temporary directory and launch an interactive shell inside
it. By default, the temporary directory is cleaned up when the shell exits.

```sh
oci-shell open <image> [--shell(-s) <shell>] [--keep(-k)]
```

- `--shell`, `-s`: Command to run as the shell (default: `nu`).
- `--keep`, `-k`: Keep the temporary directory after exiting and output its
  path.

**Examples:**

```sh
# Open image filesystem in Nushell
oci-shell open alpine:latest

# Open image filesystem in bash and keep the temporary directory
oci-shell o -s bash -k ubuntu:24.04
```

#### `list` (alias: `ls`)

List all files in an image's flattened filesystem.

```sh
oci-shell list <image>
```

**Example:**

```sh
oci-shell ls alpine:latest
```

#### `extract` (alias: `x`)

Extract the contents of an image's filesystem.

```sh
oci-shell extract <image> [--output(-o) <path>]
```

- `--output`, `-o`: Directory to extract the image into (must exist). If
  omitted, extracted file contents are written to stdout (`tar -xO`).

**Example:**

```sh
mkdir ./rootfs
oci-shell extract -o ./rootfs alpine:latest
```

#### `save` (alias: `s`)

Save an image as a tar archive (wraps `docker save`) and output the binary
stream to stdout.

```sh
oci-shell save <image>
```

**Example:**

```sh
oci-shell save alpine:latest > alpine.tar
```
