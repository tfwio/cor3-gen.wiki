## Compiling

Targeting Windows Vista/7/8

This project is built against Microsoft.NET Framework v4.5 and compatible tools.  Any tool-chain that harnesses MSBUILD v5.0 using .NET v4.5 + NuGet package-manager should compile.  That means VisualStudio >= 2012 should work (including 'desktop' Express versions).

**SharpDevelop** — [build.sharpdevelop.net/BuildArtefacts](http://build.sharpdevelop.net/BuildArtefacts/) is used predominantly (v5.0).

To compile this application, we recommend using ICSharpCode.SharpDevelop v4 or v5.  Any version of VisualStudio equipped to handle .NET Framework v4.5 will do, though SharpDevelop is the tool of choice here, as it allows us to develop within the context of a variety of frameworks ranging from DOTNET v2.0–v4.5 (or perhaps v5.0).

Instructions are not complete yet for compiling but if you have issues, feel free to contact me via comments or bug-tracking.  Other then that, it really shouldn't be that hard to figure out how to compile.

- git clone
- update/init submodules
- (optionally) to ignore the obsolete version of generator, Remove obsolete reference projects from SLN.  You might do this if you compile using VisualStudio (including 'express' versions).  SharpDevelop will probably function properly without removing the project references.
- Restore the NuGet packages.
- At this point SQLite runtime dll is probably missing from the feature project.  Make sure that each of the projects are compiling x86 binaries.  Within the `cor3.data` project, select `cor3.data/x86/SQLite.Interop.dll` and change the property "Copy to output directory" to `Always` or `Preserve Newest`.  Note that if this step is skipped, the project might compile correctly, however will break down if and when SQLite is used.
    - In regard to restoring NuGet packages: SQLite is used in `cor3.data`, `generator.lib` and the feature project.  We always target `x86` for platform, therefore use the x86 version of sqlite.dll.  I noticed that when updating nuget packages, the binary dll files are not restored always to the GeneratorTool project-space.  There are a few ways to fix this, as I hadn't chosen one yet.
- Once the above steps are completed, you should be able to compile GeneratorTool and Generator.Lib.

AvalonDock and Fluent are not used by the feature "GeneralTool" project.  You can remove AvalonDock, Fluent and the project simply named "Generator" in order to successfully compile.

### Notes

At a time, I had incorporated and/or referenced various versions of Microsoft Access runtime (ACE/OLEDB Connector), MySQL.NET (SqlServer is generally part of .NET default internals).  Currently there are several redistributables available for various versions of Microsoft Office/Access runtime, however have not implemented then Access types in the new version due to a new semantic strategy that hasn't taken root yet.  I would like SQLite and other modules to be external to the project which are currently compiled in, currently.