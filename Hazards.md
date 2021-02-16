Hazards are harder to add since you need to know C# and having a bit of Unity coding experience is recommended.

## Adding the hazard
Inside of the Hazards folder in your mod, create a new folder with the name of your hazard.
Inside, add an image named `hazard.png`, that is the image of your hazard.

## Coding the Hazard Behaviour
### Requirements
* [Visual Studio 2019](https://visualstudio.microsoft.com/vs/)
* A copy of the game

First, create a new Class Library in Visual Studio 2019 and set the Framework to `.NET Framework 4.5.2`, or if you have already create one for your mod, then skip these steps and read along the bottom of the page.

Once it's created, add a reference to all of the game's assemblies, located at `[GAME EXECUTABLE PATH]/If Tic-Tac-Toe had Super Mario Physics_Data/Managed`.

Then create a new class, named the same as the folder you previously created.

There is no basic template for a hazard, but I'll be updating this example mod to include several examples of what can be done.