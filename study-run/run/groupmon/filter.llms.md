# Filter einrichten

# Einführung

Über die -Schaltfläche können Filter zur Ansicht eingerichtet werden. Es stehen 2 Standardfilter unter dem Punkt: “Sitzungen ausblenden” zur Verfügung:

- ausblenden von ausstehenden Tests
- ausblenden von gesperrten Tests

Es ist möglich mithilfe der -Schaltfläche weitere individuelle Filter einzurichten. Im erweiterten Modus kann auf reguläre Ausdrücke gefiltert werden. Im Standard-Modus kann auf “gleich” und “enthält” gefiltert werden. Wird ein adaptives Testheft verwendet, kann auf die dort hinterlegten State-Elemente und auf die zugehörigen Options-Elemente gefiltert werden.

# Filter-Menü zur Einrichtung eines Filters

Nachfolgend ist das Filter-Menü zu sehen:

![](assets/GM-Filtersetting.png)

Es folgt eine Beschreibung der Felder und Schaltflächen und welche Werte verwendet werden können:

| Attribut | Feld im Menü | Beschreibung                             |     |
|----------|--------------|------------------------------------------|-----|
| `label`  | Filtername   | Anzeigebezeichnung für den Filter        |     |
| `field`  | Feld         | Feld, auf das der Filter angewendet wird |     |
| `type`   | Filtertyp    | Art des Filters                          |     |
| `value`  | Filter\*     | Filterwert                               |     |
| `not`    | nicht        | Negiert den Filter (invertierte Logik)   |     |

## Zulässige Typen

### `field` (Feld)

- `bookletLabel` - Booklet-Bezeichnung
- `personLabel` - Personen-Bezeichnung
- `state` - Status
- `blockLabel` - Block-Bezeichnung
- `groupName` - Gruppenname
- `bookletId` - Booklet-ID
- `unitId` - Unit-ID
- `unitLabel` - Unit-Bezeichnung
- `blockId` - Block-ID
- `testState` - Teststatus
- `mode` - Modus
- `bookletSpecies` - Booklet-Art
- `bookletStates` - Booklet-Status

### `type` (Filtertyp)

- `equal` (gleicht)- Exakte Übereinstimmung
- `substring` (enthält) - Teilstring-Übereinstimmung
- `regex` (matched regulären Ausdruck)- Regulärer Ausdruck

# Filter einrichten in der Testtaker-XML

Eigene Filter und Profile können auch direkt über die **Testtaker-XML** konfiguriert werden. Nachfolgend sind bspw. 2 Profile angelegt. Im ersten Profil ist bereits ein Filter angelegt. Dieser blendet die Spalte: `personLabel`aus, wenn diese gleich dem Wert “test” ist. Es ist auch möglich Schaltflächen auszublenden. Im ersten Profil wird bspw. die Schaltfläche “Pause” ausgeblendet.Die angelegten Profile werden dann mit Hilfe ihrer ID im `<Login>`-Element eingebunden und somit nach der Anmeldung zur Auswahl angeboten.

``` xml

<Profiles>
    <GroupMonitor>
      <Profile
        id="small"
        label="Nicht alles zeigen"
        blockColumn="hide"
        unitColumn="hide"
        view="small"
        groupColumn="hide"
        bookletColumn="hide"
        bookletStatesColumns=""
        filterPending="yes"
        filterLocked="yes"
        hiddenControls="pause"
      >
        <Filter label="Reduced Booklet" field="personLabel" type="equal" value="test" not="false"/>
      </Profile>

      <Profile
        id="all"
        label="Alles zeigen"
        blockColumn="show"
        unitColumn="show"
        view="full"
        groupColumn="show"
        bookletColumn="show"
        bookletStatesColumns="level bonus"
        filterPending="yes"
        filterLocked="no"      
      >
      </Profile>
    </GroupMonitor>
  </Profiles>


 <Group id="sample_group" label="Primary Sample Group">

    <Login mode="run-hot-return" name="test" pw="user123">
      <Booklet codes="xxx yyy">BOOKLET.SAMPLE-1</Booklet>
      <Booklet codes="xxx yyy">BOOKLET.SAMPLE-3</Booklet>
    </Login>

    <Login mode="monitor-group" name="test-group-monitor" pw="user123">
      <Profile id="all" />
      <Profile id="small" />      
    </Login>
  </Group>
```

> **NOTE:**
>
> Da die meisten Attribute optional sind, sind in diesem Beispiel nicht alle möglichen Attribute aufgelistet. Welche Attribute es gibt und welche Werte diese verwenden können, ist der Dokumentation der Testtaker in den [Spezifikationen](https://iqb-specifications.github.io/testcenter-testtaker-xml/) zu entnehmen. Navigieren (klick auf kleine Pfeile) Sie dazu bis in die Ebene “GroupMonitor”.

Zurück nach oben
