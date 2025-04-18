# Release 3.0.0.6 (18.04.2025):
**FS version 1.7.x is required!**

## Bugfixes and improvements:
* the return of a leased contract vehicle with a current AD order blocks the game #185
* AD vehicle sunken in the water cannot be reset #159
* improved water detection
* calculated length of a drive-through silo shortened by 2 meters #97
* FPS drops with visible waypoints, especially in editor mode #189
* display newly created destination points on the PDA
* selecting a target point with the right mouse button on the PDA does not work
* HUD is moved with clicks on the PDA
* improved mouse operations for GUI, HUD, dialogs, etc.
* crash when stepping onto a tractor after a trailed harvesting machine has been detached #260
* missing tooltip for pipe distance added #238
* resetting cached harvester informations when it is reconfigured in the workshop #257
* filling tree planters with seedlings #133
* MacDon M1240: reversing & hazard warning light logic #232
* improved grain door detection (e.g. for Fliegl ASW 271)
* tailgate remains closed during unloading (e.g. on Krampe SKS 30/1050 and Krone GX520)
* check the growth status of potatoes and sugar beets to work around an error in Giants SDK #261
* positioning of the front collision sensor
* maximum length of the collision box increased to brake earlier at high speed #284 #252
* improvement for UAL, as it can be deactivated per vehicle
* when handing over from CP: brake the vehicle if no parking space is assigned #222
* various improvements in the interface to CoursePlay
* various corrections to avoid unnecessary errors (also for servers)
* various updates to the language files (thanks to all translators)
* bunker silo manager extended to all unloading destination points:
	- vehicles with the same unloading destination may only approach it one after the other 
	- this should avoid collisions and traffic jams at the destination (especially when reversing)
	- empty vehicles may always leave the area 
	- Note: is set to OFF by default 

## New feature:
record two lines simultaneously (Dual Recording):
* only possible if the offset between the lines is not 0
* <kbd>LCTRL</kbd> + <kbd>LMB</kbd> on record button = 2 directions of travel normal (green line)
* <kbd>LCTRL</kbd> + <kbd>RMB</kbd> on record button = 2 lines that can be traveled on both sides (blue)
* <kbd>LCTRL</kbd> + <kbd>LShift</kbd> + <kbd>LMB</kbd> on Recordbutton = 2 directions of travel, secondary route normal (orange line)
* <kbd>LCTRL</kbd> + <kbd>LShift</kbd> + <kbd>RMB</kbd> on record button = 2 double-sided lines as secondary route (brown)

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