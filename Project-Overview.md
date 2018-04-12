**Software Requirements**

This project requires Monogame and an editor for C#. We used Visual Studio as our editor and much of this guide is written assuming you are using Visual Studio. Note that Monogame is required for the program to run, so you must install it even if you don't plan on doing any work in it. 

**Building**

The projects are built using Protobuild, allowing easy text-based cross-platform project definition files. In order to contribute, follow these steps:

1. Run Protobuild.exe --generate <platform>, where <platform> is one of: "Windows", "Linux", or "MacOS". If you are on a non-Windows platform, you will need to add mono before the Protobuild.exe call.

2. Open the generated '.sln' file in your favorite IDE, and develop as necessary.

3. If you have added/removed files, or changed project settings, you will have to run Protobuild.exe --sync to update the project definition files with the changes you made. Again, non-Windows users will need to add mono before the Protobuild.exe call. If you forget to sync before deleting the solution file, your new files will remain on disk, but all file changes to the project will not be saved and will need to be redone.

4. If you ever want to clean up the generated files, run Protobuild.exe --clean

**Running**

In Visual Studio, open "project/solution" and select the NG.GameSim.<platform>.sln file. Then, right-click on the solution file in the solution explorer. Under startup projects select "Multiple startup projects" and set SimManager and Simviewer to "Start." Make sure NGAPI and SimCommon are set to "none." Then, go to debug -> start debugging to run the project. 