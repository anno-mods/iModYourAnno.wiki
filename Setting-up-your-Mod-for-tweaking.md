# How the Mod Tweaker works

The tweaking works on a per-ModOp level. The Tweaker
- creates a new file `<filename>.imyatweak.include.xml`
- copies the entire ModOp to a seperate file
- modifies the value of the copy with an expose instruction
- skips the original ModOp in the original file
- includes the new file in the end of your original file

> Because changes are only done to the copy, not to the original, this means you can use the Tweaker for all XML files at the moment, presuming you are using ModOps in it. The modloader does the rest for us. 

Values you edited are stored locally in `.imya/tweaks` in your game folder. 

# How to expose a value?

### Set up your ModOp for tweaking
Simply add a  ModOpID Attribute to your modop, like this:

```XML
<ModOp GUID="8857100" Type="replace" Path="/Values/Blocking" ModOpID="BaseTiles">
    <Blocking>
         <HasBuildingBaseTiles>1</HasBuildingBaseTiles>
    </Blocking>
</ModOp>
```

## Create a simple expose instruction

1. Create an `ImyaExpose` node in your document, like you would create a ModOp.
2. Give your ImyaExpose node a **unique (!!)** ID, in the Attribute `ExposeID`. This ID will be used for saving the value.
> Do not change the ExposeID when distributing an update to your mod, or all tweaks users make will be lost on their side.

3. Link your ImyaExpose to the Modop, by specifying the `ModOpID` this Expose should apply to.
> One expose can link to multiple modops, just as multiple exposes can target the same ModOpID. 
 
4. Add a Path to the ImyaExpose to select XML nodes on the ModOp level, just as you would write a path for a ModOp using xPath. 
> The value change done by the user will be applied to all nodes selected by this Path.

The resulting expose instruction might look something like this for you:

```XML
<ImyaExpose Path="self::Blocking/HasBuildingBaseTiles" ModOpID="BaseTiles" ExposeID="HasBaseTiles" />
```

This will enable a user to edit the HasBuildingBaseTiles node through the Mod Tweaker.

## Best Practice
Instead of selecting a value with a complex path, make a seperate ModOp that you use for exposing. This will minimize the amount of code overwritten by the Tweaker and only change what you need to change.

```XML
<ModOp GUID="8857100" Type="replace" Path="/Values/Maintenance/Maintenances/Item[Product='1010017']/Amount" ModOpID="Heater">
    <Amount>90</Amount>
</ModOp>
<ImyaExpose Path="self::Amount" ModOpID="Heater" ExposeID="CreditMaintenance" />
```

> Skips and Includes are Automatically added to your file. You do not need to do anything regarding this. This is only done once there are actual tweaks being generated.

## Advanced Expose Instructions

