# Meta Sequences
Chairloader mods can include special attributes in XML files. They will be processed by Chairloader when merging.

## Wildcards (expression evaluation)
Modders can add arbitrary Lua expressions into XML attribute and element values. For example, they can reference values in the [mod config](Config-Files), perform math calculations or string concatenation.

Wildcards are expanded before everything else.

Wildcards must be enclosed in `{{` and `}}` tags.

Examples:
```xml
<Element something="{{ 2 + 2 }}" />
<Element something="{{ valueFromConfig }}" />
```

## Conditionals (ch:apply_if)
You can add `ch:apply_if` attribute to any XML element. If that attribute is set and contains a "true" value (e.g. `true`, `yes`, `1`) after wildcard expansion, the element will be merged. If the value is false, the element is ignored (as if it doesn't exist in the mod).

Example (from [Touch-Up](https://www.nexusmods.com/prey2017/mods/102)):
```xml
<ArkHacking>
    <DifficultyLevels ch:apply_if="{{ Hacking_TimeChanges }}">
        <DifficultyLevel minTravelDistance="1.0" maxTravelDistance="1.5" timePerPuzzle="12.0" chainLength="1" pathObstacles="2" pathStunObstacles="2" otherStunObstacles="4" />
        <DifficultyLevel minTravelDistance="1.0" maxTravelDistance="1.5" timePerPuzzle="20.0" chainLength="1" pathObstacles="2" pathStunObstacles="2" otherStunObstacles="4" />
        <DifficultyLevel minTravelDistance="1.0" maxTravelDistance="1.5" timePerPuzzle="25.0" chainLength="2" pathObstacles="2" pathStunObstacles="2" otherStunObstacles="4" />
        <DifficultyLevel minTravelDistance="1.0" maxTravelDistance="1.5" timePerPuzzle="30.0" chainLength="2" pathObstacles="2" pathStunObstacles="2" otherStunObstacles="4" />
    </DifficultyLevels>
</ArkHacking>
```

## Patch Mode (ch:patch_mode)
Patch mode `ch:patch_mode` allows your mod to include only the changed values instead of overwriting the entire XML element.

Example (from [Touch-Up](https://www.nexusmods.com/prey2017/mods/102)):
```xml
<EntityPrototypeLibrary>
    <EntityPrototype
        Name="Player.Morgan Karl Female"
        Id="{CEB1633E-5F0A-4B63-A991-CCD1C61B3E3A}"
        ArchetypeId="10739735956144685618"
        ch:patch_mode="true"
        ch:apply_if="{{ Recycling_Yield_Anomaly_Fixing }}">
        <Properties>
            <RecycleData organic="50" />
        </Properties>
    </EntityPrototype>
</EntityPrototypeLibrary>
```

## Copy Sibling (ch:copy_sibling)
`ch:copy_sibling` allows your mod to create a copy of an existing element (with changes from all other mods) and patch in your custom changes. it implies `ch:patch_mode="true"`.

Example:
```xml
<EntityPrototype
    Name="Mimics.Mimic.TopHat"
    Id="{A6574C2A-284F-4B39-812B-F777ECEAEEAB}"
    ArchetypeId="4932200438019026768"
    ch:copy_sibling="Name=Mimics.Mimic">
    <Properties
        fileModel="Objects/characters/Aliens/Mimic/TopHat/Mimic_top_hat.cdf"/>
</EntityPrototype>
```

## Remove Node (ch:remove)
If `ch:remove` is true, the node would be removed from the XML file when merging.
