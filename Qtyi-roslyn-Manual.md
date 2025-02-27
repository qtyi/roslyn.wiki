# Overview
Qtyi/roslyn is a fork of [dotnet/roslyn](https://github.com/qtyi/roslyn/) and provides extra language features for C# and VB.NET for better coding experience.

Available features:
* [internals-visible-from](/qtyi/roslyn/wiki/Access-Internal-Members)
* [generic-alias](/qtyi/roslyn/wiki/Generic-Imports)
* [source-modification](/qtyi/roslyn/wiki/Modificative-Source-Generator)

# Installing
* For cli users, you shall add the NuGet package [Qtyi.Net.Compilers.Toolset.DevEnv](https://www.nuget.org/packages/Qtyi.Net.Compilers.Toolset.DevEnv/) to your C#/VB projects. Compilers in this package will override the version installed with MSBuild.
* For Visual Studio users, **not only you shall add the NuGet package above** but as well:
  * If you want to develop in a new Visual Studio hive, you shall following this steps:
    1. Install Visual Studio with version higher than `17.8`.
    2. Clone this repository.
    3. Switch to branch (named like `VS17.14P1` for Visual Studio 2022 17.14.0 Preview 1.0 version).
    4. Run Restore.cmd.
    5. Run Deploy.cmd.
    * It then shall startup a Visual Studio instance named **Qtyi**. You can also startup this instance by `devenv /rootsuffix Qtyi` via **Developer Command Prompt** / **Developer Powershell**.
  * If you want to use in your daily developing, you shall following this steps:
    1. Install Visual Studio with version higher than `17.8`.
    2. Clone this repository.
    3. Switch to branch (named like `VS17.14P1` for Visual Studio 2022 17.14.0 Preview 1.0 version).
    4. Run Restore.cmd.
    5. Run Pack.cmd.
    6. Find extension files with `.vsix` extension in `/artifacts/VSSetup/Release` and double click to install.