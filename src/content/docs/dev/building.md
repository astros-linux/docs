---
title: "Building from source"
---

See [`CONTRIBUTING.md`](https://code.astros-linux.org/AstrOS/AstrOS/src/branch/main/CONTRIBUTING.md) for contribution guidelines.

AstrOS is built with [mkosi](https://github.com/systemd/mkosi).

system:

```sh
git clone --recurse-submodules https://code.astros-linux.org/AstrOS/AstrOS.git
cd AstrOS/system
mkosi genkey && mv mkosi.key mkosi.pcr.key && mv mkosi.crt mkosi.pcr.crt # PCR signing keys
mkosi genkey # You'll need your own keys, or AstrOS will fail to build.
chmod 0600 mkosi.key mkosi.crt mkosi.pcr.key mkosi.pcr.crt
mkosi -f -B # This builds to `mkosi.output/`
```

installer:

```sh
git clone --recurse-submodules https://code.astros-linux.org/AstrOS/AstrOS.git && cd AstrOS
cp ./system/mkosi.version ./installer/
unzstd -fo ./installer/mkosi.extra/images/AstrOS.raw ./system/mkosi.output/AstrOS*_x86-64.raw.zst
cd ./installer/mkosi.extra/images/ && sha256sum AstrOS.raw > AstrOS.raw.sha256 && cd -
cd installer
mkosi -f # This builds to `mkosi.output/`
```

Tip: add the following wrapper to your .bashrc file to run mkosi via `mkosi-podman` inside a container:

```bash
mkosi-podman() {
  mkdir -p ~/.cache/mkosi-podman
  podman run --rm -it --init \
    -v "$PWD":/work:z \
    -v "$HOME/.cache/mkosi-podman":/var/tmp:z \
    -w /work docker.io/archlinux:latest \
    bash -c 'pacman -Syu --noconfirm --needed mkosi && mkosi "$@"' _ "$@"
}
```
