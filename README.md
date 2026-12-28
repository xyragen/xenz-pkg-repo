# xenz-pkg-repo
package repository for xenzmil os

Package definitions live under `category/name/pkg_config.yml`. The locked
configuration pins an upstream Git commit and records patch digests. Xenz
prepares source by invoking `packagepatch apply`, then executes the declared
build and install steps itself.

The initial `sys-apps/openrc` recipe pins upstream OpenRC 0.64.4 and uses its
Meson build. It installs into the merged `/usr` layout and relies on Xenz to
set `DESTDIR` during installation. Build dependency metadata is not part of
the current packagepatch manifest format; the recipe still needs those
dependencies available in the selected build root.
