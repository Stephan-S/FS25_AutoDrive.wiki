Universal AutoLoad (UAL) funktioniert in AutoDrive (AD) im LS25 etwas anders als es noch mit AutoLoad in LS22 war.  
Das Beladen erfolgt nur noch, wenn das Fahrzeug steht. Die Zielpunkte sind daher so zu setzen, dass der Ladebereich vom Fahrzeug zum Ort der zu ladenden Objekte passt. Dies muss jeder für sich ausprobieren und falls man mehrere unterschiedliche Fahrzeuge einsetzt, eventuell auch mehrere Zielpunkte erstellen.  
Es besteht in UAL die Möglichkeit, Ballen während der Fahrt zu laden, was derzeit nicht von AD unterstützt wird.  
  
## Voraussetzung
- AutoDrive 3.0.0.8 oder höher
- Universal AutoLoad 1.0.0.0 oder höher
  
## Ladegüter (FillTypes)
UAL erkennt aufladbare Objekte und deren FillTypes (Ladegut wie z.Bsp. Ballen oder Paletten) automatisch. Im F1 Menü kann entsprechend eingestellt werden, welches Ladegut aufgeladen werden soll. Standardmäßig ist es auf „Alles“ eingestellt, so dass bei einer Aktivierung alle möglichen vorhandenen Güter aufgeladen werden.  
In AD werden alle möglichen Ladegüter eingelesen, welche lose, in Ballen, Bigpacks, Paletten, etc. möglich sind. Leider kann es vorkommen, das mehrere FillTypes mit gleicher Bezeichnung im HUD erscheinen, wie z.Bsp. GRASS, GRASS_WINDROW und DRYGRASS als „Gras“. Aktuell werden einige nicht unterstützt, wie z.Bsp. geschnittene Baumstämme oder Tiere.  

## AutoDrive-HUD
Die Liste der FillTypes wird für UAL mit einigen Besonderheiten zusammengestellt. An erster Position befindet sich immer der Eintrag „_Alles“, welcher dem Eintrag „Alles“ von UAL entspricht. Beim Multiselect kann dieser logischerweise nicht mit ausgewählt werden.  
Im Anschluss folgen alle von UAL ladbaren Güter in alphabetischer Reihenfolge. Diese können wie gewohnt auch per Multiselect ausgewählt werden, wobei die Möglichkeit entfällt, einzelne Güter anhand ihres Füllstandes zu selektieren. Die Einstellung von UAL, das z.Bsp. nur volle Paletten geladen werden sollen, wird somit ignoriert.  

## Multiselect
Werden mehrere Einträge ausgewählt, so wird beim Beladen jedes ausgewählte Ladegut einzeln an UAL übergeben, um selektiv die Objekte mit diesem FillType zu laden. Dies erfolgt nacheinander und nach jedem Ladevorgang wird 3 Sekunden gewartet, damit sich die Objekte platzieren/synchronisieren können und UAL auf den Wechsel des FillTypes reagieren kann. Erst wenn ein Ladevorgang für einen FillType abgeschlossen ist, wird zum nächsten gewechselt.  
Es gibt bereits auf Standardkarten mehr als 100 ladbare FillTypes. Daher sollte man die Auswahl der Ladegüter nur auf jene beschränken, welche auch wirklich an einem Zielpunkt zur Verfügung stehen. Denn hat man z.Bsp. 20 Ladegüter ausgewählt, bedeutet dies auch mind. 20x 3 Sekunden Wartezeit = 60 Sekunden Standzeit, welche zusätzlich zur Dauer der Ladevorgänge anfällt.  
Bevor man zu viele oder falsche Ladegüter auswählt, sollte man daher die Auswahl auf „_Alles“ stellen. Damit werden alle am Zielpunkt vorhandenen Ladegüter in nur einem Vorgang geladen.  

## Füllstände
Die Einstellung "Abladen ab Level" ist als Mindestmenge der zu ladenden Objekte zu verstehen. Es wird erst mit der folgenden Anzahl geladener Objekte weiter gefahren:
- 0% - 0 Objekte
- 10 bis 50% - 1 Objekt
- 60% - 2 Objekte
- 70% - 3 Objekte
- 80% - 4 Objekte
- 85% - 6 Objekte
- 90% - 9 Objekte
- 95% - 19 Objekte
- 99% - 99 Objekte
- 100% - so viele Objekte bis Ladefläche voll ist  

Dies ergibt sich aus der Berechnung der Füllstände in UAL: gesamte Ladekapazität = geladende Menge + 1. Ist kein Platz mehr auf der Ladefläche, wird die freie Kapazität auf 0 gesetzt, was immer als voll gilt und zum Ende des Ladevorgangs führt.
AutoDrive wird das Beladen beenden, wenn:
- keine Objekte mehr im UAL-Ladebereich vorhanden sind
- alle ausgewählten FillTypes (Ladegüter) versucht wurden zu laden
- UAL meldet, das keine Objekte mehr auf die Ladefläche passen  
- UND die eingestellte Mindestmenge geladener Objekte gemäß Einstellung "Abladen ab Level" erreicht ist. In jedem Fall wird mindestens 1 Ladevorgang gestartet.  

## Einstellungen
Die Einstellungen „Autoload: Abladeposition“ und „Autoload: Wartezeit Be- und Abladen“ können global als auch Fahrzeugspezifisch eingestellt werden. Da UAL die Trigger zum Beladen selber definiert, ist hierfür keine Einstellung notwendig.  
Die Einstellung bzgl. der Wartezeit wird beim Be- und Entladen berücksichtigt. Werden 3 Sekunden nach Beginn des Ladevorgangs immer noch Objekte geladen, so wird für die eingestellte Wartezeit versucht, weitere Objekte mit gleichem FillType (Ladegut) zu laden. Es kann z.Bsp. bei Produktionen schon mal etwas dauern, bis Paletten neu spawnen.  
Beim Entladen wird nach Start des Entladevorgangs einfach die eingestellte Zeit gewartet, bevor mit der nächsten Aktion fortgefahren wird.  