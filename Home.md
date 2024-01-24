<h1>

<div align="center">

┏━━━━━━━━━━━━━━━━━━━━━┓<br>
AUNIX 📦 A__ Distro Installer  <br>
┗━━━━━━━━━━━━━━━━━━━━━┛

*That Does The Least*

</div>

</h1>

## Safe ?
- **does not affect | alter the partition table**
  - it's user's responsibility to take care of [requirements](requirements) before using the script.
- **does not affect existing Operating Systems**
  - Yes, the script will not affect any **Windows, linux** or any other OS.

## Features
- **You choose, which package gets installed**
- **Can be used from any working GNU/Linux Distro [Already installed | Live image].**
  - i.e. **ISO | Live image is not a necessity.**
- Also, supports **Portable installation on external drive**.
  - no extra steps required.
  - both external and internal drives are treated as first class citizen.
- **Multiple distros can be installed :**
    - on same block device [partition | volume ]
    - simultaneously by executing `i.sh` multiple times
- **Automatically detects and support**:
    - LUKS
    - LVM 
    - LVM-RAID
    - Nested Volumes
    - & Combination

<h1>
    
For Instructions Follow That [Sidebar &rarr;](_Sidebar)

</h1>

> Source code: **[here](https://codeberg.org/zz/sh)**

> Mirror: **[GitHub](https://github.com/imxade/aunix)**

> Create issues **[here](https://codeberg.org/zz/sh/issues)**

> Continuation of **[Aunix on GitLab](https://gitlab.com/z.z/sh)**

> Please, Go through the whole wiki. Instructions may change in future.

> Before installing any Distribution going through their respective documentation is recommended.

### ShellCheck Output

```sh
Line 23:
  $@ || DIE "$@"
  ^-- SC2068 (error): Double quote array expansions to avoid re-splitting elements.
 
Line 27:
  $@ || YELL "$@"
  ^-- SC2068 (error): Double quote array expansions to avoid re-splitting elements.
 
Line 362:
  . "${HOME}/.nix-profile/etc/profile.d/nix.sh"
    ^-- SC1091 (info): Not following: ./.nix-profile/etc/profile.d/nix.sh was not specified as input (see shellcheck -x).
 
Line 398:
  . "${GP}/etc/profile"
    ^-- SC1091 (info): Not following: ./etc/profile was not specified as input (see shellcheck -x).
```

<h3>
    Thanks to the Community for Maintaining :
</h3>
    
[ARCH](https://archlinux.org) 
[VOID](https://voidlinux.org)
[ARTIX](https://artixlinux.org)
[GENTOO](https://www.gentoo.org)
[FUNTOO](https://www.funtoo.org)
[ALPINE](https://alpinelinux.org)
[NIXOS](https://nixos.org)
[GUIX](https://guix.gnu.org)

*This project only leverages their work.*

<h3>
    Disclaimer
</h3>

The registered trademark Linux(R) is used pursuant to a sub-license from the Linux Foundation, the exclusive licensee of Linus Torvalds, owner of the mark on a worldwide basis.
