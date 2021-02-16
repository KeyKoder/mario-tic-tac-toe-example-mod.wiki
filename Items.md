Items are harder to add since you need to know C# and having a bit of Unity coding experience is recommended.

## Adding the item
Inside of the Items folder in your mod, create a new folder with the name of your item.
Inside, add an image named `item.png`, that is the image of your item.

## Coding the Item Behaviour
### Requirements
* [Visual Studio 2019](https://visualstudio.microsoft.com/vs/)
* A copy of the game

First, create a new Class Library in Visual Studio 2019 and set the Framework to `.NET Framework 4.5.2`, or if you have already create one for your mod, then skip these steps and go directly to the code below.

Once it's created, add a reference to all of the game's assemblies, located at `[GAME EXECUTABLE PATH]/If Tic-Tac-Toe had Super Mario Physics_Data/Managed`.

Then create a new class, named the same as the folder you previously created.
A basic item looks something like this:
```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using UnityEngine;

public class BasicItem : Item {

    public void Start() {}
    public override void Use(int tile) {}
}
```
Item scripts have a variable named `needsEmptySpace`, which controls if the tile your item is being placed on has to be empty.
Then you can do anything you want inside the `Use` method.