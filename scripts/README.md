# Building release packages

Build the Release binaries from a clean checkout of `v0.3.1`, following BUILDING.md. Then run the following command with Python 3:

```powershell
py -3 scripts/package-release.py --build-dir build --output-dir packages
```

The packaging script checks the source checkout's Git status and tag, the Release build configuration, the explicitly listed payload files, Windows x64 PE binaries, UTF-8 documents, and SHA-256 checksums of the agreement documents. It does not overwrite existing output. These checks do not replace runtime or hardware testing.

For a catalog update, include the current packages for the other three Windows add-ons. Pass all four filenames explicitly in PowerShell. For example, after placing those packages in the output directory, run

```powershell
$packages = Get-ChildItem -File packages/*-windows-x64.vtrponaddon | Select-Object -ExpandProperty FullName
py -3 scripts/build-addon-catalog.py --output packages/catalog.json @packages
```

The catalog uses URLs under the official `/vtr-pon/addon/download/` path and SHA-256 checksums calculated from the actual package files. Publish the files and catalog as part of the release process.
