# Resin releases

Public macOS release artifacts for [Resin](https://resin.fyi).

## Install

```sh
brew install chickengods/tap/resin
```

The Homebrew formula selects the Apple Silicon or Intel archive automatically.

## Verify an archive

Each release includes `checksums.txt` and `build-info.json`. From a directory
containing the downloaded release files:

```sh
shasum -a 256 -c checksums.txt
```

## Signing status

The current public preview is unsigned and not Apple-notarized. This repository
contains binaries and release metadata only; it does not contain Resin source code.
