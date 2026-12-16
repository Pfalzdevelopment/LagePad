# LagePad

**LagePad** ist eine App für iPhone und iPad, mit der Einsatzkräfte Gefahren an der Einsatzstelle schnell per Fingertipp erfassen, Notizen und Lagekarte führen, Gefahrstoffe nachschlagen, Atemschutztrupps überwachen und das Ergebnis als PDF im Format DIN A4 weitergeben können.

Die Matrix folgt dem bekannten Schema der Gefahren der Einsatzstelle (A-C-E-Schema): Atemgifte, Angstreaktion, Ausbreitung, Atomare Strahlung, Chemische Stoffe, Erkrankung/Verletzung, Explosion, Elektrizität und Einsturz.

## Funktionen

- **Matrix zum Anklicken:** Felder durch Antippen markieren und wieder abwählen.
  - Oben wird festgehalten, welche Gefahren erkannt sind (A, C, E).
  - Darunter wird festgehalten, welche Gefahren für Menschen, Tiere, Umwelt und Sachwerte abgewehrt werden müssen und wovor sich die Einsatzkräfte (Mannschaft) schützen müssen.
- **Gesperrte Felder:** Felder, in denen nichts eingetragen werden kann, sind dunkelrot schraffiert und lassen sich nicht antippen.
- **Freie Zeilen:** Einzelne Zeilen können selbst beschriftet werden.
- **Einsatzstichwort:** Ein eigenes Feld oberhalb der Matrix. Das Stichwort erscheint als Überschrift im PDF.
- **Fünf Reiter:** Mit der Symbolleiste oben wechseln Sie zwischen Notizen (Notizblatt), Atemschutz (Atemschutzmaske), Lagekarte (Karte), Matrix (Raster) und Gefahrstoffe (Reagenzglas). Beim Atemschutz zeigt ein grüner Punkt einen laufenden Trupp, ein roter Zähler fällige Druckabfragen. Die App öffnet mit dem zuletzt benutzten Reiter.
- **Notizzettel:** Karierter Zettel für freien Text. Auf dem iPad lässt sich mit dem Apple Pencil auch per Scribble in das Textfeld schreiben (Handschrift wird in Text umgewandelt).
- **Handschrift mit Apple Pencil:** Mit dem Umschalter **Text / Handschrift** wechseln Sie auf ein kariertes Blatt, auf dem Sie frei mit dem Apple Pencil schreiben und zeichnen (Stifte, Radierer, Farben und Lineal über die Werkzeugpalette von iPadOS). Das Blatt wächst bei Bedarf um weitere Seiten; über das Menü (…) lassen sich Seiten hinzufügen oder die Handschrift löschen.
- **Bilder in den Notizen:** Fotos mit der Kamera aufnehmen oder aus den Fotos des Geräts wählen. Die Bilder erscheinen als Vorschau unter dem Notizzettel, lassen sich antippen (Vollbild) und löschen. Im PDF werden sie auf eigenen DIN-A4-Seiten ausgegeben (vier Bilder pro Seite).
- **PDF-Export im Format DIN A4:**
  - Vor dem Export wählen Sie, was ausgegeben werden soll: **Notizen** (Text, Handschrift und Bilder), **Atemschutzüberwachung**, **Lagekarte** und/oder **Matrix**, auch in beliebiger Kombination. Die Auswahl wird gemerkt.
  - Die Reihenfolge im PDF entspricht der in der App: Notizen, Atemschutz, Lagekarte, Matrix.
  - Die Atemschutzüberwachung steht als Tabelle nach dem Erfassungsbogen der FwDV 7 (je Seite bis zu drei Trupps) mit Startzeit, Uhrzeiten und Behälterdrücken. Ausgegeben werden alle gestarteten Trupps.
  - Die Notizen beginnen mit der Überschrift (Einsatzstichwort) und laufen bei Bedarf automatisch auf weitere DIN-A4-Seiten. Handschriftliche Notizen folgen auf eigenen karierten Seiten, angehängte Bilder auf weiteren Seiten (vier pro Seite).
  - Die Lagekarte hat eine eigene Seite: der aktuelle Kartenausschnitt mit allen gesetzten Taktischen Zeichen und Beschriftungen.
  - Die Matrix steht auf einer eigenen Seite.
  - Jede Seite trägt die Seitenzahl („Seite X von Y“).
  - Der Dateiname enthält Stichwort und Datum.
- **Vorschau, Teilen und Sichern:** Das fertige PDF lässt sich in der App ansehen, mit anderen Apps teilen (AirDrop, Mail, Nachrichten usw.) und in der Dateien-App speichern.
- **Lagekarte mit Apple Karten:** Dritter Reiter, zwischen Atemschutz und Matrix.
  - Karte als Standard-, Satelliten- oder Hybridansicht, mit Adresssuche und Standortknopf.
  - Über **Zeichen** wählen Sie aus über 1000 Taktischen Zeichen (Suche und Kategorien) und setzen sie durch Antippen der Karte. Danach lassen sie sich verschieben, vergrößern, beschriften und löschen. Herkunft und Lizenz der Zeichen: siehe [Taktische Zeichen](#taktische-zeichen).
  - Kartenausschnitt und Zeichen werden automatisch gespeichert.
- **Gefahrstoffe (UN-Gefahrentafel):** Eine orange Warntafel zum Ausfüllen. Oben tragen Sie die Nummer zur Kennzeichnung der Gefahr (Kemler-Zahl, z. B. 33) ein, unten die UN-Nummer (z. B. 1203). Alternativ suchen Sie nach dem Stoffnamen.
  - Oben wählen Sie den Verkehrsträger: **Straße** (ADR), **Bahn** (RID), **See** (IMDG-Code), **Luft** (ICAO-TI) oder **Binnen** (ADN). Die orange Tafel mit Gefahrnummer gibt es bei Straße und Bahn; bei See, Luft und Binnen entfällt das obere Feld, dort suchen Sie über die UN-Nummer oder den Stoffnamen.
  - Die App zeigt zu jedem Treffer Benennung, Gefahrnummer mit Erläuterung der Ziffern, Klasse, Zusatzgefahren, Verpackungsgruppe, Gefahrzettel und die Angaben des jeweiligen Verkehrsträgers sowie Hinweise (z. B. „Beförderung verboten“). Straße: Tunnelcode und Beförderungskategorie; See: EmS, Meeresschadstoff, Stau- und Trennvorschriften; Luft: Verpackungsanweisungen, Höchstmengen und ERG-Code; Binnen: blaue Kegel/Lichter und Ausrüstung.
  - Stimmt die eingegebene Gefahrnummer nicht mit der UN-Nummer überein, weist die App darauf hin und zeigt alle Einträge zur UN-Nummer.
  - Mit **In Notizen übernehmen** wird der Stoff als kurzer Text an den Notizzettel angehängt. So lassen sich mehrere Stoffe in einem Einsatz nachschlagen und festhalten.
  - Die Daten sind in der App gespeichert. Es wird keine Internetverbindung benötigt. Quelle und Lizenz: siehe [Gefahrstoffdaten](#gefahrstoffdaten).
- **Atemschutzüberwachung (nach FwDV 7):** Eigener Reiter für beliebig viele Trupps, die Sie über das **+** hinzufügen.
  - Je Trupp tragen Sie Funkrufname, Truppführer, Truppmann und bei Bedarf den 3. Mann ein. Die Namen wählen Sie aus den in den Einstellungen angelegten Geräteträgern aus oder tippen sie frei ein. Wer schon in einem anderen, nicht beendeten Trupp eingeteilt ist, wird in der Auswahl gekennzeichnet.
  - Der **Einsatzauftrag** besteht aus Wortbausteinen zum Antippen (Keller, EG, 1. OG … Dachgeschoss; Menschenrettung, Brandbekämpfung, Erkundung, Belüftungsöffnung schaffen, Sicherheitstrupp, Nachlöscharbeiten) und einem Freitextfeld.
  - Jeder Trupp hat einen eigenen Timer, der mit **Start** (Anschluss an die Luftversorgung) beginnt. Beim Antippen wird die aktuelle Uhrzeit als Startzeit erfasst. Der Behälterdruck wird in bar erfasst: Anfangsdruck, nach 10 Minuten und nach 20 Minuten (ein Drittel und zwei Drittel von 30 Minuten Einsatzzeit).
  - **Automatische Uhrzeit:** Bei jeder Druckeingabe (Anfangsdruck, 10 Minuten, 20 Minuten, Einsatzziel erreicht, Beginn Rückzug) wird die Uhrzeit automatisch miterfasst. Sie wird bei der ersten Ziffer festgehalten und lässt sich nicht von Hand ändern.
  - **Änderungen nur eine Minute lang:** Ein eingetragener Druck lässt sich ab der ersten Eingabe noch eine Minute ändern oder löschen, danach ist das Feld gesperrt (Schloss-Symbol). Funkrufname, Einsatzkräfte und Einsatzauftrag bleiben jederzeit änderbar. **Start zurücknehmen** ist nur möglich, solange noch kein Druck und keine Lagemeldung gesperrt ist.
  - **Kritischer Alarm:** Nach 10 und nach 20 Minuten läutet ein Alarm und fragt den Druck des jeweiligen Trupps ab. Ab iOS 26 verwendet die App dafür AlarmKit: Der Alarm läutet auch bei gesperrtem Gerät, bei aktivem Fokus und trotz Stummschalter und wird mit **Quittieren** bestätigt. Bei iOS 18/17 oder ohne Erlaubnis erscheint stattdessen eine zeitkritische Mitteilung; bei geöffneter App ertönen Ton und Vibration, bis der Druck eingetragen oder der Alarm mit **Stumm** quittiert ist. Ein roter Zähler am Atemschutz-Symbol zeigt auf allen Reitern, dass eine Druckabfrage fällig ist. Wird der Druck vor der Zeit eingetragen, entfällt der Alarm dieser Stufe.
  - **Live-Aktivität je Trupp:** Jeder laufende Trupp erscheint auf dem Sperrbildschirm und in der Dynamic Island mit laufender Zeit, nächster Druckabfrage und zuletzt erfasstem Druck. Ist die Abfrage fällig, färbt sich die Anzeige rot. Auf dem Sperrbildschirm erscheinen bewusst keine Namen der Einsatzkräfte, nur Trupp und Funkrufname. Pro App sind etwa fünf gleichzeitige Live-Aktivitäten möglich; iOS beendet sie nach spätestens acht Stunden.
  - **Einsatzziel erreicht** und **Beginn Rückzug** sind jederzeit ausfüllbar, auch vor dem Start und nach dem Einsatzende. Auch hier wird die Uhrzeit automatisch erfasst, und das Feld sperrt eine Minute nach der Eingabe.
  - **Lagemeldungen:** Sobald ein Trupp gestartet ist, lassen sich seine Rückmeldungen festhalten. Wählen Sie einen oder mehrere Textbausteine (Person gefunden, Person gerettet, Person nicht gefunden, Brandherd gefunden, Feuer unter Kontrolle, Feuer aus, Raum abgesucht, Lage auf Sicht, Rückzug, Hilfe benötigt) und ergänzen Sie bei Bedarf Freitext; mit **Meldung speichern** wird sie mit der aktuellen Uhrzeit festgehalten. Nach dem Speichern lässt sich die Meldung nur noch **60 Sekunden lang** ändern (Stift-Symbol) oder löschen (Papierkorb); danach ist sie gesperrt. Solange Sie eine Meldung ändern, steht der Countdown still, damit die Änderung in Ruhe fertig werden kann; sobald die Änderung gespeichert ist, ist die Meldung sofort gesperrt. Bricht man die Änderung ab, läuft die Restzeit von vorher weiter. Die Meldungen stehen mit der neuesten oben in der Trupp-Karte, im PDF in zeitlicher Reihenfolge in der Zeile „Lagemeldungen“. Bei vielen Meldungen läuft die Liste im PDF automatisch auf Folgeseiten weiter; keine Meldung geht verloren.
  - **Beenden mit Druckabfrage:** Bei **Einsatzende / Absetzen** fragt die App den Behälterdruck des Trupps nochmals ab. Der Druck wird mit der Uhrzeit des Einsatzendes festgehalten (Zeile „Einsatzende / Absetzen“, ebenfalls eine Minute änderbar) und steht im PDF. Ist der Druck nicht verfügbar, lässt sich der Trupp mit „Ohne Druckangabe beenden“ stoppen; der Druck kann dann in der Zeile nachgetragen werden.
  - Der Bildschirm bleibt an, solange ein Trupp läuft. Trupps und Timer bleiben beim Schließen der App erhalten und laufen nach dem Öffnen korrekt weiter. Die Funktion **Zurücksetzen** (oben rechts) löscht die Atemschutztrupps bewusst nicht; dafür gibt es im Reiter ein eigenes Menü (…).
  - Wichtig: Die Atemschutzüberwachung unterstützt die Trupps; die Druckkontrolle bleibt in der Eigenverantwortung des Atemschutztrupps. Ton und Mitteilungen können durch den Stummschalter, einen Fokus oder die iOS-Einstellungen unterdrückt werden; auf den kritischen Alarm (AlarmKit) trifft das nicht zu, solange er erlaubt ist.
- **Einstellungen (Zahnrad):** Unter **Darstellung** wählen Sie **System** (folgt der Einstellung des Geräts, Standard), **Hell** oder **Dunkel**; die Änderung gilt sofort, ohne Neustart. Legen Sie unter **Atemschutzgeräteträger** vorab Ihre Geräteträger an (Liste mit Hinzufügen, Umbenennen und Löschen). Die Liste bleibt bei Updates erhalten und wird zusätzlich im iOS-Schlüsselbund des Geräts gesichert, sodass sie auch nach dem Neuinstallieren der App wieder da ist. Unter **Atemschutz-Alarm** schalten Sie den **kritischen Alarm** (iOS 26, AlarmKit) ein oder aus, sehen seinen Status, erlauben ihn bei Bedarf und prüfen ihn mit einem **Testalarm**. Ist er aus oder nicht verfügbar, erinnert die App mit einer zeitkritischen Mitteilung sowie Ton und Vibration bei geöffneter App. Legen Sie fest, ob alle Organisationen oder nur eine Auswahl (z. B. Feuerwehr, THW, Rettungswesen) in der Zeichenauswahl angezeigt werden. Alle weiteren stehen unter „Weitere“. Die Reihenfolge der Organisationen lässt sich per Ziehen ändern. Unter **Info & Lizenzen** stehen Version, Quellen und Lizenzen (u. a. Namensnennung der Taktischen Zeichen und der Gefahrgutdaten).
- **Automatisches Speichern:** Alle Eingaben bleiben beim Schließen der App erhalten.
- **Zurücksetzen:** Mit einem Fingertipp werden Markierungen, Beschriftungen, Stichwort und Notizen gelöscht.
- **Rotes Farbschema mit Dunkelmodus:** Die App folgt wahlweise dem System oder ist fest hell bzw. dunkel. Im Dunkelmodus sind Hintergründe, Notizzettel, Karokaros, Handschrift (schwarze Tinte erscheint hell) und Atemschutzkarten abgedunkelt. Das exportierte PDF, die Beschriftungen der Taktischen Zeichen auf der Karte und die orangefarbene Gefahrentafel bleiben unverändert hell, damit Ausdruck und Lesbarkeit gleich bleiben.

## Datenschutz

Die App übermittelt keine personenbezogenen Daten an den Entwickler oder an Dritte. Alle Eingaben, Notizbilder und die Namen der Atemschutzgeräteträger, die Sie selbst anlegen, bleiben lokal auf dem Gerät; die Erinnerungen der Atemschutzüberwachung sind lokale Mitteilungen ohne Server; die Gefahrstoffdaten sind in der App enthalten und werden nicht aus dem Internet abgerufen; auf die Kamera und die Fotos greift die App nur auf Ihre Veranlassung zu. Für die Lagekarte werden Kartenkacheln und die Adresssuche von Apple Karten geladen, der Standort wird nur nach Ihrer Freigabe verwendet. Es gibt keine Nutzerkonten, keine Werbung und keine Tracking- oder Analysedienste. Details siehe [Datenschutzerklärung](datenschutz.md).

## Technik

- Entwickelt mit **SwiftUI** (Swift), Zielplattformen iPhone und iPad.
- Speicherung der Eingaben lokal über `UserDefaults`, Notizbilder als verkleinerte JPEG-Dateien im Application-Support-Ordner (ImageIO).
- Bildauswahl mit `PhotosPicker` (PhotosUI), Kamera über `UIImagePickerController`.
- Handschrift mit PencilKit (`PKCanvasView`, `PKToolPicker`); die Zeichnung wird als Datei im Application-Support-Ordner gespeichert und im PDF als Bild ausgegeben.
- PDF-Erzeugung mit `ImageRenderer` und Core Graphics, Seitenumbruch der Notizen mit Core Text.
- Lagekarte mit MapKit (SwiftUI `Map`), Adresssuche mit `MKLocalSearch`.
- Vorschau mit PDFKit, Teilen mit `ShareLink`, Sichern mit `fileExporter`.
- Gefahrstoffe: Die Daten der BAM liegen als Textdatei in `GefahrgutDaten.swift` (erzeugt mit `build_gefahrgut.py` aus den Tabellen für ADR, RID, IMDG, ICAO-TI und ADN) und werden je Verkehrsträger beim ersten Aufruf eingelesen und durchsucht.
- Atemschutzüberwachung: Die Timer rechnen aus der gespeicherten Startzeit (nicht aus einem Zähler) und laufen deshalb nach einem Neustart der App korrekt weiter. Der kritische Alarm nach 10 und 20 Minuten nutzt ab iOS 26 `AlarmKit` (feste Weckzeiten, durchbrechen Stummschalter und Fokus, keine Sonder-Berechtigung von Apple nötig). Als Rückfall dienen zeitkritische lokale Mitteilungen (`UserNotifications`, `interruptionLevel = .timeSensitive`); bei geöffneter App zusätzlich Systemton und Vibration (`AudioToolbox`, UIKit-Haptik). Je Trupp läuft eine Live-Aktivität (`ActivityKit`, Widget-Erweiterung mit Sperrbildschirm und Dynamic Island). Der Zeitpunkt der nächsten Abfrage wird als `staleDate` übergeben, so färbt sich die Anzeige auch ohne App-Aktualisierung rot. `UIApplication.isIdleTimerDisabled` verhindert die Bildschirmsperre, solange ein Trupp läuft. Die Apple-„Critical Alerts“ werden bewusst nicht verwendet, weil sie eine eigene Freigabe von Apple erfordern.
- Dateien: `LagePadApp.swift` (App), `AtemschutzAttributes.swift` (Datenstruktur der Live-Aktivität und das selbst gezeichnete Maskensymbol `AtemschutzMaskenForm`, in App **und** Erweiterung eingebunden), `AtemschutzLiveActivity.swift` (Darstellung, nur Erweiterung).
- Der App-Code liegt in `LagePadApp.swift`, das Zeichenverzeichnis in `ZeichenKatalog.swift`, die Gefahrstoffdaten in `GefahrgutDaten.swift`, die Bilder in `Zeichen.xcassets`.

## Projekt einrichten

1. In Xcode ein neues iOS-Projekt (App, Oberfläche SwiftUI) anlegen.
2. Die automatisch erzeugten Swift-Dateien löschen und `LagePadApp.swift` hinzufügen.
3. Unter *Supported Destinations* iPhone und iPad aktivieren.
4. Das App-Icon im Asset-Katalog unter `AppIcon` hinterlegen. Außerdem `ZeichenKatalog.swift`, `GefahrgutDaten.swift` und `Zeichen.xcassets` zum Projekt hinzufügen (Haken bei „Add to targets“ setzen) und unter *Info* den Eintrag *Privacy – Location When In Use Usage Description* (Text z. B. „Zeigt Ihren Standort auf der Lagekarte an.“) ergänzen. Für die Kamera zusätzlich *Privacy – Camera Usage Description* (Text z. B. „Nimmt Fotos für die Notizen auf.“).
5. Unter *Signing & Capabilities* ein Team und eine eigene Bundle-ID einstellen. Optional für den Rückfall bei iOS 17/18: die Capability **Time Sensitive Notifications** hinzufügen, damit die Mitteilungen auch bei aktivem Fokus zugestellt werden.
6. **Atemschutz: Live-Aktivität und kritischer Alarm.** Unter *Info* des App-Targets zwei Einträge ergänzen: *Supports Live Activities* (`NSSupportsLiveActivities`) = **YES** und *Privacy – Alarm Kit Usage Description* (`NSAlarmKitUsageDescription`), Text z. B. „Weckt Sie, wenn der Behälterdruck eines Atemschutztrupps abgefragt werden muss.“ Dann die Widget-Erweiterung anlegen: *File → New → Target → Widget Extension*, Name z. B. `LagePadLiveActivity`, Haken bei **Include Live Activity**, die Haken bei *Include Configuration App Intent* und *Include Control* entfernen. Alle von Xcode erzeugten Swift-Dateien der Erweiterung löschen und `AtemschutzLiveActivity.swift` hinzufügen (Target Membership: nur die Erweiterung). `AtemschutzAttributes.swift` dem Projekt hinzufügen und bei *Target Membership* **beide** Haken setzen (App und Erweiterung). Die Mindest-iOS-Version der Erweiterung auf die der App einstellen.
7. Gerät oder Simulator wählen und mit ⌘R starten. Der kritische Alarm (AlarmKit) und die Live-Aktivität lassen sich am besten auf einem echten Gerät mit iOS 26 testen.

## Taktische Zeichen

Die in der Lagekarte verwendeten Taktischen Zeichen (über 1000 Zeichen verschiedener Organisationen) stammen aus dem Zeichensatz **Taktische-Zeichen** von Jonas Köritz:

- Quelle: [github.com/jonas-koeritz/Taktische-Zeichen](https://github.com/jonas-koeritz/Taktische-Zeichen) („Taktische Zeichen für Hilfsorganisationen als Vektorgrafiken“)
- Weitere Informationen und Druckvorlagen: [taktische-zeichen.org](https://taktische-zeichen.org)
- Lizenz: Die fertigen Zeichen sind laut Autor gemeinfrei ([CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.de)), die Vorlagen stehen unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de).
- Änderungen: Für die App wurden die Zeichen aus den Vorlagen als PNG-Grafiken erzeugt (Asset-Katalog `Zeichen.xcassets`, Verzeichnis in `ZeichenKatalog.swift`).

Die Zeichen erscheinen in der Lagekarte der App und im PDF-Export der Lagekarte. Vielen Dank an den Autor für die freie Bereitstellung.

## Gefahrstoffdaten

Die Angaben im Reiter **Gefahrstoffe** stammen aus der **Datenbank GEFAHRGUT** der Bundesanstalt für Materialforschung und -prüfung (BAM):

- Quelle: Bundesanstalt für Materialforschung und -prüfung (BAM) – Datenbank GEFAHRGUT, Gefahrgutdatenservice (ADR, RID, IMDG, ICAO und ADN, jeweils UN-Nummern-System): [tes.bam.de/datenbank-gefahrgut/produkte/gefahrgutdatenservice](https://tes.bam.de/datenbank-gefahrgut/produkte/gefahrgutdatenservice)
- Datenstände:
  - ADR 2027 (Straße), RID 2027 (Bahn) und ADN 2027 (Binnenschiff): Stand 28. Oktober 2026, gültig ab 1. Januar 2027.
  - IMDG-Code Amendment 43-26 (See): Stand 28. Oktober 2026. Ab 1. Januar 2027 freiwillig anwendbar, bis 31. Dezember 2027 gilt noch Amendment 42-24. Laut BAM lag zum Redaktionsschluss (23. Oktober 2026) keine amtliche Veröffentlichung vor; die Daten beruhen auf dem Bericht des Schiffssicherheitsausschusses (MSC 111).
  - ICAO-TI, Ausgabe 2027–2028 (Luft): Stand 11. November 2026, gültig vom 1. Januar 2027 bis 31. Dezember 2028. Die Benennungen liegen nur englisch vor. Staatenabweichungen und Betreibervorschriften (z. B. der IATA-DGR) sind nicht enthalten.
- Lizenz: [Datenlizenz Deutschland – Namensnennung – Version 2.0](https://www.govdata.de/dl-de/by-2-0)
- Änderungen: Aus den Tabellen wurden einzelne Spalten ausgewählt, Datensätze, die sich nur in der Benennung unterscheiden, zusammengefasst, einzelne Angaben umgewandelt (Anzahl der Kegel, Umweltgefahr, englische Gefahrzettel-Bezeichnungen der ICAO-TI ins Deutsche) und alles in ein App-internes Format überführt (`build_gefahrgut.py`). Die Erläuterungen zu den Ziffern der Gefahrnummer sind eine Kurzfassung nach ADR 5.3.2.3. Die Texte der Sondervorschriften und die Zusammenladetabellen sind nicht enthalten.
- Die BAM-Webseite wird von der App nicht abgefragt. Die Daten sind fest in der App enthalten und müssen bei einer neuen Ausgabe der Vorschriften durch eine App-Aktualisierung erneuert werden.
- Die Angaben erfolgen ohne Gewähr. Maßgeblich sind ADR, RID, IMDG-Code, ICAO-TI und ADN in der jeweils gültigen Fassung sowie die Beförderungspapiere. Die BAM ist für die Inhalte und für die Nutzung in dieser App nicht verantwortlich.

## Support

Fragen, Fehler oder Anregungen: siehe [Support](support.md).

## Hinweis

Die App ist ein Hilfsmittel und ersetzt nicht die Lagebeurteilung durch die Einsatzkräfte.
