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

System recipes are being added before desktop and application packages. The
current bootstrap set contains `sys-apps/dash` (needed by the OpenRC recipe),
`dev-lang/python`, `sys-devel/ninja`, and `sys-devel/pkgconf` (build toolchain
components), and `sys-apps/openrc`.
