# Building this phone

This repository describes the OnePlus 15 (`infiniti`, SM8850) for the HakiOS kernel: `board.dts` (what the phone has
and where), `soc.dtsi` (where its chip's blocks are), and `README.md` (what works on it, and how that was seen). The
kernel, the loader and every driver are in the kernel's repository; nothing of them is copied here. Every file and
directory of a repository like this one, who writes it and whether it is committed: the kernel's
Documentation/porting.md, "Or keep it in a repository of your own".

Until the SM8850 driver and board-schema changes are merged into `oosexgang/hakios-xnu-kernel`, use a checkout of
`https://github.com/kieled/hakios-xnu-kernel-infiniti` on branch `port/infiniti-sm8850` (the accompanying Adreno 840v2
`HakiosMetal` and Mesa 26.2.5 AIR/freedreno changes live on branch `port/infiniti-metal` of the same fork):

```sh
make phone FROM=https://github.com/kieled/hakios-device-infiniti DEVICE=infiniti   # this package brought in, the kernel and the loader built, one image
make image DEVICE=infiniti DEFCONFIG=phone_look                                    # again, for another kind of run
make publish DEVICE=infiniti REPO=PATH-OF-A-CHECKOUT-OF-THIS-REPOSITORY            # the image into images/ here
```

`FROM=` also takes the directory of a checkout of this repository, for work that is not pushed yet. The image is
`build/images/infiniti/` of the kernel's checkout; it has a `boot.img` for `fastboot boot` when the phone's UEFI build
is in `firmware/infiniti/uefi/` there and `board.dts` has a `uefi { }` section (Documentation/porting.md, step 2).

To run it from the phone's RAM (nothing is written to its storage) with the kernel's `./bench`:

```sh
BENCH_BOARD=infiniti make ready                 # what the runs need, all here? before the phone is connected
BENCH_BOARD=infiniti make day                   # the runs in order; their logs and a summary in logs/day-TIME/
```

`tools/device.py add --from https://github.com/kieled/hakios-device-infiniti` brings this repository into
`arch/arm64/boot/dts/infiniti/` and checks it (`#TAG` or `#COMMIT` pins a version), `tools/device.py update infiniti`
takes it again as it is now; `tools/boards.py check` says what is not right in it yet and `tools/boards.py status infiniti`
what the phone can turn on next. The kernel's Documentation/porting.md goes through a port step by step, and
Documentation/images.md through images.

## What is not here, and never is

- Apple's files: no IPSW, no system image, no identity made from one. An image published in `images/` carries none;
  whoever boots it gives it their own (`tools/image.py personalize`).
- The phone's device tree as Android has it, and its firmware files: they are the vendor's.
- The UEFI build (`firmware/infiniti/uefi/` in the kernel's checkout) unless you may publish its vendor's drivers: then
  `tools/image.py publish --with-uefi` puts `boot.img` beside the payload.

`.gitignore` keeps the usual ones out, and `tools/device.py add` leaves the same files where they are when it brings
the package in from a directory; the check in `.github/workflows/` holds every push to the kernel's checks of a
package.
