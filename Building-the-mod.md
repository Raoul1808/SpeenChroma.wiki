### Because of the structure of the Visual Studio project, the instructions to build the mod are on this wiki page instead of this repository's main README file.

***

This page will guide you on how to compile Speen Chroma.

## Prerequisites
- **[Spin Rhythm XD on Steam](https://store.steampowered.com/app/1058830/Spin_Rhythm_XD/)**
- **BepInEx for IL2CPP games** *(recommended: use the [dedicated installer](https://github.com/SRXDModdingGroup/SRXDBepInExInstaller/releases/latest))*
- **Any IDE capable of compiling C# .NET Framework 4.7.2 projects** *(recommended: [Visual Studio](https://visualstudio.microsoft.com/))*


## Clone the repository

[Clone this repository.](https://github.com/Raoul1808/SpeenChroma)

If you are using GitHub Desktop, click on the green *Code* button, then *Open with GitHub Desktop*.

If not, either download as a zip or type `git clone https://github.com/Raoul1808/SpeenChroma.git` using a terminal (requires git installed on your system).


## Get the dependencies

Head over to where you cloned/extracted the repository. Go to the parent folder and create a folder called `Libs`.

Then go to your Spin Rhythm XD installation. [Make sure you installed BepInEx](https://github.com/SRXDModdingGroup/SRXDBepInExInstaller/releases/latest) and ran the game at least once to generate the unhollowed binaries. Go in the BepInEx subfolder and copy the following files to the previously created `Libs` folder:

- `core/0Harmony.dll`
- `core/BepInEx.Core.dll`
- `core/BepInEx.IL2CPP.dll`
- `core/UnhollowerBaseLib.dll`
- `unhollowed/Assembly-CSharp.dll`
- `unhollowed/Il2Cppmscorlib.dll`
- `unhollowed/SSD.PlayerServiceManager.dll`
- `unity-libs/UnityEngine.CoreModule.dll`

### Note: Depending on the branch/version of the mod you are building, this requires more or less dependencies. You might want to copy extra files from `unity-libs` and/or `unhollowed`. Check [the csproj file](https://github.com/Raoul1808/SpeenChroma/blob/main/SpeenChroma.csproj) for more information.


## Compile the mod

Open the solution (`SpeenChroma.sln`) and compile the mod.

**If you get a build error from the post-build event, that's normal.** [I made a post-build event that automatically copies the compiled mod in my plugins folder and runs the game to quickly test the changes.](https://github.com/Raoul1808/SpeenChroma/blob/96e6877b6d8c5ff3859cab6c615da9db28b879b5/SpeenChroma.csproj#L66) So if your game isn't installed there, you will get this error.

You could just ignore this error, or you could remove the post-build event. It's up to you. I recommend you change the path, or if you don't want to deal with it just remove the post-build event (if you are contributing to the project, make sure you keep the original post-build event!).