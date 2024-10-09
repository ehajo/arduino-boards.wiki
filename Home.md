# Arduino-Boardmanager

Mit dem Boardmanger von Arduino, können sehr einfach weitere Boards hinzugefügt werden.

Um die Platinen von eHaJo zu verwenden, kann man folgende einfache Schritte durchführen:

# Angabe der Boardverwalter-URL

Damit Arduino weiß, wo sich die entsprechenden Dateien für die eHaJo-Boards befinden, muss die URL zu einer JSON-Datei angegeben werden.

Zuerst muss der Voreinstellungen-Dialog geöffnet werden: Datei -> Voreinstellungen.

![Boardverwaltung](https://github.com/ehajo/arduino-boards/blob/cb70680dd7226df3648f5c51ca6c80e297c3907b/Bilder/boardverwaltung-datei.png)

Dort gibt man bei **Zusätzliche Boardverwalter-URLs:** folgendes ein:

  https://raw.githubusercontent.com/ehajo/arduino-boards/master/package_ehajo_index.json

![Boardverwalter-URL](https://github.com/ehajo/arduino-boards/blob/cb70680dd7226df3648f5c51ca6c80e297c3907b/Bilder/boardverwaltung-url.png)

Sollte in der Zeile bereits etwas stehen, kann man mit den drei Punkten ganz rechts ein Fenster öffnen und die URL in eine neue Zeile schreiben. Mehrere URLs werden durch Kommas getrennt.


# Installieren der Boards

Jetzt findet Arduino im Boardverwalter die eHaJo-Boards:

Werkzeuge -> Board -> Boardverwalter

Oben in der Suchleiste kann man nun "eHaJo" eingeben, damit die Auswahl eingeschränkt wird:

![Boardverwalter Übersicht](https://github.com/ehajo/arduino-boards/blob/cb70680dd7226df3648f5c51ca6c80e297c3907b/Bilder/arduino-boardverwalter.png)

Durch einen klick auf "Installieren" werden die Boards und Tools heruntergeladen und installiert.

# Verwendung

Nun werden unter Werkzeuge->Board die entsprechenden Boards von eHaJo angezeigt:

![Boardasuwahl](https://github.com/ehajo/arduino-boards/blob/cb70680dd7226df3648f5c51ca6c80e297c3907b/Bilder/arduino-boardauswahl.png)

Zu jedem Board gibt es verschiedene Untermenüs (Takt, Prozessor):

## Takt

Je nach Anwendungsfall kann ein externer oder interner Takt verwendet werden.

<note warning>Wenn die Taktfrequenz zu weit nach unten gesetzt wird, kann es sein, dass die Platine nicht mehr programmiert werden kann! Programmiertakt/4 = Controllertakt.</note>

## Prozessor

Die flexibilität der eHaJo-Boards ermöglicht es, verschiedene Prozessoren aufzustecken. Die Grundauwahl wird bei Board getroffen, die Feinjustage wird in diesem Menü vorgenommen.