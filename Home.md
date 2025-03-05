<h2>
<div align="center">

┏━━━━━━━━━━━━━━━━━┓<br>
AUNIX 📦 Installer That Does The Least  <br>
┗━━━━━━━━━━━━━━━━━┛

*Newcomers with time in hands are the ones confused. Experienced folks prefer scripts, either their own or others*

</div>
</h2>

## Safe ?
- **does not affect | alter the partition table**
  - it's user's responsibility to take care of [requirements](requirements) before using the script.
- **does not affect existing Operating Systems**
  - Yes, the script will not affect any **Windows, linux** or any other OS.

### Code Base is a complete Mess

- Yes, and that was intentional.
- I may consider rewriting it the proper way in future, but this one will remain the way it is.

## Features
- **You choose, which package gets installed**
- **Can be used from any working GNU/Linux Distro [Already installed | Live image].**
  - i.e. **ISO | Live image is not a necessity.**
- Also, supports **Portable installation on external drive**.
  - no extra steps required.
  - both external and internal drives are treated as first class citizen.
- **Multiple distros can be installed:**
    - On the same block device (partition or volume).
    - Without deciding how much space each distro gets.
- **Automatically detects and support**:
    - LUKS
    - LVM 
    - LVM-RAID
    - Nested Volumes
    - & Combination

# For Instructions Follow The [Sidebar &rarr;](_Sidebar)

> Please, Go through the whole wiki. Instructions may change in future

> Before installing any Distribution going through their respective documentation is recommended

### ShellCheck Output

```sh
In i.sh line 27:
  $@ || YELL "$@"
  ^-- SC2068 (error): Double quote array expansions to avoid re-splitting elements.


In i.sh line 348:
  . "${HOME}/.nix-profile/etc/profile.d/nix.sh"
    ^-- SC1091 (info): Not following: ./.nix-profile/etc/profile.d/nix.sh was not specified as input (see shellcheck -x).


In i.sh line 384:
  . "${GP}/etc/profile"
    ^-----------------^ SC1091 (info): Not following: ./etc/profile was not specified as input (see shellcheck -x).
```

## Mirrors

- **[GitHub](https://github.com/imxade/aunix)**

- **[CodeBerg](https://codeberg.org/zz/sh)**

### Thanks to the Community for Maintaining :
    
[ARCH](https://archlinux.org), 
[VOID](https://voidlinux.org),
[ARTIX](https://artixlinux.org),
[GENTOO](https://www.gentoo.org),
[FUNTOO](https://www.funtoo.org),
[ALPINE](https://alpinelinux.org),
[NIXOS](https://nixos.org),
[GUIX](https://guix.gnu.org)

*This project only leverages their work.*

### Disclaimer

The registered trademark Linux(R) is used pursuant to a sub-license from the Linux Foundation, the exclusive licensee of Linus Torvalds, owner of the mark on a worldwide basis.
