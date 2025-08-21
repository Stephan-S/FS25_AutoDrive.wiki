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