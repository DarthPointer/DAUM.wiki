`nullConfig`: Creates a NullConfig.json with all the possible fields mentioned. Fill in and rename to Config.json. Can help if you damaged your config.

`-f [file name]`: Switch to edtiting specified files, use with .uasset file name.

`PreloadPatterns`: Use in the beginning of scripts to increase performance. Has a disadvantage of blocking changes in patterns taking effect automaticaly, which is relevant for interactive mode.

`parse`: Call DRG Parser to parse current files.

`-o`: Pass the further command to OffSetter. Useful to avoid switching between windows and reloading DAUM if you need to call the OffSetter in the process of using DAUM.

`StartRec [file name]`: Record all commands and flush them into specified file upon exiting or calling `StopRec`. This will generate a ready-to-use script.

`StopRec`: Stop recording and flush.

`exit`: Close the propgram.