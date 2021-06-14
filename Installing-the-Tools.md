## Downloads Checklist
- [.Net5 runtime](https://dotnet.microsoft.com/download/dotnet/5.0), mandatory.
- [DAUM](https://github.com/DarthPointer/DAUM/releases), mandatory.
- [OffSetter](https://github.com/DarthPointer/OffSetter/releases), mandatory.
- DRG Parser, strongly recommended. It actually is an obsolete verstion of UnrealUAssetConverter plugin with libs but I didn't find any other plug'n'play replacement. Take it from a zipfile in #how-to-make-mods of the DRG Modding [discord](https://discord.gg/p4UGSnU).
- [HxD](https://mh-nexus.de/en/hxd/) or any other binary file editor, strongly recommeneded.
- [Visual Studio Code](https://code.visualstudio.com/), strongly recommended.
- All the other software to start hex modding (proper UE Editor version to un/pak files, at the very least). See the #how-to-make-mods and the main pdf guide there.

## DAUM Config
- Rename ExampleConfig.json of the tool to Config.json.
- Open it (associate VS Code with .json if you are going to use it and it didn't happen automaticaly).
- Set relevant `offsetterPath` and `drgParserPath`, they MUST be absoulte paths! SLAHS SYMBOL MUST BE DOUBLED (`//`).
- Set `autoParseAfterSuccess` to true if you want to reparse files after each interactive mode step that ended without exceptions.
- Set `enablePatternReadingHeuristica` to ture if you want to get some (lots of) structures parsed in more detail with a slight change of exceptions. DOES NOT affect changing stuff, `-echange` operation NEEDS all relevant patterns to be declared explicitly to work!

## Other Files
- Change first "word" in ExecuteScript.bat to absolute path to daum.exe if you will use it for [script execution mode](Tool-Usage#script-execution-mode).