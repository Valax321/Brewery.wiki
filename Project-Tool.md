## Project Tool Installation
The Project Tool is the runner for brewery project functions. It can be thought of as similar in function and scope to the `msbuild` or `dotnet *` tools for C#.

Brewery can be installed from the `dotnet` command line utility. It can be installed globally with
```
dotnet tool install [-g] Brewery.ProjectTool
```
or can be installed locally to a project by removing the `-g` switch from the command. When installed, the Project Tool can be invoked with the `brewery` command.

The project tool can be updated with the command:
```
dotnet tool update [-g] Brewery.ProjectTool
```
Search online for documentation about `dotnet`'s tool functionality for a better understanding of this.

### Installing from Source
If you want to use newer experimental Brewery features not yet available in the Nuget releases, there is a batch file available at `src/ProjectTool/LocalToolInstall.bat` in the repository that will replace your current global install of the Project Tool with one built from source. There is no need to manually build the project - the batch file builds the required projects before installation. If you are not on Windows, the commands from within the batch file should be able to be executed manually on both macOS and Linux without any changes.

## Commands
A list of available commands can be seen by running `brewery -h` from the command line, along with the version of Brewery you have installed.

The Project tool currently only features the `build` verb in current published releases. More verbs will be added over time as features are deemed ready for release. If you have built Brewery from source in a non-shipping configuration, you may find other experimental verbs available. These will be unstable or possibly unusable, and are thus hidden in shipping builds.

### Build Command
Invoked with `brewery build` on the command line. This command instructs the Project Tool to build a specified project. The syntax for `build` is:
```
brewery build <path_to_brewproj> [-c/--configuration configuration_name]
```
The path to your project must point to the brewproj file (Brewery equivalent of a .csproj/.vcxproj) itself and not just the directory. In future it may be possible to just specify the directory if only 1 project is present in it.

The `-c` option allows you to specify a build configuration to use. This can be any string value, but usually follows the Debug/Release format that C# projects use by default. If no value is specified, `Release` is used by default internally.