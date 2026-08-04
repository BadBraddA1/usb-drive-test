# USB Drive Test

Checks whether a thumb drive is **legit** — can it actually store as much data as it claims?

## What it does

1. Lists external USB volumes on your Mac
2. **Erases** the drive by filling it with verifiable test files
3. Reads every byte back and checks checksums + patterns
4. Reports **PASS** or **FAIL** (fake capacity, corruption, or early write failure)

This catches many counterfeit drives that say "512 GB" but only hold 8 GB.

## Quick start

```bash
# Plug in the USB drive, wait for it to mount, then:
~/usb-drive-test/usb-drive-test
```

Or add to PATH once:

```bash
chmod +x ~/usb-drive-test/usb-drive-test
ln -sf ~/usb-drive-test/usb-drive-test ~/.local/bin/usb-drive-test   # if ~/.local/bin exists
usb-drive-test
```

## Options

| Flag | Meaning |
|------|---------|
| `--mount /Volumes/MyUSB` | Skip picker, test this volume |
| `--size 64GB` | Compare against expected capacity (also accepts GiB, MB, etc.) |
| `--quick` | Only write ~1 GiB (fast smoke test, not a full legitimacy check) |
| `--keep-files` | Don't delete `.usb-drive-test/` folder after |
| `--yes` | Skip name confirmation (use with `--mount` only) |

## Examples

```bash
# Full test on a drive you think is 128 GB
~/usb-drive-test/usb-drive-test --mount /Volumes/KINGSTON --size 128GB

# Fast 1 GB smoke test
~/usb-drive-test/usb-drive-test --mount /Volumes/KINGSTON --quick

# Interactive (pick from list)
~/usb-drive-test/usb-drive-test
```

## Gold-standard alternative (optional)

Install [F3](https://github.com/AltraMayor/f3) via Homebrew for the industry-standard tool:

```bash
brew install f3
diskutil list external          # find device, e.g. disk4
diskutil unmountDisk /dev/disk4
f3write /Volumes/YOURVOLUME && f3read /Volumes/YOURVOLUME
```

Our script is safer for most users because it works on the mounted volume and doesn't require unmounting the whole disk.

## Warning

**All existing data on the selected volume will be destroyed.** Type the volume name exactly when prompted to confirm.
