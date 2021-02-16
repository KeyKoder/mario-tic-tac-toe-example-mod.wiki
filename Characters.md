Every new character must have this structure:
```
CharacterName
├── Start Sounds
│   ├── start_sound_01.wav
│   └── start_sound_02.wav
├── Win Sounds
│   ├── win_sound_01.wav
│   └── win_sound_02.wav
├── character.json
├── circle.png
└── cross.png
```
The Characters folder must have a sub-folder `CharacterName`, it doesn't matter how you name it, but it is recommended that you give it your character's name.
Firstly, there is `character.json`, which contains this kind of structure:
```json
{
    "name": "MyCharacter",
    "color": {
        "r": 0,
        "g": 255,
        "b": 0,
        "a": 255
    },
    "grayscaleTextures": true
}
```
The `color` parameter is a standart RGBA value you can get using any colorpicker on the internet.
The `grayscaleTextures` parameter is a boolean (true/false) value, determining if the `circle.png` and `cross.png` will be tinted with the character's color. It is set to `true` by default.

Then there are `circle.png` and `cross.png` which are both optional `.png` images you can use to replace the default cross and circle used by the game.
Both `Start Sounds` and `Win Sounds` are folders containing any number of `.wav` audio files, representing the sounds your character can make in each of these situations.