Many commands require you to specify objects and values involved. There are few patterns which are always followed the same way for all the commands if they allow different ways to say the same thing.

## Name
There are two ways you can specify which name to use from Name Map. These are via name string (just print the string) and index (-i X, X is the number). Most cases of names have extra integer NEEDED to be specified, called "Name Augmentation" or "aug" in the DAUM "documentation". That is just an integer.

## Import
Either string of its ObjectName ([string] [aug integer]), or `-i X`. Keep in mind that indices of imports are negative, start with -1 and decrement along the Import Map.

## Export
Either string of ObjectName WITH AUG, AUG CAN NOT BE OMITTED, or `-i X`. Export indices start with 1 and increment along the Export Map. So it is either `string X` or `-i X`.

## Object(Index), Import/Export
Works for import by default, start with `-e` to specify export via ObjectName string. `-e` is not needed if specifying via index as indices of exports and imports do not collide.

## Value Formats
Most "primitive types" are parsed with C# `type.Parse(string)`, which means they use conventional formats with your regional specifics probably taken into account. Like floats using commas as separator in Russia and throwing if you use a dot, I HATE THIS THING.

## Quotes and Escape Sequences
Everything given in commands between `"` quotes is treated as a single argument, with the quotes stripped of. `""` stands for empty string argument. Use esc-char `\` to "cover" quotes if you need them to be a part of an argument `\"`. If you need the backslash `\` to be a part of an argument, double it `\\`. 