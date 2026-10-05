# Release 3.0.1.4 (05.10.2026):
## Bugfixes und Verbesserungen:
- Zugphysik:
	- soll "kaputte" Züge vermeiden, falls sie unterhalb der Wasserlinie fahren
	- solche Züge können nicht zurückgesetzt werden sondern in der vehicles.xml muss isBroken="true" gelöscht werden
	- verbesserte Physik, um ein Abdriften aus den Be- und Entladepositionen zu vermeiden

- Abfahrer hält zu spät vor dem Fruchtende, so das Ernter beim Wenden blockiert werden #524

- AD fährt nicht unter (inaktive) Förderbänder #535

- AD belädt Tanks statt nur das Zugfahrzeug zu betanken #560

- Einstellung „Warten bis Silo leer“ entfernt:
	- es wird nur noch gewartet wenn:
        > rotierendes Beladen NICHT aktiviert ist  
        > am Ziel der eingestellte Füllstand nicht erreicht ist  
        > ist 0% eingestellt, wird immer weiter gefahren, unabhängig ob und wieviel geladen wurde  
	- hinzugefügt: Laden von Bigbag etc. mit Multiselect (z.Bsp. in Sämaschinen mit Düngereinheit)
	- Hinweis: bei Universal Autoload hat sich nichts geändert (siehe Wiki-Eintrag)

- Bunkersiloerkennung verbessert:
	- Ermittlung innere Abmessungen
	- Abstand zur Erkennung verbundener Silos auf 1 Meter erhöht

- Aktivierungszeit nach Übergabe vom Helfer, CP oder UAL an AD auf 2 Sekunden erhöht

- Fahrzeuge schaukeln sich auf #486

- Wegfindung auf Feldern:
	- angepasste Hinderniserkennung
	- erhöhte Schrittanzahl für A-Star

- Objekte, welche mit Gurten am Fahrzeug/Anbaugerät befestigt sind, werden nicht mehr als Kollisionsobjekt erkannt sondern gehören zum Fahrzeug wie Anbaugeräte

- der Giants-Helfer startet auf einem neuem Feld nun auch einen neuen Job statt wie bisher zum vorherigen Feld zu fahren und dort fortzusetzen

- AD fährt nicht unter der Schlauchbrücke aus dem PnH-DLC durch #570

- kleinere Fehler abgefangen (nil-Checks)

## neue Features:
- Erzeugung von Feldpunkten im Editor-Modus (Fanglinie)
	- das Fahrzeug muss auf einem Feld abgestellt werden und dieses muss (Teil) einer landwirtschaftlichen Fläche sein (auf der Karte sichtbar und anhand einer Nummer auswählbar sein)
	- die Vorgaben können in den "Globalen Einstellungen" vorgenommen werden:
        > Feldpunkte Versatz = Abstand der Wegpunkte zur Feldgrenze  
        > Feldpunkte max. Abstand = max. Abstand zwischen den Wegpunkten  
	- Standard-Tastenkombination: LCTRL + LSHIFT + F
	- Wichtig:
        > Feldpunkte können je nach Einstellung mehrfach erstellt werden, d.h. Feldpunkte werden nur auf dem jeweiligen Feld gelöscht und neu erstellt  
        > das Feld kann gewechselt und die Punkte für jedes Feld separat neu erstellt werden, solange das Spiel bzw. der Spielstand nicht verlassen worden ist  
        > nach einem Neustart des Spiels bzw. Spielstandes werden die Feldpunkte nicht mehr gelöscht und neu erstellt sondern sie müssen dann manuell gelöscht werden  

- Copy&Paste:
	- LSHIFT + "C" = kopiert ALLE für die Aufgabe notwendigen AD-Einstellungen eines Fahrzeugs in die Zwischenablage
	- LSHIFT + "V" = fügt die Infos aus der Zwischenablage in ein Fahrzeug ein

HINWEIS: die Tastenbelegungen können natürlich den persönlichen Bedürfnissen angepasst werden!

***

# Release 3.0.1.2 (27.03.2026):
## Bugfixes und Verbesserungen:
- Problem bei aktivem Abfahren von Erntern korrigiert
- Problem mit dem Beladen von Saatgut und Dünger bei Sämaschinen behoben
- Problem mit dem Beladen von mehr als einem Anhänger behoben
- Erkennung von abgeernteten und verdorrten Früchten verbessert (bes. bei Erdfrüchten)
- beim Öffnen/Schließen des AD-HUD wird automatisch der Mauszeiger angezeigt/versteckt
- Einstellungen für Licht und Rundumleuchte sind nun wieder fahrzeugspezifisch
- ist die Option "Wenn Silo leer" auf "weiterfahren" eingestellt, werden dennoch ein paar Ladeversuche unternommen, bevor der Vorgang fortgesetzt wird

***

# Release 3.0.1.0 (05.03.2026):
## Bugfixes und Verbesserungen:
- Verkehrserkennung: aufgrund der asynchronen Überprüfung des Verkehrs auf der Fahrtroute konnte es vorkommen, dass nahegelegene Fahrzeuge unbeabsichtigt stecken bleiben. Dies sollte nun durch eine synchrone Überprüfung vermieden werden.
- fehlende automatische Reparatur: bei lang andauerndem Aufträgen fehlte die Überprüfung auf automatische Reparatur
- Ladevorgang: weiterfahren, wenn eine kleine Menge geladen wurde und die Einstellung für Weiterfahren bei leerem Silo aktiv ist
- Ladevorgang: Entladehöhe beim Rückwärtsfahren berücksichtigen, d.h. Befüllen Sämaschinen/Streuer/Anhänger mit Bigbags
- Erweiterung der AD-Farbzuweisungen auf die Kopfzeile und den Hintergrund des HUD sowie die Farbe des Zieltextes
- automatisches Verbinden im Editormodus im MP, außer für sekundäre Dualrouten (Tastenkombi zu ähnlich zum Löschen von Streckenteilen)
- Support für das Bunkersilo aus dem Highlands Fishing-DLC
- Pfadberechnung bzgl. Kollisionshöhe angepasst (min. 5 Meter), um Kollisionen zu vermeiden und ein Hängenbleiben in Bäumen zu verhindern
- Popup-Meldung hinzufügt, wenn ein Fahrzeug während der Fahrt stecken bleibt
- im Bearbeitungsmodus war es möglich, Wegpunkte unterhalb des KI-Bildschirms zu manipulieren
- beim Einsatz der MacDon-Schwadaufnahme für Drescher funktionierte das aktive Abfahren nicht

## neues Feature:
Erweiterung der "Vorfahrtsregelung" auf alle Wegpunkte, welche mind. 3 Verbindungen aufweisen:
- wenn mehrere Fahrzeuge einen gemeinsamen Wegpunkt passieren, sich jedoch aus unterschiedlichen Richtungen nähern, wird einem Priorität (Vorfahrt) gewährt
- 4 Wegpunkte vor dem Kreuzungspunkt wird gewartet und 4 Punkte danach der Kreuzungspunkt wieder freigegeben
- auf Zwei-Wege-Strecken wird proaktiv entlang der gesamten Zwei-Wege-Strecke Priorität gewährt (wie bisher auch)
- Kreuzungswegpunkte, welche für diese Regelung in Frage kommen, werden hellblau statt rot angezeigt

***

# Release 3.0.0.8 (03.12.2025):
## Bugfixes und Verbesserungen:
- Mauszeiger deaktivieren, wenn ein Spieler ein Fahrzeug verlässt #143
- AD-Fahrer ignorieren nun die Einstellung für den automatischen Motorstart vom LS #280
- UAL lädt nicht ab, wenn die Zielpunkte zum Abladen rotiert werden
- Zugnutzung mit AD führt zu LUA-Fehlern #262
- Tanken schicken per Tastenkombi füllt Anhänger/Aufbauten (Diesel) #320
- Problem in der Synchro im MP #347
- zu dichtes Auffahren auf KI-Verkehr #398
- Problem mit unbekannter "specialization" #405
- Ballen werden nicht entladen, bevor AD losfährt #291
- Optimierung Abfahrer bzgl. Frucht verlassen
- Abspeichern von Fahrzeugeinstellungen und Wiederherstellen in einem anderen funktioniert nicht #412
- weniger Nachrichten von AD im MP:
	- sitzt ein Spieler im Fahrzeug, werden sie ihm mit 'X' angezeigt aber für alle anderen Spieler nicht
	- sitzt kein Spieler im Fahrzeug, werden sie mit '->' und 'X' für alle Spieler des gleichen Hofes angezeigt
	- Benachrichtigungen für Fahrzeuge, in welchem kein Spieler sitzt aber zu einem anderen Hof gehören, werden gar nicht angezeigt
- Optimierung im Lenkverhalten und Kollisionserkennung:
	- "Distanz Vorausschauen (Lenkung)" entfernt, wird nun per Fahrzeug ermittelt
	- Kollisionserkennung folgt nun besser der Lenkung
	- Kurven werden "runder" gefahren (ggfs. Kursanpassungen erforderlich)

## Neue Features:
- AD-Zielpunktanzeige #243
	- Benutzer können für sich einstellen, ob AD-Zielpunkte auf der Helferkarte im Hauptmenü, auf der Minimap im Spiel, auf beiden oder auf keiner der Karten angezeigt werden sollen.
- Bearbeitung des Streckennetzes im Baumenü "Landschaftsgestaltung" möglich #101:
	- Spieler muss in einem Fahrzeug sitzen
	- das HUD wird nicht angezeigt
	- Bearbeitung nur per Maus- und Tastaturkombinationen möglich
- Abfahrerseite in Ernter einstellbar (greift aber nur für Ernter mit beweglichem Entladerohr wie z.Bsp. bei Häckslern) #313
- UAL-Filltypes können in AD ausgewählt werden (siehe Wiki-Eintrag) #249 #316
	- für genaue Details: https://github.com/Stephan-S/FS25_AutoDrive/wiki/Universal-AutoLoad-deutsch
- hintereinander liegende Durchfahrsilos:
	- zwei oder mehr hintereinander liegende Bunkersilos werden als ein einziges Silo behandelt
	- die Entladegeschwindigkeit wird entsprechend berechnet, um sicherzustellen, dass die Entladung über die gesamte Länge von zwei oder mehr separaten Bunkersilos erfolgt
	- Bunkersilos in einer Reihe müssen die gleiche Breite haben aber die Länge kann unterschiedlich sein
	- die Flächen von Bunkersilos können mit einer zugewiesenen Tastenkombination angezeigt werden (LS-Tastenbelegung "AD: Entwickleraktion")

***

# Release 3.0.0.6 (18.04.2025):
**LS-Version 1.7.x (oder höher) ist notwendig!**

## Bugfixes und Verbesserungen:
* die Rückgabe eines geleasten Vertragsfahrzeugs mit einem laufenden AD-Auftrag blockiert das Spiel #185
* AD-Fahrzeug im Wasser kann nicht zurückgesetzt werden #159
* verbesserte Wassererkennung
* berechnete Länge eines Durchfahrsilos um 2 Meter gekürzt #97
* FPS-Drops mit sichtbaren Wegpunkten, bes. im Editormodus #189
* neue erstellte Zielpunkte auf der PDA anzeigen
* Auswahl eines Zielpunktes mit der rechten Maustaste auf der PDA funktioniert nicht
* HUD wird bei Klicks auf der PDA verschoben
* verbesserte Mausbedienung für GUI, HUD, Dialoge usw.
* Absturz beim Betreten eines Traktors, nachdem eine angehängte Erntemaschine abgehängt worden ist #260
* fehlenden Tooltip für Rohrabstand hinzugefügt #238
* Zurücksetzen von zwischengespeicherten Ernterinformationen, wenn dieser in der Werkstatt neu konfiguriert wird #257
* Baumpflanzmaschinen mit Setzlingen auffüllen #133
* MacDon M1240: Rückwärtsfahren & Warnblinkerlogik #232
* verbesserte Kornschieber-Erkennung (z.Bsp. für Fliegl ASW 271)
* Heckklappe bleibt beim Abladen geschlossen (z.Bsp. beim Krampe SKS 30/1050 und Krone GX520)
* den Wachstumszustand von Kartoffeln und Zuckerrüben überprüfen, um einen Fehler im Giants SDK zu umgehen #261
* Positionierung des Frontkollisionssensors
* maximale Länge der Kollisionsbox erhöht, um bei hoher Geschwindigkeit früher zu bremsen #284 #252
* Verbesserung für UAL, da es pro Fahrzeug deaktiviert werden kann
* bei Übergabe von CP: Fahrzeug bremsen, wenn kein Parkplatz zugewiesen ist #222
* diverse Verbesserungen in der Schnittstelle zu CoursePlay
* verschiedene Korrekturen zur Vermeidung von unnötigen Fehlern (auch für Server)
* diverse Updates der Sprachdateien (danke an alle Übersetzer)
* Bunkersilo-Manager erweitert auf alle Ablade-Zielpunkte:
	- Fahrzeuge mit gleichem Entladezielpunkt dürfen diesen nur nacheinander anfahren
	- dies soll Kollisionen und Staus am Zielpunkt vermeiden (besonders beim rückwärts anfahren)
	- leere Fahrzeuge dürfen immer den Bereich verlassen
	- Hinweis: ist standardmäßig auf AUS eingestellt

## Neues Feature:
zwei Linien gleichzeitig aufzeichnen (Dual Recording):
* nur möglich, wenn der Versatz zwischen den Linien nicht 0 ist
* <kbd>LSTRG</kbd> + <kbd>LMB</kbd> auf Recordbutton = 2 Fahrtrichtungen normal (grüne Linie)
* <kbd>LSTRG</kbd> + <kbd>RMB</kbd> auf Recordbutton = 2 beideseitig befahrbare Linien (blau)
* <kbd>LSTRG</kbd> + <kbd>LShift</kbd> + <kbd>LMB</kbd> auf Recordbutton = 2 Fahrtrichtungen Nebenstrecke normal (orangene Linie)
* <kbd>LSTRG</kbd> + <kbd>LShift</kbd> + <kbd>RMB</kbd> auf Recordbutton -> 2 beideseitig befahrbare Linien als Nebenstrecke (braun)

***

# Release 3.0.0.4 (31.01.2025):

## Bugfixes und Verbesserungen:
- Fix für Patch 1.5 bzgl. Speichern
- Beleuchtung bleibt an, wenn AD stoppt oder gestoppt wird und man im Fahrzeug sitzt #151
- Fix bzgl. Vergessen, welcher Filltype ausgewählt wurde #154

## Neues Feature:
Löschen von Wegpunkten in einem skalierbarem Bereich:
- einen Wegpunkt auswählen (markierter Wegpunkt wird grün)
- <kbd>LALT</kbd> gedrückt halten 
- mit dem Mausrad den auszuwählenden Bereich (Kreis) vergrößern oder verkleinern
- Drücken der <kbd>LMB</kbd> löscht die ausgewählten Wegpunkte
- <kbd>LALT</kbd> loslassen verlässt den Modus
- bei erneuter Aktivierung wird der gleiche Bereich (Kreis) eingestellt, kann aber angepasst werden

***

# Release 3.0.0.2 (18.01.2025):

## Bugfixes und Verbesserungen:
- diverse Updates der Sprachdateien (danke an alle Übersetzer)
- diverse Fixe bzgl. Abfahrer (z.Bsp. Abfahrer fährt unter Rohr durch, Gemüseernter)
- diverse Fixe bzgl. Kollisionserkennung (Schilder, Schranken, KI-Verkehr, etc.)
- Fix bzgl. Rückwärtsfahren (fehlerhafte Kolli-Erkennung)
- Fix bzgl. der Erkennung hinten Abladen per Klappe oder Kornschieber
- Fix bzgl. der Höhenerkennung (Stichwort "Bodenverformung") z.Bsp. bei Kurvenerstellung per Maus an schrägen Stellen
- Fix bzgl. nicht sichtbarem/aktivierbarem Mauszeiger in einigen Fahrzeugen (vor allem im Multiplayer)
- Fix bzgl. nicht aktivierbarem HUD in einigen Fahrzeugen
- Fix bzgl. alle Lichter ausschalten nach dem Parken
- Fix bzgl. fehlender Infoanzeigen (z.Bsp. wenn man auf Parken klickt aber kein Parkplatz zugewiesen ist)
- Fix bzgl. UAL und mittig Abladen
- Fix diverser LUA-Fehler
- sofortige Übernahme geänderter visueller Einstellungen (z.Bsp. Linienstärke)
- optische Verbesserung bzgl. Auswahllisten (z.Bsp. Transparenz der Zielauswahlliste)
- Helferbutton zeigt zuerst "CP" an, wenn CoursePlay gefunden wurde
- diverse Updates in der Zusammenarbeit mit CP (nachfüllen, parken, etc.)
- bei Saatmaschinen muss Dünger- und Saatgut-Laden per Multiselect ausgewählt werden
- Frontanbauhäcksler werden nun supported
- Wegpunkte, welcher näher vor dem Fahrzeug sind, werden nun bevorzugt
## Neue Features:
- AutoDrive_config.xml: Routenversion und Ersteller kann hinterlegt werden
- Autostart AD analog zum Giants-Helfer (im Menü einstellbar)

***

# Release 3.0.0.0 (25.12.2024):

## erster Release für LS25:
- basiert auf der letzten LS22-Version
- sie kann immer noch Fehler enthalten, da Giants im Hintergrund vieles verändert hat
- wenn Fehler oder Probleme auftreten, meldet diese bitte als Issue auf github

***