# Pull request checks

Action which is taking care of manifests validation is executing these checks:

## Description

Description property has to exists.

## License

License property has to exists.

## Hashes

Hashes defined in manifest have to match hashes of freshly downloaded files.

## Checkver

Checkver will be used to find new version.
If version defined in manifest is not same as version extracted using checkver, then check fail.

## Autoupdate

This test could fail for these reasons:

1. General error when autoupdating properties
    - [Example](https://github.com/ScoopInstaller/Scoop/issues/3584)
1. Version cannot be matched
    1. Wrong regex
    1. Bad jsonpath
    1. ...
1. URL error

## Autoupdate Hash Extraction

When manifest specify `$.autoupdate.hash` (or architecture specific property), then hashes have to be updated using specified automatic mode.
This check will fail as soon as hash extraction is broken and file is downloaded.

## Lint
Follow the [contribution guidelines](https://github.com/ScoopInstaller/.github/blob/main/.github/CONTRIBUTING.md#for-scoop-buckets) for writing manifests.

Navigate to the root of the bucket and execute the following command to format the manifests:

```powershell
.\bin\formatjson.ps1 -App appName
```