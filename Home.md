# ShadowsOfDoubt Case Editor

Allows for new Shadows Of Doubt content to be created by loading JSON files at runtime. The tool can be found [on my website (Chrome only)](https://www.piepieonline.com/ShadowsOfDoubt-CaseEditor/).

## Creating a new case from scratch

1. Create your new mod folder under your BepInEx install directory.
1. Open the tool in Chrome, and click 'Load'. Open the folder selected above.
1. Click 'New MurderMO', enter a name, and let the files be created.
1. Once the murdermanifest file has opened, open the linked file (The MurderMO) with the same name as you have just created

## Editing case details

* Fields can be changed by clicking on the value and either typing a new value, or selecting from the dropdown list
  * For fields that are dropdowns, new custom presets can be selected by choosing the 'Custom...' option
* Arrays can be added to by right clicking the array label (For example, 'victimTraitModifiers')
* Arrays can have elements removed by right clicking the element index you wish to remove
* New files (InteractablePresets etc) can be created by right clicking the 'fileOrder' array in the murdermanifest
* Some fields have hover text describing what they do in game, these fields are underlined ([Descriptions can also be found here](../ScriptableObject-field-descriptions))

## Uploading new cases to the Thunderstore for distribution

Sets of new cases can be uploaded to the thunderstore without needing any code by using the standard Thunderstore layout (https://thunderstore.io/package/create/docs/) plus the following content:
```
ExampleMurderMod.zip
| manifest.json
| icon.png
| README.md
| CHANGELOG.md
| plugins |
| plugins | ExampleMurder |
| plugins | ExampleMurder | murdermanifest.sodso.json
| plugins | ExampleMurder | examplemurder.sodso.json
```