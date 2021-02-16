Every mod must follow this structure, only adding the folders of the content it wants to add:

```
BasicMod
├── AssetBundles
│   ├── Linux
│   │   ├── bundle
│   │   └── bundle.manifest
│   ├── MacOS
│   │   ├── bundle
│   │   └── bundle.manifest
│   └── Windows
│       ├── bundle
│       └── bundle.manifest
├── Characters
│   └── CharacterName
│       ├── Start Sounds
│       │   ├── start_sound_01.wav
│       │   └── start_sound_02.wav
│       ├── Win Sounds
│       │   ├── win_sound_01.wav
│       │   └── win_sound_02.wav
│       ├── character.json
│       ├── circle.png
│       └── cross.png
├── Generic Stuff
│   ├── mariofall.wav
│   ├── spaghet.wav
│   └── spaghetti.wav
├── Hazard Groups
│   ├── ExampleHazardGroup.txt
│   └── HazardGroup1.txt
├── Hazards
│   └── HazardName
│       └── hazard.png
├── Items
│   └── ItemName
│       └── item.png
└── code.dll
```