

Diese Seite zeigt, wie man ein Fotoalbum anlegt. Das Beispiel ist anhand einer lokalen test-Installation durchgeführt, auf der wirklichen Webseite gibt es wesentlich mehr Einträge. Das Beispiel arbeitet innerhalb der Seiten der SK Dinschede, aber das ist überall dasselbe.

# Neues Fotoalbum erstellen

## Zum Fotoalben-Ordner navigieren

Es gibt mehrere Möglichkeiten der Navigation (siehe [[Navigation|Navigation]]). Eine Möglichkeit ist hier gezeigt: 

[[https://github.com/patta42/scms2/blob/master/docs/imgs/fotoalbum_anlegen/01.png]]

In der linken Seite im Menü über "Seiten", dann "Fotoalben" klicken, dann erscheint eine Übersicht der Ordner, in die die Fotoalben unterteilt sind.


[[https://github.com/patta42/scms2/blob/master/docs/imgs/fotoalbum_anlegen/02.png]]
 Um ein neues Fotoalbum unter dem Ordner 2018 anzulegen, kann man bspw. den Button **Unterseite hinzufügen** unterhalb der **2018** benutzen. Dieser (und seine Nachbar-Buttons) erscheinen erst beim Überfahren der Region mit der Maus. Ist der entsprechende Ordner, wie in diesem Fall, noch leer, erscheint auch rechts ein Plus-Symbol, das ebenfalls benutzt werden kann. Der im Bild rot markierte Button **Unterseite hinzufügen** bezieht sich auf den Ordner "Fotoalben" und kann genutzt werden, um einen Ordner in der gleichen Ebene wie den bisherigen Ordner **2018** zu erstellen.

Es erscheint als nächstes eine Auswahlseite, welcheArt von Seite erstellt werden soll. 
[[https://github.com/patta42/scms2/blob/master/docs/imgs/fotoalbum_anlegen/03.png]]

Für ein Fotoalbum wählt man natürlich **`+ Fotoalbum`**, für eine Sammlung von Fotoalben, wie bspw. für Schützenfest, **`+ Sammlung von Fotoalben`**. Nach einen Klick auf **`+ Fotoalbum`** (markiert im Bild) erscheint die Eingabemaske für Fotoalben:
[[https://github.com/patta42/scms2/blob/master/docs/imgs/fotoalbum_anlegen/04.png]]

Die fünf Eingabefelder habe ich mit großen Zahlen 1–5 markiert:
1. **Titel**  
Hier wird der Titel des Fotoalbums eingetragen. Nehmen wir einmal an, wir möchten hier Bilder vom letzten Karnevalsfest einfügen.
2. **Schlagworte**  
Hier können Schlagworte für das Bilderalbum vergeben werden. Aufgrund der Ordnerstruktur sind Schlagworte, die die Jahreszahlen beinhalten, nicht länger notwendig. Möchte man aber die Möglichkeit haben, bspw. alle Bilder aller Karnevalsveranstaltungen anzusehen, sollte man das Schlagwort *Karneval* hinzufügen 
3. **Einleitung**  
Hier kann man einen kurzen Satz angeben, in dem man bspw. den Fotografen erwähnt oder das Datum der Veranstaltung. Kann aber auch problemlos leer gelassen werden.
4. **Bilder**  
Durch klicken auf im Bild das gelb umrahmte Plus-Symbol können hier die Bilder hinzugefügt werden. Das folgt im Detail nach dem nächsten Punkt.
5. **Angezeigtes Datum der Veröffentlichung**  
Dieses Feld kann im Regelfall leer gelassen werden und ist nur notwendig, wenn man ein Fotoalbum zurück datieren möchte.

## Hinzufügen der Bilder

Durch einen Klick auf das Plus-Symbol neben **Bilder** (siehe obiges Bild) wird ein Unterfenster geöffnet, in dem man die Bilder aussuchen kann, die in dem Fotoalbum erscheinen sollen. Wichtig hier: Aus technischen Gründen geht das nur, wenn bereits ein **Titel** für das Fotoalbum eingefügt wurde.

[[https://github.com/patta42/scms2/blob/master/docs/imgs/fotoalbum_anlegen/05.png]]

Üblicherweise sind die noch gar nicht hochgeladen. Daher klickt man auf **Hochladen** und erhält folgende Maske:

[[https://github.com/patta42/scms2/blob/master/docs/imgs/fotoalbum_anlegen/06.png]]

Man kann dann entweder Bilder durch einfaches Ziehen in den grau-umrandeten Bereich hinzufügen, oder man wählt sie über den üblichen Dialog von seinem Computer aus, indem man auf **`Oder wählen sie es von Ihrem Computer aus`** klickt. Es ist nicht notwendig, einen Zielordner auszusuchen oder ähnliches, das macht das System automatisch.

**Wichtig:** Es wird unterstützt, hier gleichzeitig mehrere Bilder hinzuzufügen. Man kann also einfach alle Bilder auf einmal hinzufügen. Je nach verwendetem Browser kann auch einfach der übergeordnete Ordner hinzugefügt werden. 

[[https://github.com/patta42/scms2/blob/master/docs/imgs/fotoalbum_anlegen/07.png]]

Das Bild zeigt, wie ich 256 Bilder (vom Dinscheder Karneval 2017, der Karneval 2018 hat zum Zeitpunkt des Schreibens noch nicht stattgefunden) hochlade. Es ist für jedes Bild eine kleine Vorschau zu sehen. Generell kann auch jedes Bild mit einem individuellen Titel versehen werden (das ist für einige Bilder auch sinnvoll), aber für so viele Bilder wie hier macht das keinen Sinn und der Standardtitel kann beibehalten werden.

Wenn die Prozentanzeige 100% anzeigt (und im Anschluss verschwindet) sind alle Bilder hochgeladen. Durch Klick auf **`+ ADD SELECTED AND UPLOADED IMAGES`** (den Text muss ich noch übersetzen) werden die hochgeladenen Bilder dem Fotoalbum hinzugefügt.

Das Fenster sieht nun wie folgt aus:

[[https://github.com/patta42/scms2/blob/master/docs/imgs/fotoalbum_anlegen/08.png]]

Es besteht nun die Möglichkeit, die Bilder durch die Pfeile (jeweils rechts neben jedem Bild) umzusortieren oder durch einen Klick auf das Papierkorbsymbol aus dem Fotoalbum zu löschen. Außerdme kann jedes Bild als "Titelbild" gesetzt werden, indem das Häkchen für **`Dieses Bild als Titelbild verwenden`** gesetzt wird. Ein Titelbild taucht als Bild auf, wenn eine Vorschau des Fotoalbums angezeigt wird, bspw. in einem Artikel oder auch im übergeordneten Ordner **2018**. Da immer nur ein Bild angezeigt wird, macht es keinen Sinn, bei mehreren Bildern dieses Häkchen zu setzen. wenn das aber doch der Fall ist, wird das oberste benutzt. Wenn gar kein Häkchen gesetzt wird, das erste Bild.


Durch Klicken den Pfeil nach oben neben "Entwurf speichern" am unteren Rand des Bildschirms und dann auf "Veröffentlichen" wird das Fotoalbum gespeichert und veröffentlicht.