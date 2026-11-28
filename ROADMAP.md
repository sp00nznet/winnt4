# Roadmap

Explorer runs on NT 4.0's own lifted set ([docs/survey.md](docs/survey.md));
what is left are its open items.

## Next
- **The taskbar**: its clock is empty, the task button is a black box, and
  its gray is the host's 3D face (as in win2000).
- **My Computer's icon** is the generic program icon.
- **ole32**, not lifted yet: the first-logon Welcome is refused without it.
- **Repaints**: the desktop icons under a closed dialog wait for the next
  paint.
- **cmd's `dir`** reports 0 bytes free (filebox_check marks it "open").

## Later
- **NT 4.0 in pcrecomp's main**: the answers behind `nt_guest_nt4()` live on
  the `nt4` branch, so the setup clones it into `../pcrecomp-nt4` instead of
  sharing `../pcrecomp` with the siblings.

## Out of scope
- Shipping Windows NT 4.0's files, or anything generated from them (lifted C,
  disassembly, catalogs, symbol maps): you build from your own CD. The
  address-only seeds in `work/seeds` are the one exception, kept so a relift
  reproduces.
