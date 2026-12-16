# Hyprnux packages

The recipes of the Hyprnux packages for Arch Linux. Each folder is named after
its package and holds its `PKGBUILD`, and nothing else: the code of a package
is in another repository.

- `hyprglass`: [hyprnux/hyprglass](https://github.com/hyprnux/hyprglass). The
  recipe fetches the tag of its `pkgver` itself.
- `hyprsnapedge`: [hyprnux/hyprsnapedge](https://github.com/hyprnux/hyprsnapedge).
  The recipe fetches the tag of its `pkgver` itself.
- `hyprnux-wallpapers`:
  [hyprnux/hyprnux-wallpapers](https://github.com/hyprnux/hyprnux-wallpapers),
  at the tag of the recipe's `pkgver`.
- `hyprnux-droplet` and `hyprnux-droplet-gui`:
  [hyprnux/hyprnux-droplet](https://github.com/hyprnux/hyprnux-droplet), at
  the tag of the recipe's `pkgver`.
- `hyprnux-store` and `hyprnux-store-editorial`:
  [hyprnux/hyprnux-store](https://github.com/hyprnux/hyprnux-store), each in
  the folder of its name, at the tag of the `hyprnux-store` recipe's `pkgver`.
- `hyprnux-voice`:
  [hyprnux/hyprnux-voice](https://github.com/hyprnux/hyprnux-voice), at the
  tag of the recipe's `pkgver`.
- `quickshell`: [Quickshell](https://git.outfoxxed.me/quickshell/quickshell),
  Arch's recipe of `extra/quickshell` forked, so that it is built again each
  time Arch moves Qt. The recipe fetches the release of its `pkgver` itself.
- `hyprnux-camera-dkms`, `hyprnux-camera-ir-dkms`,
  `hyprnux-camera-relay`, `hyprnux-camera-stack`, `hyprnux-camera-tuning`,
  `hyprnux-gaze` and `hyprnux-gaze-profile-ipu6-hm1092`:
  [hyprnux/hyprnux-camera](https://github.com/hyprnux/hyprnux-camera), each
  in the folder of its name.
- `hyprnux-cursors`, `hyprnux-desktop-sync`, `hyprnux-fonts`,
  `hyprnux-gtk-theme`, `hyprnux-palette`, `hyprnux-qt-style` and
  `xdg-desktop-portal-hyprnux`:
  [hyprnux/hyprnux-toolkit](https://github.com/hyprnux/hyprnux-toolkit), each
  in the folder of its name.

## Build a package

A recipe builds from a commit, never from a clone: a working tree can hold
uncommitted work that would ship in the package, so every `PKGBUILD` stops when
a `.git` is above it. Export the folder from the commit you want, and build in
the export:

```bash
git clone https://github.com/hyprnux/hyprnux-packages
mkdir build
git -C hyprnux-packages archive HEAD <package> | tar -x -C build
cd build/<package>
BUILDDIR=~/.cache/makepkg makepkg
```

`BUILDDIR` keeps makepkg's work out of the folder, which some recipes require.

`hyprglass` and `hyprsnapedge` build this way as they are: their recipes fetch
their code.

`hyprnux-wallpapers` installs files of its code's repository and expects them
in the same folder. Export the tag of the recipe's `pkgver` from that
repository into the folder before running makepkg:

```bash
git clone https://github.com/hyprnux/hyprnux-wallpapers
git -C hyprnux-wallpapers archive v<pkgver> | tar -x -C build/hyprnux-wallpapers
```

`hyprnux-droplet` builds its two packages from the Cargo workspace at the root
of its code's repository, which its recipe expects in the same folder. Export
the tag of the recipe's `pkgver` from that repository into the folder before
running makepkg:

```bash
git clone https://github.com/hyprnux/hyprnux-droplet
git -C hyprnux-droplet archive v<pkgver> | tar -x -C build/hyprnux-droplet
```

`hyprnux-store` and `hyprnux-store-editorial` each build from the folder of
their name in their code's repository, which their recipe expects in the same
folder; keep the two folders side by side in `build`. Export both folders from
the tag of the `hyprnux-store` recipe's `pkgver` before running makepkg:

```bash
git clone https://github.com/hyprnux/hyprnux-store
git -C hyprnux-store archive v<pkgver> hyprnux-store | tar -x --strip-components=1 -C build/hyprnux-store
git -C hyprnux-store archive v<pkgver> hyprnux-store-editorial | tar -x --strip-components=1 -C build/hyprnux-store-editorial
```

The seven recipes whose code is in `hyprnux-toolkit` do not build this way.
Each expects its recipe and its code merged in one folder,
`packages/<package>/`, beside the other folders of the toolkit (a recipe
reaches a crate it builds with as `../<crate>`), and the toolkit's `LICENSE-*`
files two folders above the recipe. These packages are built by Hyprnux's
packaging tooling from an exported folder (not part of this repository); that
tooling lays the tree out.

Two steps of a recipe belong to that tooling and not to this repository: the
check that no link ships in a package's `settings.d`, which the tooling runs
on the exported folder, and the Settings pages hook that ends the
`hyprnux-droplet`, `hyprnux-pets` and `hyprnux-store` recipes, which signs their pages. Built alone as above, a recipe
that calls the hook says so and skips it: the page ships without its
attestation and Settings keeps it locked. Keep the folders in a parent that is
not itself named `packages`: inside such a folder the hook is required, and a
missing one fails the build.

## Add the Hyprnux repository

Hyprnux has its own pacman repository, named `hyprnux-testing`. It is signed, so pacman can check every package. You add it once per machine, in three steps:

1. **Show the key and check the fingerprint.** Get the repository key and look at it:

   ```bash
   curl -fsSLO https://www.hyprnux.org/hyprnux.gpg
   gpg --show-keys hyprnux.gpg
   ```

   `pub` is the first line of the key's description; the line under it must read:

   ```text
   BF3FA18AE63F226028A83A2E3DA59F85B9821E2C
   ```

   That line is the key's fingerprint, its identifier. If yours is different, stop.

2. **Trust the key.** Tell pacman to trust it:

   ```bash wrap
   sudo pacman-key --add hyprnux.gpg
   sudo pacman-key --lsign-key BF3FA18AE63F226028A83A2E3DA59F85B9821E2C
   ```

3. **Add the repository to `pacman.conf`.** Add this to `/etc/pacman.conf`, above the line `[core]`. Hyprnux's own packages are found first, because pacman takes a package from the first repository that has it.

   ```ini
   [hyprnux-testing]
   SigLevel = Required DatabaseRequired
   Server = https://repo.hyprnux.org/$repo/os/$arch
   ```

## License

The recipes are under the MIT license (`LICENSE-MIT`). Each package carries the
license of its code, which its `PKGBUILD` names.
