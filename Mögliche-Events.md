### Temperatur in dem Raum für Kartoffeln

```json
{
   "versorgungsmittel": "temperatur",
   "raum": "kartoffel",
   "temperatur": -6.78,
   "effekt": "everything ok"
}
```

_geschickt von der Klimaanlage_

***

### Temperatur in dem Raum für Kartoffeln soll erhöht werden

```json
{   
   "versorgungsmittel": "temperatur",
   "raum": "kartoffel",
   "temperatur": -6.78,
   "effekt": "change",
   "wert": "20"
}
```
_geschickt von dem forschungsZentrum auf der Erde_

***

### Wassermenge in der Hydrofarm

```json
{
   "versorgungsmittel": "wasser",
   "menge": 3560
}
```

_geschickt von der Hydrofarm_

***

### Der Luftdruck im Aufenthaltsraum

```json
{
   "versorgungsmittel": "luftdruck",
   "raum": "aufenthaltsraum",
   "luftdruck": 1013
}
```

_geschickt von dem luftdruckRegler_

***

### Alarmmeldung: Luftdruckabfall im Schlafzimmer

```json
{
   "versorgungsmittel": "luftdruck",
   "raum": "schlafzimmer",
   "evakuierung": true
}
```

_geschickt von dem versorgungsSystem_