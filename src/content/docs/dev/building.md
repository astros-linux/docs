---
title: "Building from source"
---

See [`CONTRIBUTING.md`](https://code.astros-linux.org/AstrOS/AstrOS/src/branch/main/CONTRIBUTING.md) for contribution guidelines.

AstrOS is built with [mkosi](https://github.com/systemd/mkosi).

system:

```sh
git clone --recurse-submodules https://code.astros-linux.org/AstrOS/AstrOS.git
cd AstrOS/system
../tools/mkosi/bin/mkosi genkey && mv mkosi.key mkosi.pcr.key && mv mkosi.crt mkosi.pcr.crt # PCR signing keys
../tools/mkosi/bin/mkosi genkey # You'll need your own keys, or AstrOS will fail to build.
chmod 0600 mkosi.key mkosi.crt mkosi.pcr.key mkosi.pcr.crt
../tools/mkosi/bin/mkosi -f -B # This builds to `mkosi.output/`
```

installer:

```sh
git clone --recurse-submodules https://code.astros-linux.org/AstrOS/AstrOS.git && cd AstrOS
cp ./system/mkosi.version ./installer/
unzstd -fo ./installer/mkosi.extra/images/AstrOS.raw ./system/mkosi.output/AstrOS*_x86-64.raw.zst
cd ./installer/mkosi.extra/images/ && sha256sum AstrOS.raw > AstrOS.raw.sha256 && cd -
cd installer
../tools/mkosi/bin/mkosi -f # This builds to `mkosi.output/`
```

Tip: build inside an Arch Linux distrobox with `sudo ../tools/mkosi/bin/mkosi` (needs `python`).

Tip: use `sudo chown -R 1000:1000 mkosi.output && unzstd mkosi.output/AstrOS_*_x86-64.raw.zst && qemu-img resize mkosi.output/AstrOS_*_x86-64.raw +50G`
to make the image qemu import ready.
