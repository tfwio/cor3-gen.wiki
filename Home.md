Welcome to the cor3-gen wiki!

## Compiling

**SharpDevelop** — [build.sharpdevelop.net/BuildArtefacts](http://build.sharpdevelop.net/BuildArtefacts/)

To compile this application, we recommend using ICSharpCode.SharpDevelop v4 or v5.  Any version of VisualStudio equipped to handle .NET Framework v4.5 will do, though SharpDevelop is the tool of choice here, as it allows us to develop within the context of a variety of frameworks ranging from DOTNET v2.0–v4.5 (or perhaps v5.0).

Instructions are not complete yet for compiling but if you have issues, feel free to contact me via comments or bug-tracking.  Other then that, it really shouldn't be that hard to figure out how to compile.

**Remove obsolete reference projects from SLN**

AvalonDock and Fluent are not used by the feature "GeneralTool" project.  You can remove AvalonDock, Fluent and the project simply named "Generator" in order to successfully compile.