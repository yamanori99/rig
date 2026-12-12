# rig

[日本語](README.ja.md)

Set up the same development environment on your Mac and Linux machines: the
login shell and its settings, the packages for the machine's role, and SSH
between the machines.

> [!CAUTION]
> rig is experimental software developed by one person for a small set of their
> own machines. It changes the login shell, installs packages with Homebrew or
> apt, and changes system settings with `sudo` (Remote Login, Remote Management,
> sleep, a Thunderbolt bridge). Its commands, host files and the behaviour of
> `apply` may still change incompatibly between 0.x versions. Please bear this
> in mind before you run it on machines you care about.

`rig apply` shows what it would do and changes nothing; `rig apply -y` makes the
changes, and `rig apply --undo -y` reverses them.

## 1. Requirements

- macOS on Apple silicon, or Debian/Ubuntu on x86_64 or arm64 (the platforms
  with release binaries; elsewhere, build from source, section 8).
- `curl` and `tar`.
- On macOS, [Homebrew](https://brew.sh/), loaded in the shell that runs `rig`.
  rig does not install Homebrew or apt.

  ```bash
  eval "$(/opt/homebrew/bin/brew shellenv)"
  ```

## 2. Install

```bash
curl -fsSL https://raw.githubusercontent.com/yamanori99/rig/main/install.sh | sh
```

This puts `rig` in `~/.local/bin` and adds that directory to the zsh and bash
startup files. The terminal that ran the installer does not have it on `PATH`
yet: call `~/.local/bin/rig` there, or open a new terminal. No Rust is needed;
the binary carries its templates and writes them to disk on first run.

To choose the directory or the version, set the variable on the `sh` side of the
pipe (on the `curl` side it has no effect):

```bash
curl -fsSL https://raw.githubusercontent.com/yamanori99/rig/main/install.sh \
  | RIG_BIN_DIR=/tmp/rig-bin RIG_VERSION=vX.Y.Z sh
```

Releases: <https://github.com/yamanori99/rig/releases>

## 3. Set up a machine

```bash
rig init -R workstation   # or: -R compute (section 5)
rig apply                 # preview
rig apply -y
rig status
```

`rig init` writes the host file `~/.rig-hosts/<name>.toml`, where `<name>` is
the short hostname (`hostname -s`); `rig apply` finds this machine's host file
by the same name. rig never changes the OS hostname, so set it first (on a Mac:
System Settings > General > Sharing, Local Hostname, without `.local`), or pass
`--name` to `init`.

`init` does not overwrite an existing file: `File exists` means the host file is
already there, and `init` need not be run again. If you keep `~/.rig-hosts/` in
git, clone it instead of running `init`.

To apply the shell and SSH settings without installing packages, run `rig apply
-y --skip-packages`.

## 4. Connect machines over SSH

Skip this section for a single machine.

1. Put the host files of all the machines in `~/.rig-hosts/` on each machine. A
   host's `[[ssh]]` entries (alias, address, `lan`, `vpn` or `thunderbolt`) say
   how to reach that host, so they go in the file of the machine you connect
   **to** (see `hosts/examples/`).
2. Set up each machine as in sections 2 and 3, and run `rig apply -y` on each.
   This writes `~/.ssh/config.d/rig.conf`.
3. Make the machines reachable (same LAN, Thunderbolt or VPN). On macOS 12.1 or
   later, `apply` for the `compute` role turns on Remote Management (`:5900`);
   allow it once in System Settings > General > Sharing > Remote Management (not
   Screen Sharing).
4. On each machine that connects out:

   ```bash
   rig host check     # TCP/22, then ssh
   rig host keys -y   # if ssh failed (password once per new peer)
   rig host check     # ssh ok
   ```

`rig host keys -y` creates `~/.ssh/id_ed25519` if it is missing and copies it
to the peers. Keys are copied one way only, so run these on every machine that
should connect to the others. After adding or editing a host file, run `rig
apply -y` again (or `rig host ssh-config -y`) to update
`~/.ssh/config.d/rig.conf`.

## 5. Roles

| Role | Machine | Shell | Features |
| --- | --- | --- | --- |
| `workstation` | with a display | zsh | GUI apps, Cursor settings |
| `compute` | without a display | bash | Remote Login and Management, no sleep |

On macOS the login shell is Homebrew's zsh or bash, not `/bin/zsh` or
`/bin/bash`. A host file can add or remove package sets and override single
features; the role files are in `roles/` and the examples in `hosts/examples/`.

## 6. Commands

```text
init, i       Write ~/.rig-hosts/<name>.toml
apply, a      Apply this host (preview; -y writes; --undo -y reverses)
status, s     Show this machine
host, h       list | check | keys | ssh-config
update        Install a newer release (preview; -y installs)
root          Print the data directory

-r, --root    Data directory (default: checkout, RIG_ROOT, or unpacked files)
-v            Version
-h, --help    Help (--help is longer)
```

`rig COMMAND --help` explains each command. Most commands print the data
directory on stderr.

## 7. Files, update and uninstall

`rig apply` reads the host files in `~/.rig-hosts/` (a real directory, not a
link), not the examples in the data directory. The data directory is the first
line of `rig root`: `~/Library/Application Support/dev.rig.rig/product/` on
macOS, usually `~/.local/share/rig/product/` on Linux, or the checkout when
`rig` runs inside one.

```text
~/.rig-hosts/        your host files
$(rig root)/
  overlay/           your own shell, tmux and Cursor additions
  hosts/examples/    examples (do not edit)
  templates/         defaults (do not edit)
  roles/
  packages/
```

`rig update -y` replaces only `~/.local/bin/rig`; `~/.rig-hosts/` and `overlay/`
are kept, and the templates are refreshed on the next run of a newer version.

To uninstall, first run `rig apply --undo -y` if you want the shell settings
undone (add `-p` to remove the role's packages too), then:

```bash
curl -fsSL \
  https://raw.githubusercontent.com/yamanori99/rig/main/uninstall.sh | sh
```

This removes `~/.local/bin/rig` and keeps `~/.rig-hosts/` and the data directory
(with `overlay/` and the state). Set `RIG_PURGE=1` on the `sh` side to remove
the data directory as well; `~/.rig-hosts/` is never removed.

## 8. Development

Building needs [Rust](https://rustup.rs/).

```bash
git clone https://github.com/yamanori99/rig.git
cd rig
RIG_FORCE_SOURCE=1 ./install.sh   # or: cargo install --path crates/rig --force
```

Inside a checkout, `rig` uses the checkout's files instead of the embedded ones.
Pushing a tag `v*` builds and publishes the release binaries with GitHub
Actions. Linux can be checked in Apple `container`
([testenv/apple-container/README.md](testenv/apple-container/README.md)):

```bash
./testenv/apple-container/scripts/up.sh --smoke
./testenv/apple-container/scripts/up.sh --smoke --from-release
```

Before pushing, run `gitleaks protect --staged -c .gitleaks.toml`.

## License

[MIT](LICENSE)
