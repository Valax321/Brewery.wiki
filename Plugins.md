Brewery offers a rich plugin system that allows individual projects to specify plugins as C#/VB/F# .dll files that are loaded when the project is. These can be downloaded/built from other sources or developed specifically for a single project.

Plugins should be developed using the `Brewery.ToolSdk` Nuget package, which provides the public framework of Brewey that can be interfaced with. Plugins should be built using the `net6.0` TargetFramework and can have dependencies on just about any other packages/dlls they are distributed with. Example plugins are available within this repository (TODO: I want to make a better example that isn't just a stub project).

Plugins can provide source and asset rules, template generators, pre/build/post-build tasks and even full toolchain implementations.