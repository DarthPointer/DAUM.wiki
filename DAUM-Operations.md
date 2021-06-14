## Name Map `-n`
`-n -a [string]`. Adds a new name definition for `string` in the name map. Example: `-n -a BoolProperty`.
`-n -r [name (string or -i X)] [new string]`. Replaces string in the name definition.

## Import Map `-i`
`-i -a [name 1] [name 2] [import (ObjectName string/-i X)] [name 3]`. Adds import def with `Package = name 1`, `Class = name 2`, specified outer object and `Object Name = name 3`.
`-i -r [import to adjust] [name 1/-s] [name 2/-s] [import/-s] [name 3/s]`. Rewrites "fields" of specified import, skips fields mared with `-s`.

## Export Map `-edef`
`-edef -a [Class(import/export)] [SuperIndex(int)] [Template(i/e)] [Outer(i/e)] [Name(string/index)] [NameAugmentation(int)] [Flags(int)] and 15 more Int32's`. Adds an export definition with specified values. The 15 ints at the end are supposed to be based on an export you want to replicate.

Example:
`-edef -a StatChangeStatusEffectItem 0 Default__StatChangeStatusEffectItem -e Default__STE_Revolver_Neurotoxin_C 0 StatChangeStatusEffectItem 2 41 0 0 0 0 0 0 0 0 1 0 18 1 1 2 1`

Now with outilned parts:
-edef -a `StatChangeStatusEffectItem` `0` `Default__StatChangeStatusEffectItem` `-e Default__STE_Revolver_Neurotoxin_C 0`
`StatChangeStatusEffectItem 2` `41` `0 0 0 0 0 0 0 0 1 0 18 1 1 2 1`

`StatChangeStatusEffectItem` and `Default__StatChangeStatusEffectItem` are on import/export positions. Neither `-e` nor `-i`
flags, so these are imports' `Object Name` strings.

`-e Default__STE_Revolver_Neurotoxin_C 0` is another import/export, this time it is an export. Remember export names must
have augmentation after it!

