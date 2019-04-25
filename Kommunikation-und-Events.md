## Synchronität

Bei einer synchronen Kommunikation ist das Versenden und Empfangen von Nachrichten zeitlich gekoppelt und somit müssen zwei Softwarekomponenten, die in den Datenaustausch miteinander treten wollen, warten bis die jeweilige andere Softwarekomponente die Anfrage bearbeitet hat. Diese Wartezeit nimmt eine gewisse Zeit in Anspruch, in der die Softwarekomponente  für weitere Bearbeitungen blockiert ist. Bezogen auf das Problemszenario, würde eine Softwarekomponente, die Daten vom Mars zur Erde schickt über 20 Minuten warten müssen.

## Asynchronität

Um diese 20 Minuten Wartezeit zu verhindern bedienen wir uns dem Konzept der Asynchronität. Bei der Asynchronität ist das Versenden und Empfangen von Daten zeitlich voneinander entkoppelt. Sollte eine Softwarekomponente vom Mars nun Daten an die Erde schicken, kann diese weiterarbeiten, ohne auf die Ankunft der Daten warten zu müssen.

## Events

Zunächst wollen wir uns von dem Gedanken Request/Response entfernen und den Datenaustausch mithilfe von Events realisieren. Statt einer Request werden sogenannte Events geschickt, die lediglich eine Nachricht enthalten, welche vom Empfänger bearbeitet werden kann. Nach dem Abschicken von Events kann der Sender weiterarbeiten.

## Message Broker

Ein Konzept, um die Asynchronität mit sogenannten Events zu realisieren sind Message Broker. Auf der folgenden Seite erläutern wir, was ein Message Broker ist und für welchen wir uns entschieden haben.