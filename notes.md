

> **LUKS2** is not supported. So, wait for grub's full support

> Install **os-prober** to boot other Operating systems, example: **windows**

> During installation **encrypted devices** must remain **open**, to get detected by the script

|To use a custom config for: |inside a directory named *`asset/`* place it as: |recommendation: |
|-----|----|----|
|portage |`make.conf` | |
|linux-kernel |`.config` |Incase that's not provided, a config will be generated with [localyesconfig](https://www.kernel.org/doc/Documentation/admin-guide/README.rst). <br> So, be sure to connect all your hardware and load needed kernel modules before executing **i.sh**. <br> But still it cannot be assured that the kernel will get compiled successfully. <br> So, one may have to [chroot](chroot) and configure/compile it manually. |
|post installation script |`post.sh` | Better to execute it manually after a successful boot. <br> Must be vaild for **Posix sh**. <br> Unsupported for GUIX. <br> For NixOS 1st line should be : ``` /nix/var/nix/profiles/system/activate ``` |

> During installation everything from `asset/` directory gets copied to `/tmp` of newly created rootfs,
> - To access these files from **`post.sh`** add `/tmp/` before there names

