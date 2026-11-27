# Hyprnux packages

The recipes of the Hyprnux packages for Arch Linux. Each folder is named after
its package and holds its `PKGBUILD` and the files that install with it. The
code of a package is in its own repository; this one says how it is packaged.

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

Some recipes install files of their code's repository and expect them in the
same folder, `hyprnux-wallpapers` for one. Export the tag of the recipe's
`pkgver` from that repository into the folder before running makepkg:

```bash
git clone https://github.com/hyprnux/hyprnux-wallpapers
git -C hyprnux-wallpapers archive v<pkgver> | tar -x -C build/hyprnux-wallpapers
```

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
