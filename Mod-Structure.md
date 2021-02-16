Every mod must follow this structure, only adding the folders of the content it wants to add:

```
BasicMod
├── AssetBundles
│   ├── Linux
│   ├── MacOS
│   └── Windows
├── Characters
│   └── CharacterName
├── Hazard Groups
│   └── ExampleHazardGroup.txt
├── Hazards
│   └── HazardName
├── Items
│   └── ItemName
└── code.dll
```
The mod can also add its own folders for its own data, such as `Generic Stuff` in this example mod.