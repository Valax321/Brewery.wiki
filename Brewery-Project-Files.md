A .brewproj is the starting point for all Brewery projects. It is an XML file very similar to a c# csproj file that defines properties about your project, including rules on what files to build, toolchain settings and different configuration-specific options.

A simple .brewproj looks like:
```xml
<Project Sdk="DevkitProGBA">
    <OutputName>ExampleGame</OutputName>
    <SourceDirectory>src</SourceDirectory>
    <AssetDirectory>assets</AssetDirectory>
    <OptimizationLevel>O2</OptimizationLevel>
    <SystemLib>tonc</SystemLib>
    <AdditionalLibs>
        <Lib>maxmod</Lib>
    </AdditionalLibs>

    <BuildConfigurations>
        <Configuration Name="Debug">
            <OutputName>ExampleGame_Debug</OutputName>
            <OptimizationLevel>Og</OptimizationLevel>
        </Configuration>
    </BuildConfigurations>

    <SourceRules>
        <Compile Target="**/*.arm.c" Language="C" Arch="ARM" />
        <Compile Target="**/*.iwram.c" Language="C" Location="IWRam" Arch="ARM" />
        <Compile Target="**/*.c" Language="C" Arch="Thumb" />
        <Compile Target="**/*.arm.s" Language="ASM" Arch="ARM" />
        <Compile Target="**/*.s" Language="ASM" Arch="Thumb" />
    </SourceRules>

    <AssetRules>
        <Sprite Target="**/*.bmp" />
    </AssetRules>
</Project>
```

All projects must have a top level `<Project>` tag with an `Sdk` attribute telling Brewery what toolchain to use. At the moment, only the `DevKitProGBA` and `NativeToolchain` options are available. Within the project tag all other properties are defined. All general properties are:
|Tag|Type|Description|
|---|----|-----------|
|OutputName|String|The filename (without an extension) of the final build result.|
|SourceDirectory|String|A directory relative to the .brewproj file where source code is found. Source code is processed after assets and results in building the output file. Defaults to 'source'.|
|ExcludeSourceFiles|Glob Patterns|A list of glob patterns for folders/files within `SourceDirectory` to ignore. Can be used to exclude certain files in different configurations. Each entry should be a tag within this one named `Match`.|
|AssetsDirectory|String|A directory relative to the .brewproj where assets are found. Assets are processed before source files and can even generate their own source files. Defaults to 'assets'.|
|IntermediateDirectory|String|A directory relative to the .brewproj file where intermediate build files such as object files or asset-generated source files are placed. Defaults to 'obj' if not specified.|
|OutputDirectory|String|A directory relative to the .brewproj where the final build results are stored. Defaults to the root of the project directory if not specified.|
|AssetRules|List of asset rule tags|Asset rules to specify how to build various files in the `AssetsDirectory`. See following section for more information.|
|SourceRules|List of source rule tags|Source rules are the same as asset rules, but applying to source code instead of assets. See the following section for more information.|
|DefineSymbols|List of strings|A list of UPPERCASE_DEFINES that should be defined for all source files in the project. Each define should be specified with a `Define` tag within this tag.|

Aside from these options, most toolchains will also have properties specific to them. These will be covered on the toolchain-specific wiki pages.

Once a project file is written, it can be operated on by the [Brewery Project Tool](Project-Tool). See that page for more information on the Project Tool.

TODO: explain how SourceRules and AssetRules works.