# VortekSlicer Windows release acceptance

No current candidate has passed this checklist. The recorded unit/static
checks do not establish these runtime results. Public release needs approval.
Use the exact reviewed source commit and record the Windows version, compiler,
architecture, input files and output hashes with every candidate.

## Build and package evidence

- Build all pinned dependencies, then run the documented Windows application
  build with `--run-tests -i`. Preserve logs and exit codes; identify any local
  dependency workaround separately from a clean-checkout result.
- Confirm the executable and DLL version metadata identify VortekSlicer and
  Vortek Manufacturing. Check x64 first; ARM64 needs its own build/runtime
  evidence. A configured ARM64 CPack fixture is not an ARM64 application build.
- Confirm the installed tree includes its required DLLs, Python runtime,
  translation catalogs, profiles, resources and `LICENSE.txt`.
- Generate an internal NSIS/portable candidate, record SHA-256 hashes, and
  inspect its actual file list. Do not use the inherited MSIX identity.
- Check on a disposable clean Windows environment with required runtime
  prerequisites. Do not install an untested candidate system-wide on this host.

## Identity and coexistence

- Inspect the main window, loaded-project title, splash version, About dialog,
  diagnostics, shortcuts, executable properties and installer captions.
  Existing upstream graphics are a known incomplete branding item until
  approved Vortek assets are available. Preserve upstream credits/licenses.
- Launch beside a normal OrcaSlicer installation with disposable configurations.
  Verify normal Vortek storage uses its own application-data directory and
  `VortekSlicer.conf`; presets, logs, caches, plugins and fallback credentials
  stay below the selected Vortek directory.
- Put an upstream `data_dir` fixture beside the executable: it must remain
  untouched. Add `VortekSlicer-data`: only that directory should be selected.
  Test `--datadir` with a separate explicit fixture. Never select production data.
- Verify separate credential-store service behavior without real accounts.
  Account import/migration is not supported or implicitly authorized.
- Exercise Windows file-association opt-in and removal. Preserve foreign
  ownership and an existing Orca protocol handler. Verify both apps can launch.
- Normal automatic/manual update checks must offer no Orca installer. Review
  provider-directed upgrade handling and cloud callbacks before enabling an
  account integration. Offline model preparation/slicing must remain usable.
- Test NSIS install/upgrade/uninstall in the disposable environment. Removing
  Vortek must leave Orca's installation, associations and user data intact.

## Automated Windows CLI acceptance

With the current product executable and resources built, run:

```powershell
C:\Vortek_Manufacturing\Tools\CMake\bin\ctest.exe --test-dir build/tests -C Release -L RequiresApp --output-on-failure
```

The `cli_roundtrip` check uses the shipped P1S/PLA/0.20 mm Standard presets and
repository cube. It checks captured help identity, slicing, nonempty extrusion
and temperature commands, 3MF geometry/settings and re-slicing consistency.
Each invocation uses fresh `--datadir` directories below the test build tree;
logs and a summary containing input/executable/DLL/output hashes remain there.
The test never sends G-code to a printer. A missing binary is reported as
skipped (77), which is not functional validation. This check does not replace
GUI preview, transforms, co-installation, packaging or clean-machine acceptance.

To exercise the files staged for users, run the same test against the installed
launcher after extracting the portable archive or staging the install:

```powershell
python tests/cli/test_cli_roundtrip.py --binary build/OrcaSlicer/orca-slicer.exe `
    --source-root . --work-root build-validation-temp/installed-cli --app-key VortekSlicer
```

## Core functional workflow

- Use a repository test cube and an existing supported upstream printer profile
  as test fixtures. Record profile identifiers; do not invent production settings.
- Start the GUI, complete first-run printer/filament/process selection, import
  an STL, transform it and prepare the plate without errors.
- Slice the model, inspect layer preview and export G-code. Verify the output
  contains expected nonempty layers, extrusion/toolpath content and the selected
  profile's expected temperature/start/end commands. Do not send it to a printer.
- Save a 3MF project, close/reopen it, and verify model placement and selected
  settings survive. Re-slice and compare meaningful results rather than timestamp
  or build-label differences. Exercise G-code viewing as a separate launch mode.
- Open a compatible OrcaSlicer 3MF copy and import/export preset copies. Confirm
  schema compatibility and preservation of the original fixture files.
- Repeat startup, import, slicing, preview, export and project round trip from
  the packaged candidate. Record crashes, missing resources and visual issues.

## P1S physical spot check

Use the repository's [20 mm cube](../../tests/data/test_stl/ASCII/20mmbox-LF.stl).
Select **Bambu Lab P1S 0.4 nozzle**, **0.20mm Standard @BBL X1C**, and
the plate type actually fitted to the machine. If the spools are Polymaker's
PolyLite PETG and PolyLite ASA, use the respective shipped PolyLite presets
from the Orca Filament Library. For a different Polymaker product, confirm the
spool-specific preset before using this check.

Slice each material on its own plate. In the preview, check that the bottom and
top layers, infill, and perimeters are present. Before manually running a cube,
check the export for the selected P1S profile and 0.4 mm nozzle, bed and nozzle
temperature commands for the plate and material, layer transitions and
extrusion, and the shutdown sequence. The P1S start template contains temporary
nozzle temperatures for startup operations. Compare printing temperatures with
the resolved preset and first-layer settings. The shipped PolyLite presets
specify textured-plate temperatures of 70 °C for PETG and 100 °C for ASA. Confirm
the plate supports the selected material and settings before printing.

Run the PETG cube first. Observe the first layer and record any lifting,
under-extrusion or shifts, then measure the cooled cube on X, Y and Z. Repeat
with the ASA cube in the printer's appropriate enclosed, ventilated setup.
Record the candidate commit, filament and plate, G-code SHA-256, measured
dimensions and any differences from the same setup in OrcaSlicer. Keep this
hardware result separate from offline multi-filament validation, which can use
two compatible PLA colors and confirm both tool assignments in the preview and
G-code without sending a job.

Release acceptance requires completed evidence for these workflows, unresolved
failures triaged, reviewed source, a reproducible build, and authorized
distribution. Physical printer operation is outside this checklist.
