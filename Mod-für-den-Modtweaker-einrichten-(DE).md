## Arbeitsweise des Tweakers

Das Tweaking funktioniert pro ModOp. Dabei wird die gesamte ModOp in eine separate Datei kopiert, die originale mit "Skip" übersprungen und die generierte Datei im Original verlinkt. Alle Änderungen werden nur auf der Kopie ausgeführt, nicht auf dem Original. Der Tweaker funktioniert mit allen XML Dateien, in welchen ModOps verwendet werden - der Modloader tut den Rest.

Alle Werte, die durch den Endnutzer verändert werden, werden lokal gespeichert. 

## Wie Werte frei geben?

im folgenden: Expose = Freigabe zum Edtitieren

1. Erstelle eine ImyaExpose node in der ModOps-Sektion deines XML-Dokumentes.
2. Die ImyaExpose benötigt eine ModOpID um festzulegen, auf welchen ModOps sie angewandt wird. 
3. Füge die ModOpID zu den ModOps hinzu, die durch den Expose beeinflusst werden sollen.
4. Der ImyaExpose benötigt eine einzigartige ExposeID (pro Datei, nicht global), um den Wert korrekt speichern zu können.

> Die ExposeID sollte nicht verändert werden, auch nicht in neuen Versionen der Mod, andernfalls werden die alten Tweaks mit dieser ID verloren gehen.

5. Add a Path to the ImyaExpose to select XML nodes on the ModOp level. The change will be applied to all nodes selected by this Path in every modop linked. 

5. Füge dem ImyaExpose ein Path-Attribut hinzu. Mit diesem werden XML-Nodes beginnend mit der verlinkten ModOp selektiert. Die Änderungen des Users werden auf alle Nodes, die durch diesen Pfad ausgewählt werden angewandt.

Das Ergebnis sollte dann in etwa so aussehen:

```XML
<ModOp GUID="8857100" Type="replace" Path="/Values/Blocking" ModOpID="BaseTiles">
    <Blocking>
         <HasBuildingBaseTiles>1</HasBuildingBaseTiles>
    </Blocking>
</ModOp>
<ImyaExpose Path="self::Blocking/HasBuildingBaseTiles" ModOpID="BaseTiles" ExposeID="HasBaseTiles" />
```
Damit könnte ein Nutzer jetzt HasBuildingBaseTiles durch den Mod Tweaker editieren. 

## Best Practice
Anstatt einer komplexen Selektion via xpath, ist es ratsam, dies in eine separate ModOp fürs Exposing auszulagern. Das minimiert den Code, der vom Tweaker generiert wird, und der Tweaker muss nur das ändern, was geändert werden soll. 

```XML
<ModOp GUID="8857100" Type="replace" Path="/Values/Maintenance/Maintenances/Item[Product='1010017']/Amount" ModOpID="Heater">
    <Amount>90</Amount>
</ModOp>
<ImyaExpose Path="self::Amount" ModOpID="Heater" ExposeID="CreditMaintenance" />
```
> Skips und Includes werden dem Original automatisch hinzugefügt, dazu ist keinerlei eigener Aufwand notwendig. Die Generierung passiert Userseitig, sobald ein Wert geändert wird.