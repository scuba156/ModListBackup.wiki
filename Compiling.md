## Dependencies

ModListBackup depends on the following libraries:
> - [HugsLib](https://github.com/UnlimitedHugs/RimworldHugsLib)
> - [HugsLibChecker](https://github.com/UnlimitedHugs/RimworldHugsLibChecker)
> - Harmony (Included in HugsLib)
> - ExtraWidgets (Included in ModListBackup)
> - Assembly-Csharp
> - Assembly-Csharp-firstpass
> - UnityEngine

### RimWorld Files

ModListBackup depends on 3 files that can be found within a typical RimWorlds `/RimWorld(Win/Linux)_Data/Managed/` directory. These files are:

> - /Assembly-Csharp.dll
> - /Assembly-Csharp-firstpass.dll 
> - /UnityEngine.dll 

ModListBackup has a build script that should take care of most of the work. It will look for a RimWorld install and load the required libraries from there, otherwise, the [`/lib/`](https://github.com/scuba156/ModListBackup/tree/master/ModListBackup/lib) folder will be used.

### HugsLib and HugsLibChecker

ModListBackup adds HugsLib and HugsLibChecker as NuGet packages and should handle them automatically. If they do not install, then you can install them with the following commands:

> ([HugsLib](https://libraries.io/nuget/UnlimitedHugs.Rimworld.HugsLib)) | `Install-Package UnlimitedHugs.Rimworld.HugsLib -Version 4.0.1`

>([HugsLibChecker](https://libraries.io/nuget/UnlimitedHugs.Rimworld.HugsLibChecker)) | `Install-Package UnlimitedHugs.Rimworld.HugsLibChecker -Version 4.0.0`

### ExtraWidgets

ExtraWidgets is a separate mod of mine that is currently included with ModListBackup. It provides extra UI elements that ModListBackup takes advantage of. Source will be available later

## Troubleshooting

### RimWorld is installed but it cannot compile
If you are sure RimWorld is installed but the build script cannot find it, then check that [`build/RimWorldLocations.txt`](https://github.com/scuba156/ModListBackup/blob/v2.0/ModListBackup/build/RimWorldLocations.txt) contains the directory that stores RimWorld. 

**NOTE:** The tilde(~) can be used to point to a users home directory.

If you add a path to this file, please consider creating a pull request to add it to the repository.