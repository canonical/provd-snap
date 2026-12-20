# provd snap

The first-boot wizard backend (`provd`, the gRPC daemon behind
ubuntu-desktop-init) as a provider snap for Ubuntu Core Desktop. Built
from the lockfile-pinned provd source commit
(chris-bainbridge/ubuntu-desktop-provision `core26-provd`), together
with gnome-keyring 51.1 and gcr3 3.41.2 built from the manifest lockfile
sources. The remaining runtime support packages come from Resolute.
Build with `./build-github.sh` (swaps the core26-desktop base for
snapcraft and patches it back after packing).

Phase A: nothing here is snap-run. The desktop variant's
gnome-initial-setup.service raw-execs /snap/provd/current/usr/libexec/
provd unconfined (see core-base-desktop's variants/desktop/static
payload); confinement (user-scope daemon + plugs + gadget wiring) is a
later phase. Base core26-desktop, like the accountsservice snap.
