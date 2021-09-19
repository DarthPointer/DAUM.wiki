## Name Map `Name`
`Name -a [string]`. Adds a new name definition for `string` in the name map. Example: `Name -a BoolProperty`.

`Name -r [name (string or -i X)] [new string]`. Replaces string in the name definition.

## Import Map `Import`
`Import -a [name 1] [name 2] [import (ObjectName string/-i X)] [name 3] [name aug (Int32)]`. Adds import def with `Package = name 1`, `Class = name 2`, specified outer object and `Object Name = name 3 : name aug`.

`Import -r [import to adjust] [name 1/-s] [name 2/-s] [import/-s] [name 3/-s] [name aug/-s]`. Rewrites "fields" of specified import, skips fields mared with `-s`.

## Export Map `ExportDef`
`ExportDef -a [Class(import/export)] [SuperIndex(int)] [Template(i/e)] [Outer(i/e)] [Name(string/index)] [NameAugmentation(int)] [Flags(int)] and 15 more Int32's`. Adds an export definition with specified values. The 15 ints at the end are supposed to be based on an export you want to replicate.

Example:
`ExportDef -a StatChangeStatusEffectItem 0 0 Default__StatChangeStatusEffectItem 0 -e Default__STE_Revolver_Neurotoxin_C 0 StatChangeStatusEffectItem 2 41 0 0 0 0 0 0 0 0 1 0 18 1 1 2 1`

Now with outilned parts:
ExportDef -a `StatChangeStatusEffectItem 0` `0` `Default__StatChangeStatusEffectItem 0` `-e Default__STE_Revolver_Neurotoxin_C 0`
`StatChangeStatusEffectItem 2` `41` `0 0 0 0 0 0 0 0 1 0 18 1 1 2 1`

`StatChangeStatusEffectItem 0` and `Default__StatChangeStatusEffectItem 0` are on import/export positions. Neither `-e` nor `-i`
flags, so these are imports' `[Object Name]` strings with name "augmentations".

`-e Default__STE_Revolver_Neurotoxin_C 0` is another import/export, this time it is an export.

## Export Change `ExportChange`
`ExportChange -r [export] "[path]" "[new value]" [extra params]`. Rewrites value with the specified new one.

`ExportChange -a [export] "[path]" "[generation params]" [extra params]`. Adds a new property or array element with null values.

`ExportChange -d [export] "[path]" "" [extra params]`. Deletes property/array element specified in the files. Needs an argument at the end although it disregards its contents so empty argument `""` will do.

Quotes show which parameters MUST be printed as a sinlge argument, thus put into quotes in case they contain spaces between elements.

Export is either `[Object Name String] [aug]` or `-i X`.
Path determines inside which property or array the change or extension should be performed. Path is a set of '/'-separated names and indices, corelates with relevant pattern contents.

### Path elements:
If you need to get inside a property with name X, then use its name.
If you need to change primitive type value, use `TypeValuePattern/X`, where X is the "index" of relevant type entry for current "context".
If you need to get into array, use `Array/X`, X is the "index" of relevant array entry. X is 0 in most cases which are plain ArrayProperty.
Use index to specify array element. `Array/0/0` means 1st element of 1st array (see above).

Examples:

`MaxAmmo/Int32/0`
`VectorForNoReason/Float32/1` - 2nd component of the vector (vector is Float32^3).
`UpgradeTiers/Array/0/3/Upgrades/Array/0/1` - is an upgrade at T4B.

### New Value
New value is a string to be parsed to get target value. For numeric types these are conventional formats, Name Map names are `string` or `-i X`, Object Indices are `[name string] [name aug]` for import searched by name, `-e [name string] [name aug]` for export by name, `-i X` to determine the index directly, including null reference `-i 0`. QUOTE THE NEW VALUE IF IT CONTAINS SPACES!

### Generation Params
These are normally a list of types inside the quotes `"` needed for new property creation.

If you create a new property, they are property name and property type. Each is either name string or `-i [index]`. Example: `"IsPercentage BoolProperty"`.
If the property is an ArrayProperty or a Structure Property, you also have to provide type argument. `"ArrayOfIntsPropertyName ArrayProperty IntProperty"`
If it is an array of structs, then you have 4 names to specify. `"UpgradeTiers ArrayProperty StrcutProperty UpgradeTier"`.

### SPECIAL CASE: TextProperty
If you need to change something inside it, use path `.../TextProperty/IndexOfTextProp/OffSetFromBodyStart/Type/0`.
Example: `.../TextProperty/0/47/SPNTS/0` will rewrite data in the body of the property at offset of 47 as a Size-Prefixed Null-Terminated String.
If you need to add a text property, provide its body as raw bytes string as an extra [generation param](#generation-params). Format is bytes in hexadecimal, all space-separated. It is the way you get them to clipboard from HxD. `"Text TextProperty \"paste bytes here\""`.

## Parsing
`ExportRead [export ([name string] [name aug]/-i [export index])]` - spams everything DAUM could read into stdout.

`ReadNames`, `ReadImports`, `ReadExports` - get the data from .uasset name, import and export map into stdout.

`DParse` - read names, imports, export defs and all exports for current file by default. You can specify a different file or folder to parse files, including subfolders.

## Type Designations
When specifying a type in generation params for a new property, use the names the UE uses in uassets. Paths use a different "dictionary". Here is the list of available value contexts with input forman specifications.
* `Bool` - True/False case insensetive
* `Float32`
* `[U]IntXX`, `Int32` - in particular for the case of `IntProperty`
* `GUID` 32 hexadecimal numbers string OR 01234567-0123-0123-0123-0123456789AB;
* `Name` - `(<Name String> | -i <Name Index>) <Augmentation Number (int32)>`
* `ObjectIndex` - `[-e] (<Object Name String> <Augmentation Number> | -i <Object Index>)` - `-e` stands for "export", use it to search for export by-name, by-index input (with `-i`) disregards `-e` being used or not
* `SPNTS` - string.
* A special name `Array` to enter repeated contexts.

You can try reading files in XXXPatterns folders to better understand the composition of some of the property types.