temporary page, likely for all eternity. Best of luck, modder!

Copy [the mod template](https://github.com/ari-steas/Detection-Equipment-Mod-Template) into a new mod or repository. Fill it out as you would any other mod - the only things you should not edit are the subfolders of `Data/Scripts/DetectionEquipment`.

Use the example definitions as a guide; I included all of the fields by default but most can be removed (and some may be missing). Look at the base definitions under `Data/Scripts/DetectionEquipment/BaseDefinitions` for detailed information. **REMOVE UNUSED DELEGATES.**

Once your definitions are ready, fill out `Data/Scripts/DetectionEquipment/MasterDefinition.cs` with your definitions. Values are comma-separated as per standard C# array instantiation format.

Note - it's very helpful to use the included `.sln` file, as it will highlight any config errors and show pop-up help text when you hover over fields. Because the definitions are all in C#, you can use mathematical equations and shared values between definitions; proceed with caution, however.



If by some cruel twist of fate you need more access to DetEq than is provided - reach out to [@aristeas.](https://discordapp.com/users/474302106401243171) on Discord for help. Contributions to the mod are more than welcomed.