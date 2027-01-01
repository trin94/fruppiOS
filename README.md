# fruppiOS [![bluebuild build badge](https://github.com/trin94/fruppios/actions/workflows/build.yml/badge.svg)](https://github.com/trin94/fruppios/actions/workflows/build.yml)

> [!WARNING]
> fruppiOS is in very early development. Expect breaking changes.
> Use it at your own risk.

fruppiOS is a minimal Fedora Atomic desktop for one person on their own
machine. It pairs **Umbriel** with **Noctalia** and keeps **niri** as a fallback.

The image provides the desktop, system packages and system configuration.
It stays close to upstream defaults. You choose your GUI apps with
[Flatpak](#flatpak) and terminal tools with [Nix](#nix). Your apps, tools
and [personal settings](#your-own-session) survive updates and rollback.

**The base system downloads updates automatically and applies them when
you reboot. You update your apps and tools yourself.**

[Quickstart](#quickstart) · [Desktop defaults](#desktop-defaults) ·
[Updates and rollback](#updates-and-rollback) · [Building](#building)

## Quickstart

Start from an existing Fedora Atomic installation, such as Silverblue.
Keep these steps handy on another device. fruppiOS ships without a browser.

### 1. Switch to fruppiOS

Use `45` to stay on Fedora 45. `latest` follows Fedora release changes.
The first switch can't verify the image because the signing key comes
with fruppiOS.

```bash
sudo bootc switch ghcr.io/trin94/fruppios:45
sudo systemctl reboot
```

### 2. Enable image verification

Choose **Umbriel** at login and press **Super+Return** to open Kitty.
In niri, press **Super+T** to open Ptyxis. Switch again to verify the
image and all future updates:

```bash
sudo bootc switch --enforce-container-sigpolicy ghcr.io/trin94/fruppios:45
sudo systemctl reboot
```

### 3. Install a browser

After the second reboot, run the browser commands in
`~/fruppiOS-first-steps.txt` to add Flathub and install Firefox.
Each account gets this file once, on first login. You can delete it afterward.

Press **Super** in Umbriel or **Super+D** in niri to open the launcher,
then select Firefox. New apps show up without logging out.

## Desktop defaults

**Umbriel** is the primary desktop. To enable HDR, edit your
[Umbriel configuration](#umbriel). If you need **niri**, select it in
Noctalia Greeter. It remembers your last session. There's no autologin.

| Action | Umbriel | niri (fallback) |
| --- | --- | --- |
| Open a terminal | Super+Return (Kitty) | Super+T (Ptyxis) |
| Open the launcher | Super | Super+D |

In niri, **Super+Alt+L** locks the screen and **Super+Shift+/** shows the
hotkey overlay.

Both sessions use Nautilus for files and Noctalia for the bar, launcher,
lock screen and polkit prompts. Your first login creates the standard home
directories. Your keyring unlocks at login and the screen locks on suspend.

Umbriel uses its own portal for screen sharing and GTK for file dialogs.
niri uses GNOME portals for both.

## Flatpak

fruppiOS adds no Flatpak remotes. Switching keeps your apps and remotes.
To remove Silverblue's Fedora remotes:

```bash
flatpak remote-delete --system fedora
flatpak remote-delete --system fedora-testing
```

Update your apps with:

```bash
flatpak update -y
```

## Nix

The Nix daemon runs with flakes and `nix-command` enabled. The image
doesn't pin `nixpkgs`. You manage your own profiles.

The store and profiles live under [`/var/nix`, mounted at `/nix`](docs/adr/0001-nix-store-bind-mounted-from-var.md).
New to Nix? Start with [First steps](https://nix.dev/tutorials/first-steps/).

## Your own session

If you don't have a personal configuration yet, copy the defaults for your
desktop. Both desktops reload your changes live. Image updates leave your
copy alone.

### Umbriel

```bash
mkdir -p ~/.config/umbriel
cp /usr/share/umbriel/config.toml ~/.config/umbriel/config.toml
```

HDR is off by default. Enable it in `~/.config/umbriel/config.toml`.

### niri

```bash
mkdir -p ~/.config/niri
cp /etc/niri/config.kdl ~/.config/niri/config.kdl
```

### Noctalia

[Noctalia starts and stops with your session](docs/adr/0003-noctalia-runs-as-a-user-unit.md).
Don't also start it from your desktop configuration. You'd get two copies.
To change how it runs for your account:

```bash
systemctl --user mask noctalia.service     # no bar from the next login on
systemctl --user unmask noctalia.service   # bar is back
systemctl --user edit noctalia.service     # drop-in under ~/.config/systemd/user/
```

## Updates and rollback

Ten minutes after boot and then daily, `rpm-ostreed-automatic.timer` checks
your tag and stages updates for the next reboot. You decide when to reboot.

```bash
sudo bootc status      # booted, staged, rollback
```

### Rollback

To boot the previous base system next time:

```bash
sudo bootc rollback
sudo systemctl reboot
```

Rollback only swaps the base system. Back up your home directory, Flatpak
apps and Nix store separately. They stay under `/var`.

- Each deployment has its own `/etc`. If you add a Wi-Fi profile or change a
  password after an update, rolling back brings back the old settings.
- Across major releases, a newer Nix daemon may migrate its database to a
  format an older daemon can't read.

### Fedora releases and signatures

The `45` tag gets daily rebuilds. Older tags such as `44` stay published
but stop getting updates. To upgrade, repeat [step 2](#2-enable-image-verification)
with the new numbered tag.

CI signs every published image with [cosign](https://github.com/sigstore/cosign).
To verify an image yourself, use `cosign.pub` from this repository:

```bash
cosign verify --key cosign.pub ghcr.io/trin94/fruppios:45
```

## Building

The [recipe](recipes/recipe.yml) starts with Fedora's `base-atomic`.
Umbriel and Noctalia Greeter come from Terra. To build and test locally,
install `just` and Podman. Formatting also needs `uv`.

```bash
just build
just test localhost/fruppios:latest
just format
```

`just build` starts your Podman socket and runs BlueBuild in a container.
For graphical login and desktop checks, see [VM acceptance](docs/vm-acceptance.md).

[CI](.github/workflows/build.yml) builds and tests on code pushes and daily
at 06:00 UTC. Only passing builds from the default branch get published,
signed and pulled back for verification. Formatting runs separately on
every push and doesn't block publishing.

## Possible additions

Neither works today. I won't build them myself, but contributions are welcome:

- **Homebrew** as another way to install terminal tools.
- **GUI apps through Nix**, including the desktop integration they need.

## Acknowledgements

fruppiOS mostly glues existing projects together with an image recipe and a
few integration changes.

Thanks to the people behind:

- [Fedora Atomic](https://fedoraproject.org/atomic-desktops/),
  [bootc](https://bootc.dev/bootc/), and
  [rpm-ostree](https://coreos.github.io/rpm-ostree/) for the base system
  and update tools.
- [BlueBuild](https://blue-build.org/) for the image build tooling.
- [Umbriel](https://github.com/noctalia-dev/pollen/tree/main/umbriel),
  [niri](https://github.com/niri-wm/niri) and
  [Noctalia](https://noctalia.dev/) for the desktop.
- [Nix](https://nix.dev/) and [Flatpak](https://flatpak.org/) for the tools
  to build the user environment.
- [Terra](https://terrapkg.com/) for the packages it provides.
