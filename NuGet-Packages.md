# Qtyi Roslyn NuGet packages

Qtyi/roslyn provides NuGet packages built from the `internals-visible-from` feature branches.
They add `InternalsVisibleFrom` (`/friendaccessto`) support to Roslyn.

These packages are an **unofficial fork** based on Microsoft's .NET Compiler Platform
("Roslyn"). They are not affiliated with Microsoft. Assembly names and namespaces are
unchanged from Roslyn, so references and `using` directives remain the same.

See [Access Internal Members](/qtyi/roslyn/wiki/Access-Internal-Members) for the feature
description and usage.

## Supported versions

Packages are published for these Roslyn versions (the NuGet package version matches the
Roslyn version):

`2.3.0`, `2.3.1`, `2.3.2`, `2.4.0`, `2.6.0`, `2.6.1`, `2.7.0`, `2.8.0`, `2.8.2`, `2.9.0`,
`2.10.0`, `3.0.0`, `3.1.0`, `3.2.0`, `3.2.1`, `3.3.0`, `3.3.1`, `3.4.0`, `3.5.0`, `3.6.0`,
`3.7.0`, `3.8.0`, `3.9.0`, `3.10.0`, `3.11.0`, `4.0.0`, `4.0.1`, `4.1.0`, `4.2.0`, `4.3.0`,
`4.3.1`, `4.4.0`, `4.5.0`, `4.6.0`, `4.7.0`, `4.8.0`, `4.9.2`, `4.10.0`, `4.11.0`, `4.12.0`,
`4.13.0`, `4.14.0`, `5.0.0`, `5.3.0`, `5.6.0`, `5.9.0`, `5.12.0`, `5.13.0`.

## Packages

| Package | Official Roslyn counterpart | Contents |
|---|---|---|
| `Qtyi.Roslyn.InternalsVisibleFrom` | `Microsoft.CodeAnalysis` | All-in-one metapackage. References `Workspaces.CSharp` and `Workspaces.VisualBasic`; contains no assemblies itself. |
| `Qtyi.Roslyn.InternalsVisibleFrom.Compilers` | `Microsoft.CodeAnalysis.Compilers` | Metapackage for both compilers. References `CSharp` and `VisualBasic`; contains no Workspaces assemblies. |
| `Qtyi.Roslyn.InternalsVisibleFrom.Compilers.Toolset` | `Microsoft.Net.Compilers.Toolset` | MSBuild compiler toolset: `csc`, `vbc`, `VBCSCompiler`, `csi`, MSBuild tasks/targets and compiler assemblies. This package wires `@(InternalsVisibleFrom)` to `/friendaccessto`. |
| `Qtyi.Roslyn.InternalsVisibleFrom.Common` | `Microsoft.CodeAnalysis.Common` | `Microsoft.CodeAnalysis.dll`: core compiler API and shared `InternalsVisibleFrom` infrastructure. |
| `Qtyi.Roslyn.InternalsVisibleFrom.CSharp` | `Microsoft.CodeAnalysis.CSharp` | `Microsoft.CodeAnalysis.CSharp.dll`: C# compiler, `/friendaccessto` command-line and options, friend-access checks and emit. |
| `Qtyi.Roslyn.InternalsVisibleFrom.VisualBasic` | `Microsoft.CodeAnalysis.VisualBasic` | `Microsoft.CodeAnalysis.VisualBasic.dll`: Visual Basic compiler, `/friendaccessto` command-line and options, friend-access checks and emit. |
| `Qtyi.Roslyn.InternalsVisibleFrom.Workspaces` | `Microsoft.CodeAnalysis.Workspaces.Common` | `Microsoft.CodeAnalysis.Workspaces.dll`: shared Workspaces APIs and option serialization plumbing. |
| `Qtyi.Roslyn.InternalsVisibleFrom.Workspaces.CSharp` | `Microsoft.CodeAnalysis.CSharp.Workspaces` | `Microsoft.CodeAnalysis.CSharp.Workspaces.dll`: C# Workspaces services, including `CSharpOptionsSerializationService`. |
| `Qtyi.Roslyn.InternalsVisibleFrom.Workspaces.VisualBasic` | `Microsoft.CodeAnalysis.VisualBasic.Workspaces` | `Microsoft.CodeAnalysis.VisualBasic.Workspaces.dll`: Visual Basic Workspaces services, including `VisualBasicOptionsSerializationService`. |

## Installing

Use the package version that matches the Roslyn version you want. For example:

```shell
dotnet add package Qtyi.Roslyn.InternalsVisibleFrom --version 5.13.0
```

Component packages can be referenced directly when only part of Roslyn is needed:

```shell
dotnet add package Qtyi.Roslyn.InternalsVisibleFrom.Compilers --version 5.13.0
dotnet add package Qtyi.Roslyn.InternalsVisibleFrom.Workspaces.CSharp --version 5.13.0
```

For command-line/MSBuild compiler replacement, use the toolset package and declare the
assemblies whose internals you want to access with `InternalsVisibleFrom`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <PackageReference Include="Qtyi.Roslyn.InternalsVisibleFrom.Compilers.Toolset"
                      Version="5.13.0"
                      PrivateAssets="all" />
    <InternalsVisibleFrom Include="B" />
  </ItemGroup>
</Project>
```

## Dependencies and compatibility

- Qtyi packages depend on each other with exact versions, for example
  `Qtyi.Roslyn.InternalsVisibleFrom.Workspaces.CSharp` depends on `CSharp`, `Workspaces`
  and `Common` at the same version.
- `Qtyi.Roslyn.InternalsVisibleFrom.Compilers.Toolset` is a build-time toolset package,
  not a normal library reference.
- Target frameworks, third-party dependencies and package asset layout mirror the
  corresponding official Roslyn package for the same version. Older versions may have
  different TFMs and dependency versions.
- Do not reference both the official `Microsoft.CodeAnalysis.*` packages and the matching
  Qtyi packages in the same project: both provide assemblies with the same names.
- The packages are licensed under the MIT license.

## Package metadata

- Authors: `Qtyi`
- Project: https://github.com/qtyi/roslyn
- Repository: https://github.com/qtyi/roslyn (branch `{version}-internals-visible-from`)
- License: MIT
- Tags: `qtyi`, `roslyn`, `internalsvisiblefrom`, `internalsvisibleto`, `friend-assembly`, `codeanalysis`, `compiler`, `csharp`, `visualbasic`, `workspaces`
