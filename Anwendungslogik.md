Nachdem die Module ihre Daten aufgezeichnet haben, werden diese über einen Message Broker zur Erde gesendet. Auf der Erde findet die jeweilige Anwendungslogik statt:

## Anwendungslogik Nahrungsmodule

Auf der Erde kommen die Daten über Temperatur und Luftfeuchtigkeit der Nahrung von dem Mars an. Um einen Vergleich zu realisieren wird nun eine API angesprochen, die Eichwerte für die jeweiligen Nahrungsmittel liefert. Die Anwendungslogik besteht darin, dass diese zwei Daten (vom Mars und von der Erde) miteinander verglichen werden und eine Antwort formuliert wird, ob die Temperatur/Luftfeuchtigkeit ok ist, oder um wie viel diese Werte erhöht oder erniedrigt werden sollen. Diese Antwort wird schließlich zum Kontrollzentrum auf dem Mars zurückgeschickt.

## Anwendungslogik Nachrichtenmodul

Das Nachrichtenmodul folgt keiner weiteren Anwendungslogik, sondern dient lediglich zur Kommunikation zwischen Mars und Erde.