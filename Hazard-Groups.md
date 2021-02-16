For your hazard to show in the game, you need to create a hazard group.

Hazard Groups are a text file inside your mod's `Hazard Groups` folder, it has a content looking like this:
```
HazardName|HazardName|HazardName
HazardName|HazardName|HazardName
HazardName|HazardName|HazardName
```
Where `HazardName` is the name of a hazard. Currently, the default ones are `Goomba`, `BulletBill`, `Firebar` and `Spiny`.

Also, you can write something like this `HazardName@Angle` where `Angle` can be any number, representing the hazard's rotation when placed in the grid.

You can use this rotation to force bullet bills to be rotated a certain way: `BulletBill@45` or `BulletBill@-70`.