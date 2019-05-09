![Architektur](https://github.com/hendrikpawlowski/Frameworks-Dienste-Daten-Sterle-Pawlowski/blob/master/Material/Architektur%202.3.png)

Die Architektur unseres Systems lässt sich in 3 Teile unterteilen, welche über eine Publish-Subscribe-Kommunikation miteinander verknüpft werden:

## Versorgung:
Auf dem Mars befinden sich Lebenserhaltungsgeräte (z.B. klimaanlage, hydrofarm etc.), welche permanent Events mit aktuellen Messdaten an die Erde schickt. Diese werden für die Astronauten ebenfalls auf dem "terminal" angezeigt und daher empfangen. Das "versorgungsSystem" steuert die Geräte und kann diese manipulieren, abhängig davon, welche Events dieses von der Erde empfängt. Die Astronauten können über ein Endgerät ebenfalls Änderungen an den Lebenserhaltungsgeräten vornehmen, daher empfängt das "engerät" ebenfalls Events diesbezüglich von der Erde. Das "dashboard" empfängt Fehler und Alarme bezüglich der Situation auf der Raumstation. 

## Forschung:
Auf dem Mars befindet sich ein "marsRover". Dieser befindet sich standardmäßig auf Position (0,0) und wartet auf Koordinatenzuweisungen von der Erde. Sobald der "marsRover" eine Zuweisung empfängt bewegt er sich in Richtung der Position. Sobald er dort angekommen ist wird ein Event mit der aktuellen Position und einer Analyse dieser Position an die Erde geschickt und auf die nächste Positionszuweisung gewartet.

## Erde:
Auf der Erde befindet sich ein "versorgungsZenrumErde", welches die Events über die Versorgung auf der Raumstation erhält und diese mit einer Botanik API namens trefle.io abgleicht. Anschließend wird darauf basierend eine Antwort an die Raumstation geschickt. Weiterhin befindet sich ein "forschungsZentrumErde" auf der Erde, welches die Analyse- und Positionsdaten vom Mars Rover empfängt und eine neue Position als Event an diesen schickt.

Was wir leider aus Zeitgründen aus der Architektur nicht implementieren konnten:
* sauerstoffTank
* phWertRegulierer
* Kommunikation zwischen Mars Rover und Astronauten