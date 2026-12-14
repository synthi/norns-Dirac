# fates-armhf — engine plugins built natively on a Fates

This folder carries the three SuperCollider plugins **compiled natively on
a Fates norns**, for units where the upstream prebuilt engine
(`ugen/prebuilt/`) does not load:

- `Dirac.so`, `Noether.so`, `Varia.so` — the engine plugins
- `Dirac.sc`, `Noether.sc`, `Varia.sc` — their SuperCollider classes
  (identical to the repo's `ugen/*.sc.in`)
- `BUILD` — marker file, see below

Use this on **Fates** units (okyeron images ship Raspbian Buster on
armv7l). On official norns and norns shield images the upstream install
works; ignore this folder.

Build host: Fates, okyeron image `fates250926`, Raspbian Buster
(Debian 10), armv7l, g++ (Debian 8.3.0). Built with the repo's own
`make install` (default flags: `FRAMELENGTH=64`, `DIRAC_MAX_GRAINS=32`,
`-std=c++17 -O2 -ffast-math`), then verified on that same unit: `dlopen`
succeeds for all three plugins and scsynth's boot log reports no plugin
problem.

## Install (manual copy, needs SSH)

SSH in — `ssh we@fates.local`, password `sleep` on okyeron images — and
copy the folder contents into SuperCollider's Extensions directory. Do
this **before** opening the script; if the script already ran, the same
copy replaces the bad binaries:

1. If you installed the script with maiden
   (`;install https://github.com/synthi/norns-Dirac`), the folder is
   already on the device. One line does it:

   ```
   d=$(find ~/dust/code -maxdepth 1 -type d -iname 'norns-dirac' | head -1); mkdir -p ~/.local/share/SuperCollider/Extensions/Dirac && cp "$d"/fates-armhf/*.so "$d"/fates-armhf/*.sc "$d"/fates-armhf/BUILD ~/.local/share/SuperCollider/Extensions/Dirac/
   ```

2. Or from a laptop, after downloading this folder:

   ```
   scp -r fates-armhf we@fates.local:/tmp/
   ssh we@fates.local 'mkdir -p ~/.local/share/SuperCollider/Extensions/Dirac && cp /tmp/fates-armhf/*.so /tmp/fates-armhf/*.sc /tmp/fates-armhf/BUILD ~/.local/share/SuperCollider/Extensions/Dirac/'
   ```

Then SYSTEM > RESTART and load **norns-dirac**.

## The BUILD marker

`BUILD` starts with `source build`, which is exactly what the script's
first-run installer checks to leave an engine in place. **Do not delete
it**: without it the installer would overwrite these files with the
incompatible prebuilt ones the next time the script loads. (The wording
is a re-use of what `make install` writes; nothing was actually compiled
on your unit unless you built the engine yourself, last section below.)

## Verify (optional)

```
file ~/.local/share/SuperCollider/Extensions/Dirac/*.so
```

On Buster these report `pie executable` — that is how this OS's `file`
(5.35) names a valid dynamically linked object; `readelf -h` reports
`Type: DYN (Shared object file)`. md5 sums:

| file | bytes | md5 |
|---|---|---|
| Dirac.so | 37004 | `41db1ecf6cebcab3d4d72eceebc56b2e` |
| Noether.so | 43216 | `9a45e08868e2354fd93e18018ea0c796` |
| Varia.so | 13264 | `ea216b0911abb0a82d695f4b6a585756` |

## Or build the engine on the Fates instead

The Fates image ships g++ 8 and the SuperCollider headers, so you can
compile in place:

```
cd ~/dust/code/norns-dirac/ugen && make install
```

This fork's `ugen/Makefile` accepts how Buster's `file` labels the freshly
linked objects; on an unpatched Makefile run this once first:

```
sed -i "s/grep -q 'shared object'/grep -qE 'shared object|pie executable'/" ugen/Makefile
```

`make install` verifies by `dlopen` before installing and stamps `BUILD`
as a source build, so the auto-installer won't replace the binaries. Then
SYSTEM > RESTART.
