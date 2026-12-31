# xenz-pkg-repo
package repository for xenzmil os

Package definitions live under `category/name/pkg_config.yml`. The locked
configuration pins an upstream Git commit and records patch digests. Xenz
prepares source by invoking `packagepatch apply`, then executes the declared
build and install steps itself.

The initial `sys-apps/openrc` recipe pins upstream OpenRC 0.64.4 and uses its
Meson build. It selects `/bin/dash` for service script execution, enables
parallel startup by default, and includes an overlay that asks before removing
a stale PID file or resetting a service to stopped with `zap`. The pinned
upstream already caches the service dependency tree and checks its source and
configuration files for changes before reusing that cache.

`sys-devel/ninja` pins upstream 1.13.2 and uses Ninja's Python bootstrap to
build its standalone executable. Its unit suite is built through the
upstream-supported CMake route and passes in the package development checks.

`sys-devel/meson` pins upstream 1.13.1 and installs the Python package and
command into `DESTDIR` with setuptools. The recipe rewrites the installed
script interpreter line to `/usr/bin/env python3` so the installed command
does not depend on the build host's Python path. Python provides the runtime
and Ninja is the default backend dependency.

`sys-devel/pkgconf` pins upstream 3.0.9, builds and tests with Meson, and
installs `pkg-config` as a symlink to `pkgconf`. Its overlay corrects the
upstream Meson project version metadata, which otherwise reports 3.0.8 for the
3.0.9 release.

`dev-lang/python` pins CPython 3.14.11, builds a shared interpreter with
ensurepip, and stages the interpreter and pip under `/usr`. The build was
checked with the ensurepip, venv, sysconfig, and platform tests, and its staged
interpreter imported the enabled standard extension modules.

The package installs into the merged `/usr` layout and relies on Xenz to set
`DESTDIR` during installation. `dependencies.yml` declares its build and
runtime dependencies for the Xenz index and resolver; it does not extend
packagepatch's source manifest.

The newer base system recipes cover compression, core libraries, build
utilities, and the standard userland. All of them stage into the merged `/usr`
layout with Xenz's `DESTDIR`; Autotools and Make recipes pass it to their
install targets, while Meson recipes rely on the environment value that Meson
reads during install.

`sys-libs/zlib` pins 1.4, `sys-libs/xz` pins 5.8.5, and `sys-libs/bzip2` pins
1.0.8. bzip2 uses an overlay patch so `make install` honors `DESTDIR`, installs
manual pages under `share/man`, and creates relative helper symlinks; its
recipe also installs the shared library and soname links from
`Makefile-libbz2_so`.

`sys-libs/expat` pins 2.11.0 and builds from the `expat` subdirectory after
`buildconf.sh`. `sys-libs/libffi` pins 3.8.3. `sys-libs/libuuid` pins
util-linux 2.42.4 and enables only the Meson `libuuid` target. `sys-libs/libcap`
pins 2.78 from the upstream `v1.2.78` tag and builds the shared capability
libraries and tools without Go, PAM, or gperf. `sys-libs/ncurses` pins 6.4,
builds wide-character libraries with `--with-termlib`, installs the terminfo
database, pkg-config files, the `/usr/lib/terminfo` compatibility symlink, and
non-wide `libncurses`, `libtinfo`, `libform`, `libmenu`, and `libpanel` links
for programs that probe those library names.
`sys-libs/readline` pins 8.3 and is configured to link the shared wide
`ncursesw` termcap library.

`sys-libs/sqlite` pins 3.55.0, builds a shared library and the `sqlite3` shell
against readline and zlib, disables Tcl, and installs `sqlite3.pc`.
`sys-libs/openssl` pins 4.1.1, configures shared libraries with `/etc/ssl` as
`OPENSSLDIR`, and installs software, SSL configuration directories, and man
pages. `sys-libs/libxcrypt` pins 4.5.2 and provides `libcrypt.so.2` for PAM and
Perl. `sys-libs/gdbm` pins 1.26, builds the compatibility library, and omits
readline support. `sys-libs/attr` pins 2.6.0 and installs `xattr.conf` under
`/etc`; `sys-libs/acl` pins 2.4.0 and requires the attr headers at configure
time. `sys-libs/pam` pins 1.7.4, builds with Meson with optional features
disabled except `pam_unix`, links libxcrypt, and keeps upstream's
`/usr/share/pam` vendor configuration layout.

`sys-devel/make` pins 4.4.1; the recipe disables maintainer mode through
`MAKE_MAINTAINER_MODE= MAKE_CFLAGS=` because the Git checkout otherwise enables
`-Werror` and fails under GCC 16 C23 warnings. `sys-apps/bash` pins 5.3, links
the installed readline and `ncursesw` libraries, disables NLS, and builds its
Texinfo manual. `sys-apps/coreutils` pins 9.13, initializes its gnulib
submodule for bootstrap, enables ACL, xattr, libcap, and OpenSSL hash support,
and disables GMP. `dev-lang/perl` pins 5.44.0, builds a threaded shared
`libperl`, and links the GDBM and libcrypt interfaces against gdbm and
libxcrypt.

The dependency manifests list the direct shared libraries observed in staged
ELF files, including sqlite's readline and zlib, bash's readline and ncurses,
PAM's libxcrypt, Perl's gdbm and libxcrypt, and coreutils' acl, attr, libcap,
and openssl libraries. Recipes that install GNU info files remove the shared
`usr/share/info/dir` index generated in the staging root so each package owns
only its own documentation files.

`sys-libs/libxcrypt` runs Perl scripts to generate headers and symbol maps, and
`dev-lang/perl` links libxcrypt for its crypt support. The resulting bootstrap
cycle is broken by the base system's Perl, as with other distributions that
build libxcrypt before the packaged Perl. OpenSSL and coreutils also rely on
that base Perl for their builds.

`sys-apps/kbd` pins 2.10.0 from kernel.org and installs the console keyboard
tools and keymaps without NLS, vlock, tests, or optional compression support.
`sys-apps/kmod` pins 34.4 from kernel.org and builds the tools and library with
xz, zlib, and OpenSSL support while disabling zstd. `sys-apps/procps` pins
4.0.8 from GitLab, builds with ncurses, and disables systemd, elogind, and
SELinux support. These recipes supply `kbd_mode`, `loadkeys`, `dumpkeys`,
`sysctl --system`, and module tools for the OpenRC boot services.

`sys-libs/zstd` pins 1.5.7 and installs the shared library, headers, and
pkg-config file. `sys-apps/zstd` builds the command line tools against that
library and links zlib and xz for optional archive compression support.
`sys-apps/file` pins 5.48 with optional compression and sandbox support
disabled. `sys-apps/less` pins 717 and generates the files normally produced
by its `Makefile.aut` distfiles rule before configuring with POSIX regular
expressions. `sys-libs/libyaml` pins 0.2.7 and installs the `libyaml-0` shared
library and headers.

`sys-devel/m4` pins 1.4.20 and builds from its bootstrap checkout with the
bundled gnulib submodule. Its overlay updates three gnulib header templates so
the generated declarations do not collide with the C23 generic macros in
current glibc headers.

`sys-devel/autoconf` pins 2.73 and bootstraps its own checkout with the
in-tree Autoconf before installing the generator scripts and macro files under
`/usr/share/autoconf`. Perl and GNU m4 are its runtime dependencies.

`sys-devel/automake` pins 1.20 and bootstraps its Git checkout with the
in-tree build system before installing the generator scripts and shared
`/usr/share/automake-1.20` support files. Perl and Autoconf are its runtime
dependencies.

`sys-apps/gawk` pins 5.4.2, disables NLS, and installs the `gawk` command and
its shared extension libraries under `/usr`.

`sys-devel/flex` pins 2.7.9, regenerates its build system with
`autogen.sh`, disables NLS, and installs the lexer generator under `/usr`.

`sys-devel/bison` pins 3.8.2 and bootstraps its Git checkout with the
bundled gnulib submodule before disabling NLS and installing the parser
generator under `/usr`.

`sys-devel/patch` pins 2.8.1 and bootstraps its Git checkout with the
bundled gnulib submodule before disabling NLS and installing the `patch`
command under `/usr`.

`sys-devel/texinfo` pins 7.3, regenerates its build system with
`autogen.sh`, disables NLS, and installs `makeinfo` and the texinfo tools
under `/usr`.

`sys-devel/libtool` pins 2.6.2 with its gnulib and gl-mod/bootstrap
submodules. The recipe bootstraps from the local gnulib checkout, disables
NLS, and installs under `/usr`.

`sys-devel/gettext` pins 0.26 and updates two gnulib header templates so the
bootstrap headers compile with current glibc C23 generic macros. The recipe
fetches its tree-sitter helper sources, bootstraps from the local gnulib
checkout, disables NLS, and installs under `/usr`.

`sys-devel/cmake` pins 4.5.2 and builds with its bootstrap script against
the seed compiler. Its overlay disables libidn2 in the bundled libcurl, and
the recipe turns off tests, the curses dialog, and Git version detection.

`sys-devel/llvm` pins 23.1.8 and builds LLVM with Clang and LLD for the x86
target with CMake and Ninja. The recipe disables tests, examples, benchmarks,
documentation, terminfo, zlib, zstd, and libxml2 support.

`sys-libs/gmp` pins 6.3.0, regenerates its build system with `.bootstrap`,
and installs the shared `libgmp` library and headers. `sys-libs/mpfr` pins
4.2.2 and links the installed GMP library. `sys-libs/mpc` pins 1.4.1 and
links GMP and MPFR. `sys-libs/isl` pins 0.27 and links GMP for its integer
arithmetic. These four libraries are the multiple-precision and polyhedral
dependencies required by GCC.

`sys-devel/binutils` pins GNU binutils 2.45.1 from binutils-gdb.git and builds
the assembler, linker, and binary tools without GDB or zstd compressed debug
sections. `sys-libs/glibc` pins 2.44, builds out of tree against the installed
Linux headers, installs the shared C library and loader under `/usr/lib` for
the merged `/usr` layout, and disables libcrypt in favor of libxcrypt.
`sys-devel/gcc` pins 16.1.0 and builds C and C++ with shared libgcc and
libstdc++, default PIE and stack protector, and the installed GMP, MPFR, MPC,
and ISL libraries. The recipes build with the compiler configured for the
package; the bootstrap order from the seed compiler is still handled by the
bootstrap stage plan, not by these final recipes.

Dependency manifests also name bootstrap-provided base system packages such
as `sys-devel/gcc`, `sys-devel/binutils`, and `sys-libs/glibc` where the
build environment supplies them. The indexer accepts these identifiers.
`packagepatch build --repo <repo>` builds the dependencies present in this
repository first and skips the external ones.

`sys-kernel/linux-headers` pins Linux 7.4 and installs the x86 userspace API
headers with `make headers_install`.

`sys-kernel/linux` builds Linux 7.4 from the x86-64 defconfig with initramfs,
ISO9660, ext4, overlay, squashfs, FAT, USB storage, and virtio storage support
enabled. It installs the kernel modules under `/usr/lib/modules/7.4.0` and
places `vmlinuz` and `System.map` in the same module directory.

`sys-kernel/linux-firmware` pins the 20261224 linux-firmware snapshot and
installs the firmware files and symlinks under `/usr/lib/firmware`.

`sys-kernel/wireless-regdb` pins the 2026-09-03 wireless-regdb release and
installs the signed `regulatory.db` and `regulatory.db.p7s` files under
`/usr/lib/firmware` together with the CRDA database and manual pages.

`sys-apps/util-linux` pins 2.42.4 and builds with Meson against ncurses,
readline, and zlib. It installs `mount`, `umount`, `blkid`, `lsblk`, `agetty`,
`cfdisk`, `fdisk`, `swapon`, `findmnt`, `hwclock`, and the supporting
libraries. It leaves libuuid ownership to `sys-libs/libuuid` and login-tool
ownership to `sys-apps/shadow`.

`sys-apps/shadow` pins 4.11.1, builds with PAM and libxcrypt support, disables
NLS, auditing, SELinux, BtrFS, S/Key, TCB, nscd, and SSSD support, and installs
`login`, `su`, `passwd`, `useradd`, `usermod`, `userdel`, `groupadd`,
`groupmod`, `groupdel`, `chfn`, `chsh`, `newgrp`, and `vipw` under `/usr`.

`sys-apps/ca-certificates` pins the Debian 20260816 snapshot. Its overlay
removes the Python cryptography dependency from `certdata2pem.py`. The recipe
generates the Mozilla CA certificates, installs `update-ca-certificates`, and
builds the system trust bundle at `/etc/ssl/certs/ca-certificates.crt`.

`sys-apps/e2fsprogs` pins 1.47.4, links the system libuuid and libblkid
libraries, and installs `mke2fs`, `e2fsck`, `resize2fs`, `tune2fs`, `dumpe2fs`,
and `debugfs`. `sys-apps/dosfstools` pins 4.2 and installs the FAT filesystem
utilities `mkfs.fat` and `fsck.fat` with `mkfs.vfat`, `mkfs.msdos`,
`fsck.vfat`, and `fsck.msdos` symlinks.

`sys-libs/popt` pins 1.19 and installs the popt option parsing library and
headers. `sys-apps/gptfdisk` pins the current upstream commit (version 1.0.11)
and builds `gdisk`, `sgdisk`, `cgdisk`, and `fixparts` against popt, libuuid,
and ncurses. `sys-apps/parted` pins 3.8.14, runs the upstream bootstrap with
gnulib over HTTPS, and installs the GNU partition editor and libparted without
device-mapper support. `sys-apps/nano` pins 9.4, runs the upstream autogen
script with gnulib over HTTPS, and installs the nano editor built against
ncurses.

`sys-apps/iproute2` pins 7.4.0 and installs the `ip`, `tc`, `ss`, and related
network configuration tools and iproute2 libraries under `/usr`.
`sys-apps/dhcpcd` pins 10.5.3, builds without udev support, and installs the
DHCP client and hooks under `/usr`. `sys-apps/iputils` pins 20250605 and
installs `ping`, `arping`, `tracepath`, and `clockdiff` with libcap support and
without IDN, gettext, or manual pages. `sys-apps/eudev` pins 3.3.2, links the
installed kmod and util-linux libraries, and installs the udev daemon, tools,
rules, and libudev while disabling man pages, SELinux, Smack, MTD probing, and
TPM2 support. `sys-apps/dbus` pins 1.16.6, builds with Meson against expat,
and installs the D-Bus daemon, tools, library, and session/system
configuration while disabling systemd, SELinux, AppArmor, and documentation.

`sys-apps/dracut` pins dracut-ng 113 and builds its helper tools against
kmod with documentation and the optional Rust cpio helper disabled. It
installs `dracut`, `dracut-install`, `lsinitrd`, and the dracut module tree.

`sys-apps/xenz` builds the Xenz package manager and system tool from the
`xenz-util` 0.1 source with CMake against libyaml.

`dev-vcs/git` builds Git 2.98.0 against the installed zlib and libcurl with
translation, Tcl/Tk, Python, OpenSSL, expat, and bundled Perl fallback
disabled.

`dev-libs/libnl` pins 3.12.0 and installs the shared netlink libraries and
headers. `sys-apps/wpa_supplicant` pins 2.12.2 and builds the supplicant with
nl80211 and OpenSSL support while disabling the D-Bus control interface.

`net-misc/curl` builds curl 8.24.0 from the CMake build with the OpenSSL and
zlib backends, the system CA bundle path, and optional protocols and
documentation disabled.

`sys-boot/grub` builds GRUB 2.12 for both `i386-pc` and `x86_64-efi`. The
recipe fetches the pinned gnulib commit before bootstrap, disables efiemu,
font generation, emu targets, device-mapper, liblzma, and libzfs support, and
installs the loaders, modules, and utilities under `/usr`.

`gui-libs/wayland-protocols` installs the Wayland 1.50 protocol XML files
and generated enum headers from `wayland-scanner`.
`gui-libs/wayland` builds Wayland 1.26.0 libraries and `wayland-scanner` with
tests and documentation disabled. `x11-libs/pixman` builds pixman 0.46.4 with
tests, demos, GTK, and OpenMP disabled. `dev-libs/libevdev` builds libevdev
1.14.0 with tests and documentation disabled. `sys-libs/libdrm` builds libdrm
2.4.134 with tests, manual pages, and valgrind disabled. `media-sound/alsa-lib`
builds ALSA library 1.2.16.1 with static libraries, Python bindings, and
documentation disabled.

`x11-libs/libxkbcommon` builds libxkbcommon 1.13.3 with the X11, Wayland, and
registry components, documentation, and bash completion disabled.
`sys-apps/elogind` builds elogind 257.16 with PAM, ACL, and NSS support, and
with SELinux, Smack, polkit, audit, Xen, EFI, D-Bus, userdb, tests, and
documentation disabled.

`dev-libs/libinput` builds libinput 1.33.1 against libevdev and libudev with
libwacom, mtdev, debug GUI, tests, documentation, and Lua plugins disabled.

`media-libs/mesa` builds Mesa 26.3.3 with the Wayland platform, llvmpipe
software rendering, EGL, GLES, and GBM, and with X11/GLX, Vulkan, VA-API,
Rusticl, documentation, and tests disabled. It links the live root LLVM
libraries statically.

`gui-libs/wlroots` builds wlroots 0.20.3 with DRM, libinput, Wayland, and
headless backends, the GLES2 renderer, and the GBM allocator; Xwayland, XCB
errors, libliftoff, color management, examples, and tests are disabled.

`media-sound/pipewire` builds PipeWire 1.6.12 with ALSA, udev, D-Bus, and
readline support, and with session managers, JACK, PulseAudio, PipeWire-ALSA,
PipeWire-JACK, PipeWire-V4L2, Bluetooth, GStreamer, FFmpeg, X11, Vulkan,
documentation, examples, and tests disabled.

`dev-libs/pcre2` builds PCRE2 10.50 with the 8-bit, 16-bit, and 32-bit
libraries, JIT compilation, and Unicode support, and with static libraries
disabled. `dev-lang/lua` builds Lua 5.4.9 with the interpreter, shared
`liblua5.4.so.0` library, headers, and pkg-config files. `dev-lang/lua55`
builds Lua 5.5.1 as `lua5.5` with `liblua5.5.so.0`; WirePlumber uses Lua 5.4
while Hyprland requires Lua 5.5.

`dev-libs/glib` builds GLib 2.90.3 with libmount support and without
introspection, documentation, man pages, NLS, SELinux, xattr, libelf, sysprof,
dtrace, systemtap, or GLib debugging support.

`media-sound/wireplumber` builds WirePlumber 0.5.21 against the system
PipeWire, GLib, Lua 5.4, and elogind, and without tests, introspection,
documentation, D-Bus tests, or systemd support.

The X11 foundation starts with `x11-misc/util-macros` 1.20.2 and
`x11-proto/xorgproto` 2026.1, which install the shared Autoconf macros and
protocol headers. `x11-libs/xtrans` 1.6.0 provides the transport headers and
macros, and `x11-proto/xcb-proto` 1.17.0 installs the XCB protocol XML data
and Python code generator. `x11-libs/libXau` 1.0.12 and `x11-libs/libXdmcp`
1.1.5 build the authorization and display-manager protocol libraries, and
`x11-libs/libxcb` 1.17.0 builds the core X protocol C binding against them.
The libxcb recipe removes libtool archive files and disables static
libraries, devel documentation, and Doxygen.

The X11 client library set adds `x11-libs/libX11` 1.8.14, `libXext` 1.3.7,
`libXrender` 0.9.13, `libXfixes` 6.0.2, `libXi` 1.8.4, `libXtst` 1.2.6,
`libXrandr` 1.5.5, `libXcursor` 1.2.3, `libXinerama` 1.1.6, `libfontenc`
1.1.9, `libpciaccess` 0.19.1, `libxkbfile` 1.2.0, `libxcvt` 0.1.3, and
`libxshmfence` 1.3.3. Libraries with Meson builds use it; the remaining ones
bootstrap with `autogen.sh` and remove libtool archive files on install.
`x11-misc/xkeyboard-config` 2.49 installs the XKB rules and symbols database
from its Meson build without translations, and `x11-apps/xkbcomp` 1.5.0
builds the keymap compiler against libX11 and libxkbfile.

The font stack adds `media-libs/freetype` 2.15.0 with the system zlib and
brotli, bzip2, PNG, and HarfBuzz support disabled, and `media-libs/fontconfig`
2.19.0 built with the expat XML backend, no NLS, documentation, tests, or
install-time cache generation. `x11-libs/libXfont2` 2.0.10 builds the legacy
X font library against FreeType, libfontenc, zlib, and xtrans.
`x11-base/xorg-server` 26.1.0 builds the Xorg and Xvfb servers from its Meson
build with DRI, GLX, glamor, docs, and systemd integration disabled, and with
libcrypto for SHA1 support, against pixman, libXfont2, libxkbfile, libxcvt,
libpciaccess, libdrm, libudev, libxshmfence, and the X11 libraries.

The drawing and text stack adds `media-libs/libpng` 1.6.59, `media-libs/fribidi`
1.0.18, `dev-libs/json-c` 0.19, `media-libs/harfbuzz` 15.2.0,
`media-libs/cairo` 1.18.6, `media-libs/gdk-pixbuf` 2.44.8, and `media-libs/pango`
1.59.0 with meson builds that disable documentation, tests, introspection,
and X11 surfaces where not needed. `media-fonts/jetbrains-mono` 2.304 installs
the monospace font family and its OFL licence.

The Wayland desktop stack adds `dev-libs/utf8proc` 2.12.0, `dev-libs/tllist`
1.1.0, and `media-libs/fcft` 3.4.1 with SVG glyph and docs support disabled.
`gui-wm/sway` 1.12 builds the i3-compatible compositor with man pages and
tray support disabled and allows switch warnings from the newer libinput
enums, and `gui-terminals/foot` 1.29.0 builds the Wayland terminal emulator
with docs and tests disabled and grapheme clustering enabled.

`gui-apps/swaybg` 1.2.2 builds the Wayland wallpaper utility against cairo,
gdk-pixbuf, and Wayland. `x11-drivers/xf86-input-libinput` 1.5.0 builds the
X.Org libinput driver from its Meson project and installs the driver module
and `40-libinput.conf` into `/usr/lib/xorg/modules/input` and
`/usr/share/X11/xorg.conf.d`.

`dev-libs/libdisplay-info` builds libdisplay-info 0.4.0 against hwdata.
`sys-apps/hwdata` installs hwdata 0.414 ID files and pkg-config metadata with
the modprobe blacklist disabled. `sys-apps/seatd` builds seatd 0.9.3 with the
libseat elogind and seatd backends and the seatd server, without examples or
man pages.

Additional system and administration recipes include `app-admin/ccache` 4.14.4,
`doas` 6.8.2, `eselect` 1.4.30; `dev-libs/glibmm` 2.66.10, `libevent` 2.1.13,
`libmnl` 1.0.5, `libnftnl` 1.3.2, `libpipeline` 1.5.8, `libuv` 1.53.0, `spdlog`
1.17.0, `liburcu` 0.15.7, `inih` r63; `net-dns/bind-tools` 9.20.32,
`net-firewall/nftables` 1.1.7, `net-misc/bridge-utils` 1.7.1, `ethtool` 7.2,
`iperf3` 3.22.2, `openssh` 10.7p2, `net-wireless/iw` 6.17, `rfkill` 1.0;
`sys-apps/acpid` 2.0.34, `chrony` 4.9, `dmidecode` 3.7, `lshw` 02.20,
`man-db` 2.13.3, `man-pages` 6.21.1, `screen` 5.0.4, `smartmontools` 7.5,
`tmux` 3.8b; `sys-fs/btrfs-progs` 7.3, `cryptsetup` 2.8.9, `lvm2` 2.03.44,
`mdadm` 4.6, `xfsprogs` 7.3.0; and `sys-process/htop` 3.5.3, `iotop` 1.33,
`lsof` 4.99.7, `strace` 7.4, `sysstat` 12.8.1. These recipes were built against
the current target root and declare the shared-library runtime dependencies
reported by their staged ELF files. The `x11-drivers/xf86-video-intel` recipe
builds the 2025 upstream master commit against `x11-base/xorg-server` 26.1 and
installs `intel_drv.so`.

Core system recipes include `sys-libs/tzdata` 2026f, which installs the IANA
zoneinfo database and time tools; `sys-apps/debianutils` 5.25, which installs
`run-parts`, `installkernel`, `tempfile`, and `savelog`; and
`sys-fs/squashfs-tools` 4.7.5, which builds `mksquashfs` and `unsquashfs` with
gzip, xz, and zstd support.

System recipes are being added before desktop and application packages. The
repository currently contains `sys-apps/bash`, `ca-certificates`, `coreutils`,
`dash`, `diffutils`, `dosfstools`, `dracut`, `e2fsprogs`, `elogind`, `file`,
`findutils`,
`gawk`,
`grep`, `gzip`, `hwdata`, `dbus`, `dhcpcd`, `eudev`, `iproute2`, `iputils`, `kbd`,
`kmod`, `less`, `nano`, `openrc`, `parted`, `procps`, `seatd`, `sed`, `shadow`, `tar`, `util-linux`, `gptfdisk`,
`which`, `wpa_supplicant`, `xenz`, `zstd`; `sys-apps/debianutils`,
`sys-fs/squashfs-tools`, `sys-libs/tzdata`; `sys-devel/autoconf`,
`automake`, `binutils`, `bison`, `cmake`, `flex`, `gcc`, `gettext`, `gperf`, `libtool`,
`llvm`, `m4`, `make`, `meson`, `ninja`, `patch`, `pkgconf`, `texinfo`;
`dev-lang/lua`, `dev-lang/lua55`, `dev-lang/perl`,
`dev-lang/python`; `dev-libs/glib`, `json-c`, `libdisplay-info`, `libevdev`, `libinput`,
`libnl`, `pcre2`, `tllist`, `utf8proc`; `gui-apps/swaybg`; `gui-terminals/foot`; `gui-wm/sway`; `x11-drivers/xf86-input-libinput`;
`dev-vcs/git`;
`gui-libs/wayland`, `wayland-protocols`, `wlroots`; `media-libs/mesa`;
`media-sound/alsa-lib`, `pipewire`, `wireplumber`; `sys-kernel/linux`,
`sys-kernel/linux-firmware`,
`sys-kernel/linux-headers`, `sys-kernel/wireless-regdb`; the `net-misc` package (`curl`); the `sys-boot`
package (`grub`); `x11-misc/util-macros`, `xkeyboard-config`; `x11-base/xorg-server`; `media-fonts/jetbrains-mono`; `media-libs/cairo`, `fcft`, `fontconfig`, `freetype`, `fribidi`, `gdk-pixbuf`, `harfbuzz`, `libpng`, `pango`; `x11-proto/xcb-proto`, `xorgproto`;
`x11-libs/libXau`, `libXcursor`, `libXext`, `libXfixes`, `libX11`,
`libXinerama`, `libXi`, `libxcb`, `libXdmcp`, `libXrandr`, `libXrender`,
`libXtst`, `libxkbcommon`, `pixman`, `xtrans`, `libfontenc`, `libpciaccess`,
`libxkbfile`, `libxcvt`, `libxshmfence`, `libXfont2`; `x11-apps/xkbcomp`; and the
`sys-libs` library set (`acl`, `attr`, `bzip2`, `expat`, `gdbm`, `libcap`,
`libdrm`,
`libffi`, `libuuid`, `libxcrypt`, `libyaml`, `ncurses`, `openssl`, `pam`, `popt`,
`glibc`, `gmp`, `isl`, `mpc`, `mpfr`, `readline`, `sqlite`, `xz`, `zlib`, and
`zstd`).

The native toolchain recipes are `sys-devel/binutils` 2.45.1, `sys-libs/glibc`
2.44, and `sys-devel/gcc` 16.1.0. The stage-one bootstrap recipes are
`sys-devel/binutils-bootstrap` 2.45.1 and `sys-devel/gcc-bootstrap` 16.1.0.
The bootstrap recipes build with the seed compiler and install into the target
root. `gcc-bootstrap` is a C-only stage-one compiler configured with
`--without-headers` and `--with-newlib`, so it builds glibc against the target
Linux headers. The final glibc, binutils, and gcc recipes then build with the
target root's compiler using `xenz pkg --install --chroot`.
