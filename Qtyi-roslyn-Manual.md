# Overview
Qtyi/roslyn is a fork of [dotnet/roslyn](https://github.com/qtyi/roslyn/) and basically add the capability to access `internal`(in C#)/`Friend`(in VB) types and members from other assemblies, even if they do not grant access via `InternalsVisibleToAttribute`s pointing to us.

# Usage
## Installing
* For cli users, you shall add the NuGet package [Qtyi.Net.Compilers.Toolset.DevEnv](https://www.nuget.org/packages/Qtyi.Net.Compilers.Toolset.DevEnv/) to your C#/VB projects. Compilers in this package will override the version installed with MSBuild.
* For Visual Studio users, **not only you shall add the NuGet package above** but as well:
  * If you want to develop in a new Visual Studio hive, you shall following this steps:
    1. Install Visual Studio with version higher than `17.4`.
    2. Clone this repository.
    3. Run Restore.cmd.
    4. Run Deploy.cmd.
    * It then shall startup a Visual Studio instance named **Qtyi**. You can also startup this instance by `devenv /rootsuffix Qtyi` via **Developer Command Prompt** / **Developer Powershell**.
  * If you want to use in your daily developing, you shall following this steps:
    1. Install Visual Studio with version higher than `17.4`.
    2. Clone this repository.
    3. Run Restore.cmd.
    4. Run Pack.cmd.
    5. Find extension files with `.vsix` extension in `/artifacts/VSSetup/Release` and double click to install.

## Sample
There are two projects named `A` and `B`. `A` want to access `B`.
```XML
<!-- A.proj -->
<Project>
  ...
  <ItemGroup>
    <InternalsVisibleFrom Include="B" />
  </ItemGroup>
  ...
</Project>
```
`InternalsVisibleFrom` is designed to be the opposite `InternalsVisibleTo`. They both accept **same format of string value**, but `InternalsVisibleFrom` is just MSBuild element and there is no `InternalsVisibleFromAttribute`.

# Mechanism
* Add a new MSBuild element `InternalsVisibleFrom` to collect information of projects which we want access to.
* Changes to C#/VB `.targets` files to pass the information to their corresponding MSBuild tasks.
* Add a new input property `FriendAccessibleAssemblies` to accept information and pass to compiler executable via a new compiler option.
* Add a new compiler option `friendaccessto` for both C#/VB compiler to accept information. It is at this stage, strings that contains information of projects are processed, **name** and **public key**(if specified) will be collected and wrapped into CompilationOptions and then wrapped into Compilation.
* Add a new method `GetFriendAccessibleAssemblyPublicKeys` to both _public_ and _internal_ `AssemblySymbol` and its derived types to fetch public keys of friend accessible assemblies in order to process them.
* Big change to ReferenceManager, to pass Compilation into, to let ReferenceManager check **name**/**public key** dictionary in CompilationOptions in Compilation to determine whether other PE assemblies shall expose internals to us.
* `SourceAssemblySymbol` check emptiness of **name**/**public key** dictionary to determine whether we import internals or not (that will effect whether an important attribute to be embedded).
* Add a new method `GetFriendAccessibleAssemblyPublicKeys` to both _public_ and _internal_ `AssemblySymbol` and its derived types to fetch public keys of friend accessible assemblies in order to process them.
* Add a new important method `PerformIVFCheck` to deal with the opposite situation to original `PerformIVTCheck`.
* Then we have information of whether we import internals, which access-wanting actions are legal and which are illegal. We report diagnostics for those illegal actions.
* Add a new synthesised attribute symbol `IgnoresAccessChecksToAttributeSymbol` to embed into output assemby if we import internals.
* Changes to PEAssemblyBuilder and PEModuleBuilder to emit `IgnoresAccessChecksTo` attribute syntax for each legal access-wanting.
* Thanks to the magic attribute `IgnoresAccessChecksTo` supported by .NET runtime, we can freely access internals from whoever we want.