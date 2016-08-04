![Icon](https://github.com/geeklearningio/gl-vsts-tasks-semver/blob/master/Tasks/EncodeSemverToInteger/icon.png)

With this task, you can encode a semantic version number to an integer, assigning each part to configurable bits.

## Add the task to your Build or Release Definition

![Add-Tasks](https://github.com/geeklearningio/gl-vsts-tasks-semver/blob/master/Extension/Screenshots/Add-Tasks.png)

You will find the task in the "Utility" category.

## Configuration

![Configure-EncodeSemverToInteger](https://github.com/geeklearningio/gl-vsts-tasks-semver/blob/master/Extension/Screenshots/Configure-EncodeSemverToInteger.png)

### General

* **Semver to be encoded** - ex : $(GitVersion_SemVer)
* **Output variable name** - ex : VersionCode, which can be further consumed by using $(VersionCode)
* **Minor bits** - Bits used to encode minor
* **Patch bits** - Bits used to encode patch
* **PreReleaseTag bits** - Bits used to encode PreReleaseTag
* **PreReleaseTagBits Map** - Map used to encode PreReleaseTag
* **PreReleaseNumberMinor bits** - Bits used to encode PreReleaseNumberMinor
