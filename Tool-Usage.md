# WARNING
ALWAYS OPEN THE .UASSET FILE! Whatever your desired changes are, you only do it feeding the tool a .uasset file, it finds relevant .uexp automatically.

## Backups
File changing commands generate backup files, they are named `Original Name.Extra Extension`. Extra extensions can be different but mostly are `.daum` and `.offset`. Tweaked files are saved with the names of original ones.

## Interactive Mode
Start the daum.exe with one extra parameter being a .uasset file name. Forget about it if you didn't understand that. Drag'n'drop a .uasset into the .exe. It might be helpful to associate daum.exe with .uasset files to double-click uassets without a need in drag'n'drop or bat/command line usage.

Then you enter commands to change the file or perform other actions. You can [config](Installing-the-Tools) the DAUM to re-parse files after each change execution with no exceptions.

## Single Command Mode
Launch the exe with a full DAUM command. The tool will apply it to the specified file and close.

## Script Execution Mode
Launch the tool with `-s [script file]` params to execute the specified file as a script. Scripts use all the same commands as interactive and single mode. You can also d'n'drop a script into ExecuteScript.bat or use a special extension for them and associate the bat with it.

Launches with this mode start without a specified uasset to work with, thus all scripts must start with `-f [file name]` [(see here)](QoL-Commands).