# Code signing policy

## Windows

The Windows installer (the `.msi` inside `AtlasEliteCrew-Setup-<version>-win-x64.zip`) and the program it installs (`AtlasEliteCrew.exe`) are not signed yet. Windows can show "Unknown publisher" the first time: choose **More info**, then **Run anyway**. Check the file by its SHA256 below.

To see whether a file is signed, right-click it, choose Properties and look for a **Digital Signatures** tab, or run in PowerShell:

```
Get-AuthenticodeSignature .\AtlasEliteCrew-Setup-<version>-win-x64.msi
```

## Linux

The `.deb` is not signed. Check it by its SHA256 below.

## How a release is made

- Every build is made from the private source by the project owner or by a build agent working for the owner.
- The owner approves what is published, and the files are then put on the [Releases page](https://github.com/ai4coo/AtlasEliteCrew/releases).
- No hosted build service of GitHub is used.

## Checking a download

In PowerShell:

```
Get-FileHash .\AtlasEliteCrew-Setup-<version>-win-x64.zip -Algorithm SHA256
```

On Linux:

```
sha256sum atlaselitecrew_<version>_amd64.deb
```

Compare the result with the line for that file in `SHA256SUMS` on the release page.

## Roles

The project owner, Take Two Partners, LLC, is the only maintainer: author, reviewer and approver of every release.

## Privacy

See [PRIVACY.md](PRIVACY.md).

## Reporting a problem

Open an issue at https://github.com/ai4coo/AtlasEliteCrew/issues.
