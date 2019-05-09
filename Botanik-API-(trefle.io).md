Um auf dem Mars Pflanzen anzubauen, werden die gemessenen Versorgungsdaten an das Forschungszentrum auf der Erde geschickt. Dort werden Anfragen an trefle.io geschickt, um diese mit den empfangenen Messdaten vom Mars zu vergleichen, um eine entsprechende Antwort zu formulieren und als Event zu publizieren.


### Die Temperatur in dem Raum für Kartoffeln ist in Ordnung
```json
{
   "versorgungsmittel": "temperatur",
   "raum": "kartoffel", "temperatur":-6,
   "effekt": "everything ok"
}
```

### Die Temperatur in dem Raum für Kartoffeln muss um einen bestimmten Wert verändert werden
```json
{
   "versorgungsmittel": "temperatur",
   "raum": "kartoffel", "temperatur":-6,
   "effekt": "change",
   "wert": 25
}
```

treflie.io ist eine API, die offene Daten über alle Pflanzen der Erde bereitstellt. Dadurch können wir beispielsweise auf die notwendige Mindesttemperatur einer Pflanze zugreifen.