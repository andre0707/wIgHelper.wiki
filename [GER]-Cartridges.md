# Cartridges

wIgHelper erlaubt die analyse von *Cartridge* (.gwc) Dateien. Eine *Cartridge* ist die Spielbare Datei für einen Wherigo. Diese enthält alles, was während dem Spiel angezeigt wird. Bilder, Töne, Texte, Koordinaten etc.

Durch die Cartridge-Analyse werden alle Inhalte aus der Datei ausgelesen und rekonstruiert, so dass diese angeschaut werden können, ohne den Wherigo zu spielen.



## Listenansicht

Hier werden alle *Cartridges* aufgelistet, die mit wIgHelper importiert wurden. Dies kann entweder aus Dritt-Apps heraus über das *Teilen-Menü* erfolgen, oder durch den Import aus wIgHelper heraus über das Ordner-Symbol am oberen rechten Rand.

<img src="https://github.com/andre0707/wIgHelper/blob/main/Wiki/img/cartridges01.png" width="400" alt="Listensicht">

Neben dem Dateinamen der *Cartridge* wird auch die Dateigröße und das Datum der Analyse mit aufgelistet. 
Durch eine Wischgeste auf einem Eintrag von rechts nach links, kann dieser gelöscht werden.

Durch einen Klick auf einen Listeneintrag wird die Detailansicht geöffnet.



## Detailansicht

Hier werden alle Details zu der ausgewählten *Cartridge* angezeigt. Ist diese noch nicht analysiert, wird darauf hingewiesen:

<img src="https://github.com/andre0707/wIgHelper/blob/main/Wiki/img/cartridges02.png" width="400" alt="Detailansicht nicht analysiert">

Die Analyse kann dann über das Schraubenschlüsselsymbol am oberen rechten Bildschirmrand gestartet werden.
Während des Analysevorgangs wird auf den aktuellen Stand hingewiesen:

<img src="https://github.com/andre0707/wIgHelper/blob/main/Wiki/img/cartridges03.png" width="400" alt="Analyse läuft">

Wurde die Analyse fehlerfrei abgeschlossen, stehen alle Informationen bereit:

<img src="https://github.com/andre0707/wIgHelper/blob/main/Wiki/img/cartridges04.png" width="400" alt="Detailansicht analysiert">



### Cartridge Informationen

Im oberen Bereich werden diverse allgemeine Informationen angezeigt.



### Analyseergebnisse

Bei den Analyseergebnissen wird in vier Kategorien unterteilt. Medien-Dateien, Eingaben, Zonen und Texte.

<img src="https://github.com/andre0707/wIgHelper/blob/main/Wiki/img/cartridges05.png" width="400" alt="Analyseergebnisse">



#### Medien-Dateien

Hier werden alle Bilder, Töne etc. angezeigt, die in der *Cartridge* benutzt werden.



#### Eingaben

Eingaben sind Nutzerinteraktionen während des Spiels. Der Nutzer muss z.B. eine Frage beantworten. Neben der Frage selbst, wird auch der Quellcode angezeigt, in dessen Kontext die Frage auftaucht. Dieser enthält auch die Lösungsinformationen auf die Frage. Manchmal sind die Antworten verschlüsselt und es wird nur ein sogenannter Hash-Wert angezeigt. Wie dann eine passende Antwort gefunden werden kann, wird weiter unten behandelt.

<img src="https://github.com/andre0707/wIgHelper/blob/main/Wiki/img/cartridges06.png" width="400" alt="Eingaben">



#### Zonen

Zonen sind Orte, die in der *Cartridge* vorkommen und die der Nutzer besuchen muss, um z.B. Ereignisse auszulösen.
Manchmal sind Zonen nicht fest definiert, sondern ergeben sich erst aus dem Startort. In diesem Fall können sie hier nicht angezeigt werden. Hier werden nur fest vorgegebene Zonen aufgelistet. Das Finale eines Geocaches ist auch nicht immer als eigene Zone angelegt oder heißt *Finale*. Manchmal muss es aus Werten berechnet werden, oder die Finalkoordinaten werden nur als Text oder als Bild angezeigt.

Neben einer Karte, auf der alle ermittelten Zonen eingezeichnet sind, werden sie auch mit Namen und Koordinaten aufgelistet. Die Koordinaten können auch direkt in die Zwischenablage kopiert werden.

<img src="https://github.com/andre0707/wIgHelper/blob/main/Wiki/img/cartridges07.png" width="400" alt="Zonen">



#### Texte

Die letzte Kategorie umfasst alle Texte, die in der *Cartridge* benutzt werden. Die Liste aller Texte ist durchsuchbar und einzelne Texte können in die Zwischenablage kopiert werden.

<img src="https://github.com/andre0707/wIgHelper/blob/main/Wiki/img/cartridges08.png" width="400" alt="Texte">



### Cartridge Quellcode

Der Quellcode enthält den vollständigen Aufbau der *Cartridge*. Hier ist sämtliche Logik des Spiels und auch sonst alles weitere enthalten. Die verwendete Sprache ist *Lua*.
Um den Quellcode zu schützen, werden bei manchen *Cartridges* alle Variablen und Texte verschlüsselt. Diese können optional entschlüsselt werden, um den Quellcode lesbarer zu machen. Verschlüsselte Variablen werden dabei durch ihren Namen dargestellt. 
Generell wird Text in grün, Zahlen in violett, Booleans in rot und alles weitere in weiß dargestellt, um die Lesbarkeit zu erhöhen.

<img src="https://github.com/andre0707/wIgHelper/blob/main/Wiki/img/cartridges09.png" width="400" alt="Quellcode">



### Hash-Rechner

Wie bereits im Kapitel *Eingaben* erwähnt, werden manchmal Antworten nur als Hash dargestellt. Ist dies der Fall, ist auch die eigentliche Antwort gar nicht mehr so relevant, sondern jede Zeichenfolge, die den passenden Hash liefert, wird dann als Eingabe akzeptiert.
Mit Hilfe des Hash-Rechners kann eine gültige Antwort *berechnet* werden. Dabei werden alle Kombinationen ausprobiert, bis eine passende Kombination gefunden wurde, die den benötigten Hash liefert.

Der Hash-Rechner kann auch direkt aus der Übersicht der *Eingaben* über das Raute-Symbol oben rechts geöffnet werden.


Im folgenden Beispiel wird eine Antwort mit dem Hash 3456 benötigt. Im Hash-Rechner wurde eingestellt, dass nur Zahlen benutzt werden sollen, die Antwort maximal 5 Zeichen lang sein soll und maximal 10 passende Antworten ausgegeben werden sollen.
Wird dann der Hash berechnet, ergeben sich zwei Ergebnisse, die akzeptiert werden würden:

<img src="https://github.com/andre0707/wIgHelper/blob/main/Wiki/img/cartridges10.png" width="400" alt="Hash-Rechner">


Der Hash-Rechner hat die Option die Standardwerte zur Hash-Berechnung zu ändern, falls dies mal eine *Cartridge* nötig machen sollte. Bisher ist keine *Cartridge* bekannt, bei der dies der Fall ist.