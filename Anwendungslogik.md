Nachdem die Module ihre Daten aufgezeichnet haben, werden diese über einen Message Broker zur Erde gesendet. Auf der Erde findet die jeweilige Anwendungslogik statt:

## Anwendungslogik Versorgung

In der Raumstation auf dem Mars existieren verschiedene Lebenserhaltungsgerätschaften, welche Messdaten, wie bspw. Temperatur, phWert, etc. aufzeichnen und publizieren. Auf der Erde werden diese Daten von einem Forschungs-Zentrum empfangen, das daraufhin eine öffentliche API mit Idealwerten anfragt. Diese beiden Datensätze werden verglichen und eine entsprechende Antwort (Ist die Temperatur für Kartoffeln in Ordnung?) wird formuliert und publiziert. Ein sogenanntes Versorgungs-System subscribed diese Antwort und kann bpsw. die Klimaanlage dementsprechend einstellen.
Auch ein Astronaut kann die Temperatur in einem bestimmten Raum über sein "endgerät" ändern. Hierbei kann der Astronaut Eingaben tätigen, die dann als Event publiziert und von dem Versorgungs-System empfangen werden.
Des weiteren existiert ein Dashboard, das für alle Astronauten sichtbar ist, auf dem Alarme angezeigt werden. Bisher haben wir implementiert, dass bei einem Luftdruckabfall ein Alarm publiziert wird, der dann auf dem Dashboard angezeigt wird.

## Anwendungslogik Forschung

Unsere zweite Anwendungslogik besteht aus einem Mars-Rover, der sich auf dem Mars fortbewegt und Analyseergebnisse von der Mars-Oberfläche publiziert. In einem Forschungs-Zentrum auf der Erde kann dann entschieden werden welche Positionen untersucht werden sollen und diese neuen Koordinaten werden als Event an den Mars-Rover geschickt. Die Analyseergebnisse werden, abhängig davon, ob die erhaltene Position bereits untersucht worden ist, abgespeichert.
_Ursprünglich war es geplant dem Mars Rover zu ermöglichen, sich ohne das notwendige Warten auf die Antwort der Forscher fortzubewegen. Jedoch erschien es uns sinnvoller in diesem Falle eine Art synchrone Kommunikation bestehen zu lassen, da ein Mars Rover auf die Befehle der Forscher hin agieren und nicht eigenständig handeln soll_