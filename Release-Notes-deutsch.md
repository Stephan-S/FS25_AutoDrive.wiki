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