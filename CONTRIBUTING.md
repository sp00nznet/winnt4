# Contributing

Issues and pull requests are welcome.

## The one rule

**Nothing from Windows goes in the repository.** No CD image and no files
from it (expanded or rebased), no lifted C (`src/gen/`), no catalogs or other
analysis output (`work/`, apart from the address-only seeds in `work/seeds`),
no disassembly listings, nothing generated from NT 4.0's binaries. The tool
ships; its output is made on each person's machine from their own copy.
`.gitignore` covers the usual paths; check `git status` before you commit
anyway. Screenshots of Windows running are fine.

## Where your code comes from

Write it yourself, from NT 4.0's own behavior, Microsoft's documentation and
pcrecomp. Don't bring in code from GPL or LGPL projects (Wine, ReactOS,
DOSBox) or from other emulators, and don't write code with them open.
Permissively licensed code is fine with its notice kept: add a `NOTICE` row
(path, upstream, version, license) and its license text under `LICENSES/`.

## Before a pull request

1. Build from a clean lift: `Setup.cmd -Force`, or the README's "Building by
   hand".
2. Run the checks:
   ```
   py -3 tools/interact.py
   sh tools/filebox_check.sh
   sh tools/run_explorer.sh check 20
   ```
   `interact.py` must match the stage 1 builds (calc's frame and winmine's
   Custom dialog differ by design) and the approved goldens for your
   display; `filebox_check.sh` must show the guest only its box;
   `run_explorer.sh` fails if any host module other than the allowed proxies
   is mapped into the guest. A new behavior comes with a state or a check
   that shows it.
3. A wall you got past goes in `docs/survey.md`'s handoff log: what it looked
   like, what it was, what moved it.

## Where a fix belongs

- A bug in the lifter or the runtime belongs in
  [pcrecomp](https://github.com/sp00nznet/pcrecomp), not here; an answer only
  NT 4.0 needs goes behind `ntguest.h`'s `nt_guest_nt4()` on its `nt4`
  branch, so win2000 and winxp keep working.
- A fix to how NT 4.0 is hosted, lifted or set up goes in `src/`, `tools/` or
  `CMakeLists.txt`, with a comment that says what it fixes and why.
