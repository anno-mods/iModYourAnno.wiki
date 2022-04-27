## How the Mod Tweaker works

The tweaking works on a per-ModOp level. The Tweaker copies the entire ModOp to a seperate file, skips the original ModOp and includes the new file in the end of your og file. Changes are only done to the copy, not to the original. This means you can use the Tweaker for all XML files at the moment, presuming you are using ModOps in it. The modloader does the rest for us. 

Values you edited are stored locally. 

## How to expose a value?

1. Create an ImyaExpose node in the ModOps section of your document
2. The ImyaExpose needs a ModOpID to specify which ModOps it will be used on. 
3. Add that ID to the ModOps the ImyaExpose should be applied to.
4. The ImyaExpose needs a unique ExposeID to identify the value for saving.
> Do not change the ExposeID when distributing an update to your mod, or all tweaks users make will be lost on their side.
5. Add a Path to the ImyaExpose to select XML nodes on the ModOp level. The change will be applied to all nodes selected by this Path in every modop linked. 

The result might look something like this for you:

```XML
<ModOp GUID="8857100" Type="replace" Path="/Values/Blocking" ModOpID="BaseTiles">
    <Blocking>
         <HasBuildingBaseTiles>1</HasBuildingBaseTiles>
    </Blocking>
</ModOp>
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
