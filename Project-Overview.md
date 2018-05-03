**Software Requirements**

This project requires Monogame and an editor for C#. We used Visual Studio as our editor and much of this guide is written assuming you are using Visual Studio. Note that Monogame is required for the program to run, so you must install it even if you don't plan on doing any work in it. 

**Building**

After you download the project from git, execute Protobuild.exe --generate <platform> in the main directory, where <platform> is one of: "Windows", "Linux", or "MacOS". If you are on a non-Windows platform, you will need to add mono before the Protobuild.exe call. Using Visual Studio, open the project using the ".sln" file that Protobuild has generated

If when editing you have added/removed files, or changed project settings, you will have to run Protobuild.exe --sync to update the project definition files with the changes you made. Again, non-Windows users will need to add mono before the Protobuild.exe call. If you forget to sync before deleting the solution file, your new files will remain on disk, but all file changes to the project will not be saved and will need to be redone. If you ever want to clean up the generated files, run Protobuild.exe --clean

**Running on a Single Machine**

In Visual Studio, after opening the prohect, right-click on the solution file in the solution explorer. Under startup projects select "Multiple startup projects" and set SimManager and SimViewer to "Start." Make sure NGAPI is set to "none." Then, go to debug -> start debugging to run the project. In SimManager, you'll be able to select two algorithms and play them against one another, if you don't select algorithms, the program will run with the default algorithm.

**Runing on Multiple Machines**

[TODO]

**Writing an Algorithm**

See [Algorithm Overview](https://github.com/NGGameSim/NGGameSim/wiki/Algorithm-Overview/)
