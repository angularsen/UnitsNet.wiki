This guide is intended for collaborators with write access, but the same steps could be followed in a pull request.

NuGet Packages
---
We currently have 3 nugets:

### UnitsNet (Core)
The core nuget holds all the widely used units and conversions. More specialized, engineering or scientific domain specific units may later come as additional nugets.

There is an additional WindowsRuntimeComponent target, which has a limited and slightly different public API surface in order to be compatible with WinJS and C++ UWP apps. See "[Creating Windows Runtime Components in C# and Visual Basic](https://msdn.microsoft.com/en-gb/windows/uwp/winrt-components/creating-windows-runtime-components-in-csharp-and-visual-basic)" and [#150](https://github.com/anjdreas/UnitsNet/issues/150). 

* UnitsNet ([nuget](https://nuget.org/packages/UnitsNet) and [.nuspec](https://github.com/anjdreas/UnitsNet/blob/master/Build/UnitsNet.nuspec))
* UnitsNet.WindowsRuntimeComponent ([nuget](https://nuget.org/packages/UnitsNet.WindowsRuntimeComponent) and [.nuspec](https://github.com/anjdreas/UnitsNet/blob/master/Build/UnitsNet.WindowsRuntimeComponent.nuspec))

### UnitsNet.Serialization.JsonNet (pre-release)
Serialization using Json.NET. This is currently considered experimental and the version has suffix `-alpha` to make it a nuget prerelease.

* UnitsNet.Serialization.JsonNet ([nuget](https://nuget.org/packages/UnitsNet.Serialization.JsonNet) and [.nuspec](https://github.com/anjdreas/UnitsNet/blob/master/Build/UnitsNet.Serialization.JsonNet.nuspec))

Versioning
---
We follow [semver versioning](http://semver.org/) and we strive to maintain backwards compatibility. A wishlist of breaking changes is maintained in [#180](https://github.com/anjdreas/UnitsNet/issues/180).

Each nuget has its own `.nuspec` and can do its own versioning, but the core nugets are typically versioned together.

Creating a new release
---
The `master` branch is our stable branch and should be more or less release ready at any given time. Our [build server](http://teamcity.chump.work/guestLogin.html?guest=1) will automatically attempt to publish all the nugets on every `master` commit, and silently fails on versions that are already published. If any of the `.nuspec` files have a different version (should be a newer version), its nuget will be published with that version.

### Core
Locally with the git command line:

1. Add a single commit that updates version of `UnitsNet.nuspec` and `UnitsNet.WindowsRuntimeComponent.nuspec`
1. Title of commit: `"UnitsNet: 3.47.0"`
1. Push to `origin/master` (this repo) or create pull request
1. Add an [annotated tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging#Annotated-Tags) `"3.47.0"` with a bullet list of changes, preferably prefixed with the GitHub issue number for the relevant issue/PR. This will show up on the [Release page](https://github.com/anjdreas/UnitsNet/releases).
1. Push tag to `origin/master` (this repo)

Note: You can use [Build/bump-version-minor.bat](https://github.com/anjdreas/UnitsNet/blob/master/Build/bump-version-minor.bat) and [Build/bump-version-patch.bat](https://github.com/anjdreas/UnitsNet/blob/master/Build/bump-version-patch.bat) to automatically perform steps 1 and 2, but you need to manually edit the tag content as in step 2, either in git or at the [Release page](https://github.com/anjdreas/UnitsNet/releases).

From the GitHub website:

1. Edit the `.nuspec` files (two commits instead of one, use filename in commit title)
1. Create a release at the [Release page](https://github.com/anjdreas/UnitsNet/releases), this is the annotated tag in step 4

Example commit: [UnitsNet: 3.46.1](https://github.com/anjdreas/UnitsNet/commit/e56ea9d5ae8927d148ac9230ef9e4b5390e8c405)

### UnitsNet.Serialization.Json
Same as for Core, except:
* Update the `UnitsNet.Serialization.Json.nuspec` file
* Title of commit: `"JsonNet: 1.0.0-alpha5"`
* Title of tag: `"JsonNet/1.0.0-alpha5"`
* Description in annotated tag should only include changes relevant to serialization

Example commit: [JsonNet: 1.0.0-alpha5](https://github.com/anjdreas/UnitsNet/commit/115f33533b9ce045f81e5d3f3a5e80c2efb45885)
