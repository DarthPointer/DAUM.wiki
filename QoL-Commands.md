`NullConfig`: Creates a NullConfig.json with all the possible fields mentioned. Fill in and rename to Config.json. Can help if you damaged your config.

`File [file name]` (legacy: `-f [file name]`): Switch to edtiting specified files, use with .uasset file name.

`ReloadFiles`: Functionally a shortuct for `-f [current file name]` to reload files and read them with changes made with other tools.

`Revert`: Restores files from the latest backup. Backups are files wiht ".daum" postfix, created after each command that changes files contents. Can only undo the latest change (but not bound to app run since it uses backups stored physically with the main files).

`PreloadPatterns`: Use in the beginning of scripts to increase performance. Has a disadvantage of blocking changes in patterns normally taking effect automaticaly, which is relevant for interactive mode.

`DParse`: Read Name, Import and Export Maps and all the Exports.

`Parse`: Call DRG Parser to parse current files.

`OffSetter` (legacy: `-o`): Execute OffSetter Command. In case you are familiar with OffSetter and for some bad reason you need an OffSetter command and not a "DAUM command" to execute.

`StartRec [file name]`: Record all commands and flush them into specified file upon calling `exit` or `StopRec`. This will generate a ready-to-use script.

`StopRec`: Stop recording and flush.

`ToFile [file name] [command]`: Executes given command with StdOut being redirected to file specified.

`OutRedir [file name]`: Redirects stdout into the specified file. Creates file if needed. Useful to dump outputs of following commands into a file.

`OutRestore`: Resets stdout to the one used from the app start (console window if started w/o stdout redirection).

`Exit`: Close the propgram.