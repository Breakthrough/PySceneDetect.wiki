
## Development

Features and bugs are addressed here on Github. Pull requests are encouraged.

## Branches

Development for upcoming releases happens in the `develop` branch.  When the next release is ready, `develop` should be merged back into `main`, and a new release branch created (e.g. `releases/0.6.2`) at the same point.  From this branch, the documentation is generated and maintained, as well as any bugfixes. Once the release is ready, the exact commit of a particular release should be tagged (e.g. `0.6.2-release`).  Documentation for releases is built from their respective release branches, and the website is built from `main`.

## Releases

Currently @Breakthrough is responsible for tagging, generating, and uploading each release.  This includes the `scenedetect` package on PyPI, signed Windows .EXE builds, and the .MSI installer.