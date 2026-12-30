# patches/

World source patches applied on top of the toolchain image's baked
`/usr/src` (a shallow `git clone` of `nextbsd/freebsd-src` `releng/15.2`),
with `git apply`, in the order listed in [`series`](series). The same layout
as [`nextbsd-kernel/patches`](https://github.com/nextbsd/nextbsd-kernel/tree/main/patches).

The "Apply NextBSD source patches" step in
[`build.yml`](../.github/workflows/build.yml) runs before buildworld. It logs
each patch, and the build fails on the first patch that does not apply.

## `src-overlay/`

Whole new files that a text patch can't carry well, such as binary
assets, live under [`../src-overlay/`](../src-overlay) at their
`/usr/src` path. The same step copies them onto `/usr/src` before it
applies the series, as `nextbsd-kernel` does. Today that is
`stand/images/nextbsd-{logo,spinner}{,@2x}.png`, the boot splash assets
(patch `0014`).

## `series` format

One patch filename per line, relative to this directory. **No comments or
blank lines**: the step applies the file verbatim with

```sh
for p in $(cat patches/series); do git apply patches/$p; done
```

so anything in `series` is treated as a filename. Keep it to real patch names.

## Adding a patch

```sh
cd /usr/src                  # a nextbsd/freebsd-src releng/15.2 checkout,
                             # at the SHA the toolchain image bakes
# ... edit files, commit ...
git format-patch -1 -o /path/to/nextbsd-freebsd-compat/patches/
echo "0006-NextBSD-my-change.patch" >> /path/to/nextbsd-freebsd-compat/patches/series
```

Name NextBSD-authored patches `00NN-NextBSD-<summary>.patch` and start the
subject with `NextBSD:`. Say in the commit message why NextBSD carries the
patch, and end it with `Carried out-of-tree for NextBSD.`

A PR that touches `patches/**` builds world on both arches. Re-check every
patch when the base branch moves: they are carried, not owned.

## Current series: `__FreeBSD_version` 2700000

NextBSD's kernel moves to `__FreeBSD_version` 2700000 (NextBSD 27.0.0,
still on the releng/15.2 API; nextbsd/nextbsd-kernel#376). Upstream code in
the releng/15.2 tree that compares `__FreeBSD_version` against 16.x values
would then take the 16.x path against 15.2 headers. A full-tree audit found
these world sites; each patch keeps the releng/15.2 behaviour unconditionally.
At a stock 15.x `__FreeBSD_version` every patch is a no-op: it keeps the code that is compiled
now.

| patch | site | effect |
|---|---|---|
| `0001` | `lib/csu/common/crtbrand.S` | ABI note is `__FreeBSD_version` again, not the `1501000`/`1502000` that upstream hard-codes (96841ea08d and its releng/15.2 successor), so every binary's note follows `param.h` |
| `0002` | `sys/contrib/openzfs/module/nvpair/nvpair.c` | drops the `>= 1600010` clause: keeps the variadic releng/15.2 `xdrproc_t` callbacks |
| `0003` | `sbin/devd/devd.cc` | keeps the releng/15.2 `system="kern"` error, not `#error "Remove this gross hack"` |
| `0004` | `usr.sbin/ctladm/ctladm.c` | keeps `ctladm port -l/-q/-x` |
| `0005` | `sys/sys/efiio.h` | keeps `efi_get_table_ioc`/`efi_waketime_ioc` for `efitable` and `efiwake` |
| `0024` | `lib/libcasper/libcasper/libcasper_impl.h` | keeps `casper_pdfork()`'s retry without `PD_NOWAITPID` (new in releng/15.2), which upstream compiles out from 1700000, so a NextBSD world still works on an older kernel during an upgrade or channel switch |

## `0025`: clang 19 on releng/15.2

NextBSD keeps clang 19.1.7 for all of 27.x (an LTS compiler; the
freebsd-base-bump skill). releng/15.2's `share/mk/bsd.sys.mk` turns off
`-Wc++20-extensions`, `-Wc++23-lambda-attributes` and
`-Wnullability-completeness` for C++ only from clang 21, because 15.2's
libc++ 21 headers use C++20 constructs in older language modes. World
builds with `-Wsystem-headers -Werror`, so with clang 19 every C++ program
failed (libdevdctl first). `0025` applies the same three from clang 19.
Re-check `COMPILER_VERSION` gates above the pinned clang at every base move.

## `0026`: no zfsd, no libdevdctl

zfsd (off by default, never started on NextBSD) and libdevdctl (its only
user) are not built or installed, with their rc.d entry, `zfsd_enable` and
`/var/db/zfsd` (nextbsd/nextbsd#1045).

## `0028`: lock(1) without `-v`

NextBSD has one console and no virtual terminals (nextbsd/nextbsd#1076),
so `VT_LOCKSWITCH` returns `ENOTTY` and `lock -v` could only fail.
`0028` removes the option and its `VT_LOCKSWITCH` calls from
`usr.bin/lock`, and from lock(1) with its `vidcontrol(1)` reference
(nextbsd/nextbsd#1129). The VT-only tools themselves (`vidcontrol`,
`vidfont`, `kbdmap`, `moused`) are dropped by `scripts/superseded`.

## `0006`: public libzstd

releng/15.2 builds `lib/libzstd` as a `PRIVATELIB` (`libprivatezstd.so.5`,
headers in `/usr/include/private/zstd`, no `.pc`). NextBSD has no ports, so
programs built for it need base's zstd as an ordinary library
(nextbsd/nextbsd#611). `0006` installs it under zstd's own SONAME,
`libzstd.so.1`, with `zstd.h`, `zstd_errors.h`, `zdict.h` in `/usr/include`
and `libzstd.pc` (version read from `zstd.h`) in `/usr/libdata/pkgconfig`.
`share/mk` moves zstd from `_PRIVATELIBS` to `_LIBRARIES`, so every
`LIBADD= zstd` consumer (zstd(1), libarchive, gzip, mkuzip, savecore, the
clang programs) links `-lzstd`; rescue and `tools/bsdbox` use `-lzstd`, and
`ObsoleteFiles.inc` lists the old `libprivatezstd` files. "Inspect /stage"
prints the library, headers, `.pc` and `zstd`'s `NEEDED` entries.

## `0007`: swapon(8) swaps on a local file without md(4)

NextBSD's kernel accepts `swapon(2)` on a regular file on UFS and pages to
its blocks through a pinned extent map (nextbsd/nextbsd-kernel#214), so a
swap file no longer needs an `md(4)` vnode device, whose kthread can
deadlock in `VOP_WRITE` under memory pressure. `0007` makes
`swapon /private/var/vm/swapfile0` call `swapon(2)` on the file, and an
fstab `md none swap sw,file=/path` entry swap on the file itself. Only
`ENOTBLK` (a kernel without #214, or a filesystem other than UFS, such as
ZFS) falls back: the fstab `md` form attaches `md(4)` as before, and a
plain file path fails with a message saying the kernel cannot swap on it.
`md.eli` entries keep `md(4)` for `geli(8)`. `swapctl -l`/`swapinfo` show a
swap file as `[file]`.

## `0008`: dumpon(8)/savecore(8) on a regular file

NextBSD's kernel can write a crash dump to a preallocated regular file on
UFS, such as `/private/var/vm/kernelcore`, through the file's pinned extent
map (nextbsd/nextbsd-kernel#216). `0008` makes `dumpon /path/to/file`
configure it: an absolute path outside `/dev` is opened as is and
`DIOCSKERNELDUMP` goes to the kernel's file dumper. `savecore` reads a
regular file as a dump medium with 4096-byte sectors and keeps absolute
paths without a `/dev/` prefix. A configured dump file cannot be written,
so savecore cannot clear its header while it is configured; savecore says
to run it before `dumpon`, or after `dumpon -r`. On a kernel without the
file dumper, dumpon says the kernel cannot dump to a regular file; on ZFS
the kernel refuses the file. Devices and netdump are unchanged.

## `0009`: virtual_oss Bluetooth backend

releng/15.2's `lib/virtual_oss` builds only the `null` and `oss` backends,
so `voss_bt.so` was missing: `virtual_oss -P /dev/bluetooth/<addr>` exited,
and `virtual_bt_speaker` exited at startup because it dlsyms its AVDTP
acceptor from that file (nextbsd/nextbsd#485). `0009` builds `bt` when
`MK_BLUETOOTH` is on, installing `/usr/lib/virtual_oss/voss_bt.so` (SBC
only; no `HAVE_LIBAV`, so no AAC or ffmpeg). `Makefile.inc1` adds
`lib/libbluetooth` and `lib/libsdp`, which it links, to `_prebuild_libs`,
because buildworld builds all of `lib/` before installing any of it into
the sysroot. `virtual_oss` loads the `bt` backend from `/usr` instead of `/usr/local`.

## `0010`: no FreeBSD Bluetooth daemons or tools

`bluetoothd` and `bluetooth(8)` from `nextbsd-userland` are NextBSD's only
Bluetooth userland (E16, nextbsd/nextbsd#473): they do controller setup,
pairing, SDP, HID, firmware download and the A2DP sink. `0010` stops world
building the FreeBSD programs that did those jobs, so they never reach the
stage: `usr.sbin/bluetooth` (`hcsecd`, `sdpd`, `bthidd`, `bthidcontrol`,
`iwmbtfw`, `rtlbtfw`, `ath3kfw`, `bcmfw`, `hccontrol`, `l2control`, `l2ping`,
`sdpcontrol`, `btpand`, `rfcomm_pppd`, `bluetooth-config`), `usr.bin/bluetooth`
(`bthost`, `btsockstat`, `rfcomm_sppd`), `virtual_bt_speaker`, and the
Bluetooth rc.d scripts. Their man pages and their `/etc/bluetooth`,
`/etc/defaults` and `/etc/devd` configuration go with them. `MK_BLUETOOTH`
stays on, so `libbluetooth`, `libsdp`, `ng_bluetooth(4)`, the netgraph
Bluetooth headers and `0009`'s `voss_bt.so` are still built.

## `0011`: loader boot-video mode

The first loader patch for NextBSD's graphical boot (nextbsd/nextbsd#542,
nextbsd/nextbsd-freebsd-compat#77). `loader.efi` takes on boot.efi's role
and decides xnu's `Boot_Video` `v_display` once, in `main()` before the
console is probed:

- **graphics** (`GRAPHICS_MODE`, 1) when ConOut lists no serial port, the
  load options have none of `-v`, `-s`, `-a`, `-h`, `-D`, and there is a
  GOP framebuffer;
- **text** (`FB_TEXT_MODE`, 2) otherwise: the stock loader, unchanged.

In graphics mode no loader text reaches the screen. `efi_cons_putchar()`
keeps it in a 16 KB replay ring and teken draws nothing, so the screen
belongs to the boot splash; comconsole output is never kept. The loader
drops to text and replays the ring when the boot flags or `loader.conf`
ask for verbose, single-user or a serial console (`boot_verbose`,
`boot_single`, `boot_askname`, `boot_serial`, `boot_multicons`, or
`comconsole` in `console`), when something must wait for the user (the
beastie menu, a password or GELI prompt), and on every error path: the
`OK` prompt after a failed boot, `interactive_interrupt()` and a loader
panic. No key leaves graphics mode, as on Darwin, so autoboot boots at
once in that mode. `boot-video [status | is-graphics | text]` reports
or changes the mode.

CI's OVMF/AAVMF list the UART in ConOut (the loader prints
`Console: efi (0x20000000)`, `RB_MULTIPLE`), so CI stays in text mode and
its serial output is unchanged.

## `0029`: the graphical boot is opt-in

The boot splash belongs to the desktop, not to base
(nextbsd/nextbsd#1136). `loader.lua` leaves graphics mode, as `0011` does
for `boot_verbose`, unless `loader.conf` sets `boot_splash="YES"`. The
desktop packages set it (nextbsd-pkg's `NextBSD-bootloader-splash`, one
file, `/boot/loader.conf.d/bootsplash-enable.conf`); NextBSD Server never
installs it, so a Server boots to a muted text console: loader text, the
kernel's quiet screen (`boot_mutemsgs`), then the login prompt. Like
`com.apple.Boot.plist`, the booter's configuration decides. A text boot
gets the stock loader: the autoboot countdown, the prompt, and `bootenv`
and `boot -r` there; no splash and no Startup Manager.

## `0012`: exact-RGB fill; no GOP SetMode to the same mode

Primitives for the boot splash (nextbsd/nextbsd-freebsd-compat#78).
`gfx.fb_fill_rgb(r, g, b [, x1, y1, x2, y2])` fills the framebuffer, or a
rectangle clipped to it, with an exact colour as one GOP `VideoFill`.
`gfx.fb_drawrect` only paints the 16-colour teken palette, and scaling a
PNG to full screen needs about 33 MB of loader heap at 4K; the fill
allocates nothing. `gop_autoresize()` (`efi-autoresizecons`) no longer
calls `SetMode()` when the best mode is already the current one, because
`SetMode()` clears the screen to black even then.

## `0013`: the loader → kernel `boot_video` record

The loader hands the kernel one record that describes the screen it
left, as boot.efi hands xnu its `Boot_Video`
(nextbsd/nextbsd-freebsd-compat#80; the kernel side is
nextbsd/nextbsd-kernel#407). `stand/common/nbsd_boot_video.h` is a
byte-identical copy of nextbsd-kernel's
`src-overlay/sys/sys/nbsd_boot_video.h`; keep the two in step.

- Every UEFI boot gets a `MODINFOMD_NBSD_BOOT_VIDEO` (0x2001) record:
  `v_display` (1 graphics, 2 text), the GOP framebuffer's base, size,
  row bytes and depth, `HIDPI` at 200 ppi or more, the
  `bootsplash_style` colours, and in graphics mode the logo and spinner
  rectangles. `MODINFOMD_EFI_FB` stays.
- In graphics mode NextBSD's logo (`/boot/images/nextbsd-logo.png`, or
  `@2x` at scale 2) goes to the kernel as the stock `MODINFOMD_SPLASH`.
  The loader no longer reads `splash=` or `shutdown_splash=`, so the
  FreeBSD logo never reaches the kernel, and the "Loading splash ok"
  lines are gone.

## `0014`: the loader paints the boot splash

The boot.efi paint (nextbsd/nextbsd-freebsd-compat#79). In boot-video
graphics mode, `loader.lua` paints in one pass right after
`efi-autoresizecons`: the `bootsplash_style` background (`black`
`#000000`, also when unset, or `grey` `#BEBEBE`) as one exact-RGB fill;
the NextBSD logo centred on `height/2` at 1x or 2x; and spinner frame 0,
40 px (80 px at 2x), white on black or black on grey (no longer since
`0020`).
`gfx.boot_splash()` returns the geometry from the same C code that fills
the `boot_video` record (`0013`), and the loader's alpha blend rounds as
`nbsd_boot_video.h` specifies, so the kernel repaints the same pixels.
The four PNGs come verbatim from nextbsd-kernel `assets/bootsplash/`
(`gen-bootsplash.py`) and install to `/boot/images/`.

## `0015`: startup keys

Darwin's startup keys (nextbsd/nextbsd-freebsd-compat#85). On a boot
that would otherwise be graphics, `loader.efi` polls `ConIn` for up to
200 ms at entry:

| Key held | Result |
|---|---|
| Command-V (Windows-V on a PC keyboard), or V | verbose boot, text console, no countdown |
| Command-S, or S | single-user boot, text console, no countdown |
| Esc | text loader, stopped at its `OK` prompt |

Text boots (serial consoles, CI) never poll, so they are unchanged.

## `0016`: splash heap overflow fix

`gfx.fb_putmask()` (`0014`) recoloured the spinner PNG up to
`png_datalen`, which pnglite sets one filter byte per row larger than
the decoded image. It wrote past the image buffer and the loader
panicked in `bi_load()` ("corrupt memlist2") on every graphics boot. The
loop and `build_splash_module()`'s copy now use `width * height * bpp`.

## `0017`: under U-Boot, the screen is the console

U-Boot's EFI sets no `ConOut`, `ConOutDev` or `ConIn` variable, so stock
`parse_uefi_con_out()` asks for both consoles on every U-Boot boot
(`console="efi,comconsole"`, `RB_MULTIPLE`), and `0011` never enters
graphics mode (nextbsd/nextbsd-freebsd-compat#88). When the firmware
vendor is `Das U-Boot` and there is a GOP, the loader now uses the screen
only: `console="efi"`. This is how the Raspberry Pi 5 family boots
(nextbsd/nextbsd#687). Other firmware, and U-Boot with no display, keep
the stock behaviour. For a serial console under U-Boot, set
`console="efi,comconsole"` or `boot_serial="YES"` in `loader.conf`.

## `0018`: no double colour reduction through GOP `Blt()`

`gfx_fb_putimage()` reduces each channel to the framebuffer's width
before blitting, which the direct-write path needs. GOP `Blt()` takes
8 bits a channel and packs them itself, so on a 15/16 bpp GOP every
image was reduced twice (nextbsd/nextbsd-freebsd-compat#90): under
U-Boot's 16 bpp GOP on a Raspberry Pi 500+ the splash's white spinner
came out a faint green and the cube near black. The reduction now runs
only when the blit will not go through `Blt()`.

## `0019`: graphical boot on virtio-gpu VMs

Three things kept `0011`'s graphics mode off on a VM whose display is
virtio-gpu (nextbsd/nextbsd-freebsd-compat#91):

- **OVMF leaves virtio-gpu unconnected.** It connects only the devices
  its boot needs, so with `-vga none` there is no GOP at all. When no GOP
  exists, the loader connects the PCI display controllers itself, and puts
  that display first in `ConOut`, once, so the firmware lights it on later
  boots instead of showing nothing until the loader runs.
- **virtio-gpu's GOP is blit-only,** under OVMF and AAVMF alike. It is now
  used when no GOP has a linear framebuffer. gfx_fb draws through
  `gop->Blt()`, and the kernel's `virtio_gpu(4)` takes over from the
  splash (nextbsd/nextbsd-kernel#437).
- **Any serial port in ConOut meant text.** Only a serial-primary ConOut
  does now. A serial port behind the screen is mirrored: the loader's
  text goes to it, the autoboot countdown runs there, and a key typed
  there stops at the prompt and leaves graphics mode. The keyboard is
  still ignored. `RB_MULTIPLE` that came only from ConOut isn't exported,
  so the kernel keeps its splash. For a serial console, set
  `console="comconsole"` or `boot_serial="YES"` as before.

## `0020`: the splash without a still spinner

The loader paints the background and the logo only. Its spinner frame
stood still until the kernel's spinner started, which on a virtio-gpu VM
waits for the display driver (about 2.6 s on the amd64 UTM VM) and looks
like a hang. The kernel's first paint adds the spinner already turning,
so the logo comes first and the spinner once the system is working.

## `0021`: `bootenv` and `boot -r` at the prompt

The installed versions of NextBSD, its ZFS boot environments named after
their build (`27.0.0-192`), at the loader's `OK` prompt
([#95](https://github.com/nextbsd/nextbsd-freebsd-compat/issues/95)):
`bootenv` lists them, the one the pool starts first; `bootenv <version>`
starts that one once; `boot -r` lists them numbered and starts the one
picked once (a digit, Return for the first, Esc back to the prompt). That
is the text form of the Startup Manager. On NextBSD `-r` no longer means
FreeBSD's "use the default root". A version started here changes nothing
on the pool: the next restart starts the usual one (`bectl activate`, or
Installed Versions in Update). Only `stand/lua/cli.lua` changes.

## `0022`: the Startup Manager

The graphical Startup Manager
([#95](https://github.com/nextbsd/nextbsd-freebsd-compat/issues/95)): every
installed version as a disk on the boot screen, in the boot screen's own
colour (`bootsplash_style`: black for NextBSD's splash, grey for
Gershwin's).

- **Every graphical start** with more than one version shows it for
  `nextbsd_startup_delay` seconds (3; `0` or `NO` in loader.conf for the
  logo alone), counting down. Any key stops the count; at zero the usual
  version starts.
- **Option (Alt) held** while starting opens it with no count.
  `loader.efi` reads the startup keys through the extended input protocol
  with `EFI_KEY_STATE_EXPOSED`, so firmware that reports a modifier on its
  own is seen; it sets `nextbsd_startup_manager=option`.
- **`boot -r`** at the prompt opens it where there is a framebuffer; the
  numbered list of `0021` otherwise.
- **Keys:** ← → choose, Return starts the chosen version once (as `bootenv`
  does), V and S add a verbose or single-user start, Esc opens the prompt.

New loader pieces: `gfx.fb_text()` / `gfx.fb_font()` (console-font text in
an exact colour with nothing behind it, and the cell and screen size),
`boot-video keyboard` (graphics mode ignores the keyboard, `0019`, until
the Startup Manager takes it), and `stand/lua/startup.lua`, run under
`pcall` so an error is printed and the boot goes on. Its images,
`nextbsd-startup-*.png` (1x, 2x, and `-dark` for a black screen), are in
`src-overlay/stand/images/`.

## `0023`: libarchive.pc

FreeBSD's copy of libarchive leaves out upstream's `build/` directory, and
`libarchive.pc.in` with it, so world installs no `libarchive.pc`. A program
that asks pkg-config for libarchive fails, and because pkg-config fails the
whole query it also loses every other library on that line: DingusPPC in
Software.app's catalog asks for `libcurl libarchive` and linked without
`-lcurl` (nextbsd/apps-software#22). `lib/libarchive/Makefile` now writes
`libarchive.pc` in upstream's form, with the version from `archive.h` and
`Libs.private` from `LIBADD`, and installs it through `PCFILES` as `libz.pc`
is.

## `0031`: the loader leaves the firmware's screen untouched

In a graphical boot the loader paints nothing: no background fill, no
logo, and not the black clear that the firmware's console `SetMode()` does
in `efi_cons_probe()`. The vendor logo stays until the kernel paints its
splash, and the loader knows no splash colors or images (the kernel reads
`bootsplash_style` and draws its built-in logo).

- The `boot_video` record keeps the framebuffer fields and `v_flags`;
  `bg_rgb`, `fg_rgb` and the logo and spinner rectangles stay `0`, "not
  given", and no `MODINFOMD_SPLASH` image is handed over. The kernel
  already falls back to its own geometry and logo then.
- A boot that falls back to text calls `SetMode()` in `cons_update_mode()`,
  so text consoles are unchanged. Leaving graphics mode (Esc at start, a
  key on the serial port, a failed boot, a loader panic) still draws the
  text console and replays the kept text.
- The Startup Manager (`0022`) is unchanged: when it shows, it draws.
- `0027` still calls `SetMode()` when the EDID's preferred mode differs
  from the firmware's (the screen blanks then).
