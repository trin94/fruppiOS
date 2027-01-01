# Pollen and fruppiOS

**1 January 2027.** Keep [Umbriel as the primary desktop and niri as the fallback][defaults]. The Noctalia team
[made the Pollen repository public][announcement] today. There's no release or announced release date yet.
[Upstream recommends a VM][preview] for trying the development build via Arch, NixOS or a source build.

The [Fedora 45 build][build] that morning installed Noctalia 5.8.0 from Fedora updates. Terra supplied Noctalia
Greeter 1.7.3, Umbriel 1.1.0 and its portal 1.1.0. All 11 [image checks][checks] passed. They don't exercise
[graphical login, screen sharing or locking on suspend][vm].

## What changes upstream

- **Shell.** [Noctalia Shell 5.8.0][shell-release] is the latest release. It [supports niri and Umbriel][shell].
  The [team plans][announcement] to maintain it with fixes and minor improvements. New desktop work goes into Pollen.
- **Compositor.** [Pollen runs its own desktop on Umbriel][session]. There's no documented niri session for Pollen.
  [Umbriel, its portal and Luciole moved development to Pollen][announcement]. Umbriel and Luciole still run separately.
- **Packages.** Pollen's [source version][version] is `0.1.0`. The [packaging guide][packages] uses one version across
  split packages. Even standalone Umbriel needs the matching `pollen-toolkit`. Terra's [Umbriel][umbriel] and
  [portal][portal] RPM specs still target `1.1.0` from the old repositories. Terra's upgrade path is unclear.
- **Login.** The team [archived Noctalia Greeter][old-greeter], which [fruppiOS uses with greetd][recipe].
  [Evaluate a lightweight graphical replacement][plan] in a VM. [Pollen Greeter][greeter] can lock Umbriel
  while the current login manager stays in place. Sign-in at boot through Pollen needs the experimental `pollen-login`,
  a dedicated account and two PAM policies.

## Before trying a Pollen session

1. Keep `noctalia.service` out of Pollen. [fruppiOS starts it globally][unit] through `graphical-session.target`.
   [Pollen's systemd unit][pollen-unit] also starts that target alongside its own desktop, so removing an Umbriel
   autostart entry alone wouldn't prevent two shells.
2. [Back up `~/.config/umbriel`][migration]. Pollen reads it, but Noctalia settings don't carry over. Remove any
   Noctalia autostart and replace `noctalia msg` shortcuts with `pollen-msg` commands. To switch back, restore the
   backup and choose Umbriel at login. [Image rollback leaves home files alone][rollback].

[defaults]: ../README.md#desktop-defaults
[announcement]: https://github.com/noctalia-dev/pollen/discussions/16
[preview]: https://pollendesktop.com/
[build]: https://github.com/trin94/fruppiOS/actions/runs/53098169224/job/164424802804
[checks]: ../tests/test.sh
[vm]: vm-acceptance.md
[shell-release]: https://github.com/noctalia-dev/noctalia/releases/tag/v5.8.0
[shell]: https://noctalia.dev/shell
[session]: https://github.com/noctalia-dev/pollen/blob/8c841cdb1f28384b2f5bb8dd9da8407dff768659/session/README.md
[version]: https://github.com/noctalia-dev/pollen/blob/8c841cdb1f28384b2f5bb8dd9da8407dff768659/VERSION
[packages]: https://github.com/noctalia-dev/pollen/blob/8c841cdb1f28384b2f5bb8dd9da8407dff768659/PACKAGING.md
[umbriel]: https://github.com/terrapkg/packages/blob/8767019b696452cdcf54bb6c337077c4f5f472cb/anda/desktops/umbriel/stable/umbriel.spec
[portal]: https://github.com/terrapkg/packages/blob/8767019b696452cdcf54bb6c337077c4f5f472cb/anda/desktops/umbriel/xdg-desktop-portal-umbriel/xdg-desktop-portal-umbriel.spec
[old-greeter]: https://github.com/noctalia-dev/noctalia-greeter
[recipe]: ../recipes/recipe.yml
[plan]: https://github.com/trin94/fruppiOS/issues/41
[greeter]: https://github.com/noctalia-dev/pollen/blob/8c841cdb1f28384b2f5bb8dd9da8407dff768659/greeter/README.md
[unit]: adr/0003-noctalia-runs-as-a-user-unit.md
[pollen-unit]: https://github.com/noctalia-dev/pollen/blob/8c841cdb1f28384b2f5bb8dd9da8407dff768659/session/umbriel@pollen.service.in
[migration]: https://github.com/noctalia-dev/pollen/blob/8c841cdb1f28384b2f5bb8dd9da8407dff768659/docs/first-login.md
[rollback]: ../README.md#rollback
