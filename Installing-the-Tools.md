## Downloads Checklist
- [.Net5 runtime](https://dotnet.microsoft.com/download/dotnet/5.0), mandatory.
- [DAUM](https://github.com/DarthPointer/DAUM/releases), mandatory.
- [HxD](https://mh-nexus.de/en/hxd/) or any other binary file editor, strongly recommeneded.
- [Visual Studio Code](https://code.visualstudio.com/), strongly recommended if you use DRG Parser or any other tool to read data in `.json`.
- All the other software to start hex modding (proper UE Editor version to un/pak files, at the very least). See the #how-to-make-mods and the main pdf guide there.

## DAUM Config
- Rename ExampleConfig.json of the tool to Config.json.
- Open it (associate VS Code with .json if you are going to use it and it didn't happen automaticaly).
- If you use DRG Parser, you can set `drgParserPath`, an ABSOLUTE path! SLASH SYMBOL MUST BE DOUBLED (`//`). Legacy feature, but still may be useful for auto-reparse
- Set `autoParseAfterSuccess` to true if you want to reparse files with DRG Parser after each interactive mode step that ended without exceptions.
- Set `enablePatternReadingHeuristica` to ture if you want to get some (lots of) structures parsed in more detail with a slight chance of exceptions. DOES NOT affect changing stuff, `-echange` operation NEEDS all relevant patterns to be declared explicitly to work!

## Other Files
- Change first "word" in ExecuteScript.bat to absolute path to daum.exe if you will use it for [script execution mode](Tool-Usage#script-execution-mode).