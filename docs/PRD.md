# TaskGrid – Product Requirements Document (PRD)

**Version:** 0.1 · 22. Dezember 2026  
**Status:** Entwurf zur Freigabe durch den Product Owner  
**Product Owner:** Martin Köhler  
**Plattform:** Android (Google Play Store)  
**Produktname:** TaskGrid (Arbeitstitel; Namensverfügbarkeit ungeprüft)  
**Claim:** See your month. Speak your tasks.

---

## 1. Produktvision

TaskGrid ist eine kalenderzentrierte To-do-App für Menschen, die ihre nächsten Aufgaben mit einem Blick auf den Android-Homescreen erfassen möchten, ohne eine App öffnen oder lange Aufgabenlisten durchscrollen zu müssen.

Das Herzstück ist ein kompaktes Monatskalender-Widget. Jede datierte Aufgabe wird als kleiner farbiger Strich im entsprechenden Kalendertag dargestellt. Ein durchgezogener Strich bedeutet offen, ein geriffelter Strich bedeutet erledigt. Die Farbe bezeichnet die Kategorie. Eine kleine Zahl zeigt die Gesamtzahl der Aufgaben des Tages. Durch Spracheingabe lassen sich neue Aufgaben möglichst schnell anlegen.

**Produktprinzip:** Widget zuerst, Aufgabenverwaltung dahinter. Einfachheit vor Funktionsfülle.

## 2. Ziele und Zielgruppe

### Ziele
- Eine vollständige, zuverlässige Android-App entwickeln und im Google Play Store veröffentlichen.
- Agentic Coding anhand eines echten, überschaubaren Produkts erlernen.
- Ohne eigenen Backend-Server und ohne verpflichtendes Benutzerkonto auskommen.
- Eine international nutzbare App mit optionalem einmaligem Pro-Kauf ermöglichen.

### Zielgruppe
- Privatpersonen, Berufstätige, Familienorganisatoren und Vereinsaktive, die persönliche Aufgaben visuell planen.
- Menschen, die ihren Homescreen häufig verwenden und Aufgaben schnell per Sprache erfassen möchten.

### Erfolgskriterien (Produktziele, keine Prognosen)
- Ein typischer Tagesplan ist im Monatswidget ohne Öffnen der App erfassbar.
- Eine einfache Sprachaufgabe kann nach Erkennung mit einer Bestätigung angelegt werden.
- Ein Aufgabenstatus lässt sich in der Tagesansicht mit einem Tippen ändern.
- Mindestens 80 % einer kleinen Gruppe von Testpersonen können ohne Anleitung eine Aufgabe erstellen, im Widget finden und erledigen (Zielwert für den Beta-Test).
- Keine bekannten kritischen Fehler bei Datenspeicherung, Datumsberechnung oder Widget-Aktualisierung vor dem Release.

## 3. Abgrenzung und Prioritäten

**MUST:** für Version 1.0 erforderlich.  
**SHOULD:** nur umsetzen, wenn die MUST-Anforderungen stabil funktionieren.  
**LATER:** nicht Bestandteil des ersten Releases.

| ID | Funktion | Priorität |
|---|---|---|
| F01 | Lokale Aufgabenverwaltung inkl. Erledigen und Wiederöffnen | MUST |
| F02 | Kategorien mit individuellen Farben | MUST |
| F03 | Monatskalender in der App und Tagesansicht | MUST |
| F04 | Monatskalender-Homescreen-Widget inkl. Aufgabenanzahl und geriffelter Striche | MUST |
| F05 | Direkter Einstieg in die Spracheingabe vom Widget | MUST |
| F06 | Sprachaufgabe mit Datum, Uhrzeit und Kategorie erkennen und bestätigen | MUST |
| F07 | Posteingang für undatierte Aufgaben, überfällige Aufgaben | MUST |
| F08 | Aufgabenbezogene lokale Erinnerungen | MUST |
| F09 | Einfache wiederkehrende Aufgaben | MUST |
| F10 | Deutsch und Englisch, Hell- und Dunkelmodus | MUST |
| F11 | Lokaler Datenexport und -import | SHOULD (vor einem öffentlichen Release empfohlen) |
| F12 | Weitere Widget-Größen und Layoutoptionen | SHOULD |
| F13 | Optionaler einmaliger Pro-Kauf | SHOULD nach erfolgreicher Beta |
| F14 | Synchronisation mit Google Tasks / Google Kalender | LATER |
| F15 | Benutzerkonten, Familienfreigabe, Cloud-Sync, Web-/iOS-App | LATER |

Nicht vorgesehen: Werbung, KI-Chatbot, Projektmanagement mit komplexen Abhängigkeiten, Gamification, Fitness- oder Gewohnheitstracker, vollständiger Ersatz des Systemkalenders.

## 4. Informationsarchitektur und Ansichten

### S01 – Monatsansicht (Startbildschirm)
- Monatsname mit Jahr; Pfeile für vorherigen und nächsten Monat, Aktion „Heute“.
- Sieben Spalten mit lokalisiertem Wochenbeginn, sechs Wochenzeilen für ein stabiles Raster; angrenzende Monatstage dezent darstellen.
- Pro Tag: Datum, Gesamtzahl der datierten Aufgaben, farbige Aufgabenstriche.
- Tippen auf einen Tag aktualisiert die Tagesliste unterhalb des Kalenders. Bei wenig Platz öffnet sich die Tagesansicht separat.
- Aktionen: neue Aufgabe (+), Mikrofon, Posteingang, Einstellungen.
- Heute durch eine dezente Hervorhebung kennzeichnen; gewählten Tag unabhängig davon markieren.

### S02 – Tagesansicht
- Datum, Anzahl offener und erledigter Aufgaben.
- Aufgaben gruppiert nach Kategorie; offene standardmäßig zuerst, danach erledigte.
- Checkbox zum Erledigen/Wiederöffnen, Titel, optionale Uhrzeit und Erinnerungsindikator.
- Tippen auf den Titel öffnet den Editor.
- Aktionen: Aufgabe hinzufügen, verschieben, löschen, rückgängig machen (soweit möglich).
- Leere Tage zeigen „Keine Aufgaben“ und eine Möglichkeit zum Anlegen.

### S03 – Aufgabeneditor
Pflichtfeld: Titel (nach Trim nicht leer). Optionale Felder:
- Datum (Standard: gewählter Tag; bei Einstieg über Posteingang undatiert).
- Uhrzeit, Beschreibung, Kategorie, Erinnerung, Wiederholung.
- Speichern, Abbrechen; bestehende Aufgaben können gelöscht werden.
- Kein automatischer Datenverlust beim versehentlichen Schließen mit Änderungen: Entwurf erhalten oder Rückfrage.

### S04 – Spracheingabe
- Kurzer Aufnahmebildschirm mit sichtbarem Mikrofonstatus und Abbruch.
- Erkannter Originaltext und ausgefüllte, editierbare Aufgabenfelder.
- Nutzer bestätigt die Aufgabe vor dem Speichern.
- Bei Fehlern: erneut sprechen oder manuell eingeben.
- Unbekannte Kategorien und mehrdeutige Datumsangaben werden nicht stillschweigend falsch zugeordnet.

### S05 – Posteingang / Überfällig
- Undatierte offene Aufgaben separat anzeigen; sie erscheinen nicht im Kalenderraster.
- Überfällige Aufgaben anzeigen, die vor heute datiert und noch offen sind.
- Aufgaben lassen sich einem Datum zuordnen oder explizit auf heute/morgen verschieben.
- Kein automatisches Verschieben überfälliger Aufgaben: ursprünglicher Tag und Verlauf bleiben erhalten.

### S06 – Einstellungen
- Kategorien anlegen, umbenennen, Farbe ändern, archivieren.
- Sprache (Systemsprache bzw. Deutsch/Englisch), Hell/Dunkel/System, Wochenbeginn (lokale Vorgabe).
- Widget-Hilfe mit Anleitung zum Hinzufügen.
- Datensicherung, Datenschutzinformationen, optional Pro-Funktionen (falls umgesetzt).
- Kategorien mit bestehenden Aufgaben nicht ersatzlos löschen. Archivieren erhält historische Aufgaben und Farben.

## 5. Spezifikation des Kalenderwidgets (zentrales Feature)

### 5.1 Aufbau
Empfohlenes Startformat: ca. 4 × 4 Rasterplätze des Launchers (keine feste physische Größe). Das Widget zeigt einen Monat; es muss sich an die tatsächlichen verfügbaren Abmessungen anpassen.

```text
             Januar 2027            <  >  Mic  +

             Mo   Di   Mi   Do   Fr   Sa   So
                                   1    2    3
              4    5    6    7    8    9   10
             11   12⁵  13   14   15   16   17
                  ━━━   ← offene Aufgabe
                  ▒▒▒   ← erledigte Aufgabe
                  ━━━
             18   19   20   21   22   23   24
             25   26   27   28   29   30   31
```

Die Skizze illustriert lediglich die Darstellung; das tatsächliche Widget verwendet ein sauberes, gleichmäßiges Monatsraster und Kategorie-Farben.

### 5.2 Verbindliche Darstellungsregeln
- Jeder Kalendertag zeigt sein Datum.
- Kleine Zahl oben rechts: **alle Aufgaben des Tages (offen + erledigt)**. Bei 0 keine Zahl. Dadurch verschwindet die geleistete Arbeit nicht nach dem Abhaken.
- Ein Strich entspricht genau einer Aufgabe; die Farbe entspricht ihrer Kategorie.
- Offen: durchgezogener horizontaler Strich.
- Erledigt: horizontaler Strich derselben Farbe mit deutlich sichtbarer diagonaler Riffelung/Schraffur (nicht einfach eine andere Kategorie-Farbe).
- Alle Aufgaben erledigt: optional zusätzlich kleiner grüner Haken, sofern Platz vorhanden.
- Überfälliger Tag: dezenter roter Rahmen plus Statussymbol, wenn mindestens eine offene Aufgabe vor heute liegt. Heutige offene Aufgaben sind nicht allein wegen des Datums überfällig.
- Sortierung der Striche: stabil nach Kategorienreihenfolge, dann Uhrzeit (ohne Uhrzeit zuletzt), Erstellungsreihenfolge als Tie-Breaker. Erledigen verändert das Muster, nicht die Position des Strichs.
- Bei begrenztem Platz: so viele einzelne Striche wie lesbar, als Standardziel bis zu vier. Zusätzliche Aufgaben bleiben über die Gesamtzahl sichtbar; bei ausreichendem Platz zusätzlicher Überlaufhinweis „+N“. Keine Darstellung, die fälschlich behauptet, alle Aufgaben seien sichtbar oder erledigt.
- Keine Aufgabentitel im Monatswidget (bewusst kompakt). Optional später in größeren Varianten.
- Hell- und Dunkelmodus: sowohl Farbe als auch Schraffur müssen erkennbar sein. Kategorie-Farben dürfen für Kontrast angepasst dargestellt werden, ohne ihre Zuordnung zu verlieren.

### 5.3 Interaktion
- Tag antippen → App öffnet genau diesen Tag mit Aufgabenliste.
- „+“ → Editor zum schnellen Anlegen (heute voreingestellt).
- Mikrofon → Spracheingabeansicht; kein heimlicher Mikrofonzugriff im Hintergrund.
- Monatspfeile → Monat im Widget wechseln; Monat pro Widget-Instanz speichern. „Heute“ in der App bzw. optional im Widget.
- Statusänderungen in App und Widget müssen denselben Datenbestand verwenden.

### 5.4 Aktualisierung und technische Machbarkeit
- Nach Erstellen, Ändern, Löschen, Verschieben, Erledigen und Kategorieänderungen Aktualisierung aller Widget-Instanzen anstoßen.
- Nach Neustart, Datumswechsel und Zeitzonenwechsel korrekte Darstellung sicherstellen.
- Keine permanente Hintergrundschleife zum Aktualisieren.
- Bei minimaler Größe muss mindestens Datum und Aufgabenanzahl lesbar sein; ansonsten deutlicher Hinweis, Widget zu vergrößern.
- Vor der restlichen Implementierung einen technischen Android-Prototyp bauen: Monat mit Testdaten, farbige und geriffelte Striche, Navigation, Tap-Aktionen, Hell/Dunkel und Resize auf realen Geräten. Android-Launcher unterscheiden sich.
- Glance ist der bevorzugte Weg. Falls die Riffelung mit Standard-Komponenten nicht zuverlässig umsetzbar ist, lokal gerenderte Bildressourcen/Bitmaps für die Striche prüfen; dabei Tageszellen weiterhin als zugängliche anklickbare Elemente realisieren. Keine technische Zusage vor dem Spike.

## 6. Spracheingabe – fachliche Anforderungen

Die Eingabe wird in zwei getrennten Schritten verarbeitet: Speech-to-Text und deterministische Interpretation des Texts. Ein kostenpflichtiges LLM ist für 1.0 nicht vorgesehen.

Beispiel (angenommen heute ist Dienstag, 22.12.2026):
> „Am Freitag um 17 Uhr Winterreifen abholen, Kategorie Privat, erinnere mich eine Stunde vorher.“

| Feld | Ergebnis |
|---|---|
| Titel | Winterreifen abholen |
| Datum | Freitag, 25.12.2026 |
| Uhrzeit | 17:00 |
| Kategorie | Privat |
| Erinnerung | 16:00 |

Weitere Eingabebeispiele:
| Eingabe | Erwartung |
|---|---|
| „Morgen Milch kaufen“ | Titel Milch kaufen; Datum morgen |
| „Übermorgen um achtzehn Uhr Bericht schreiben“ | Datum übermorgen; Uhrzeit 18:00 |
| „Montag um neun Zahnarzt anrufen“ | Nächster passender Montag; Datum/Uhrzeit bestätigen |
| „Am 15. Januar Versicherung anrufen“ | Nächster passender 15. Januar, sichtbar bestätigen |
| „Einkaufen“ | Titel Einkaufen, ohne explizites Datum: gewählter Tag bzw. heute; im Posteingang undatiert |
| „Brot kaufen, Kategorie Einkauf“ | Kategorie bei eindeutiger Übereinstimmung setzen |
| „Erinnere mich eine Stunde vorher“ ohne Uhrzeit | Fehlende Uhrzeit abfragen oder keine Erinnerung setzen |

MUST-Regeln:
- Deutsch und Englisch unterstützen; Datumslogik anhand referenzierbarer Uhr und Gerätesprache testbar.
- Relative Datumsbegriffe, Wochentage, absolute Datumsangaben, häufige Uhrzeitformen und explizite Kategorien erkennen.
- Keine Aufgabe automatisch speichern, wenn der Nutzer noch nicht bestätigt hat.
- Bei Teil-Erkennung Rohtext erhalten und bearbeitbare Felder vorfüllen.
- Keine Kategorie aus dem Aufgabentitel erraten müssen; Standard „Ohne Kategorie“, sofern keine gewählt.
- Ohne Mikrofonberechtigung bleibt die vollständige manuelle Eingabe möglich.
- Standardmäßig keine Audioaufnahmen speichern. Spracherkennung kann abhängig von Gerät und Erkennungsdienst Internet benötigen; offline-fähige Erkennung bevorzugen, wenn verfügbar. Dem Nutzer dies transparent erklären.
- Geplante Erkennungsfunktionen zuerst mit Text-Parser-Unit-Tests absichern; Spracherkennung als austauschbare Schnittstelle behandeln.

## 7. Aufgabenlogik

### Status und Fälligkeit
- OPEN und COMPLETED genügen für V1; erledigte Aufgaben behalten Datum und Kategorie.
- completedAt wird beim Erledigen gesetzt, beim Wiederöffnen entfernt.
- Verschieben erfolgt explizit; neue Datumszuordnung aktualisiert Widget und Erinnerung.
- Überfällig = OPEN und Fälligkeitsdatum liegt vor dem lokalen heutigen Datum.
- Aufgaben ohne Datum dürfen weder überfällig sein noch im Kalender erscheinen.

### Wiederholung
MVP: täglich, wöchentlich (ein oder mehrere Wochentage), monatlich an einem festen Kalendertag. Optional jährlich später.
- Jede Wiederholung ist eine eigenständig erledigbare Instanz. Erledigen darf nicht alle zukünftigen Aufgaben erledigen.
- Zeitbasierte Planung bleibt am vorgesehenen Kalendertag; Erledigungsdatum verschiebt die Serie nicht.
- Monatsregel für z. B. den 31.: in kürzeren Monaten am letzten Tag des Monats ausführen (vorgeschlagen).
- Bearbeiten/Löschen: „Nur diese Aufgabe“ oder „Diese und zukünftige“; bereits erledigte historische Instanzen bleiben erhalten.
- Wiederholte Instanzen nur für einen begrenzten Zeitraum erzeugen oder berechnen; keine unendliche Datenmenge. Keine doppelten Instanzen bei Neustart oder erneutem Synchronisieren interner Zustände.

### Erinnerungen
- Eine optionale Erinnerung pro Aufgabeninstanz; Zeitpunkt frei wählbar oder relativ zur Fälligkeit.
- Nachricht nennt Titel und öffnet die Aufgabe. Erledigen, Löschen, Terminänderung und Wiederöffnen berücksichtigen.
- Keine Erinnerung für bereits vergangene Termine nachträglich ungefragt auslösen.
- Wenn Android-Berechtigungen oder Energiesparregeln Benachrichtigungen einschränken, darauf hinweisen und Einstellungen anbieten. Keine Garantie sekundengenauer Zustellung.

## 8. Datenmodell (fachlicher Vorschlag)

| Entität | Wesentliche Felder |
|---|---|
| Task | id, title, description?, categoryId?, dueDate?, dueTime?, status, createdAt, updatedAt, completedAt?, recurrenceId?, originalOccurrenceDate? |
| Category | id, name, colorHex, sortOrder, archived |
| Recurrence | id, Startdatum, Frequenz, Intervall, Wochentage?, Monatstag?, Enddatum? |
| Reminder | id, taskId, Zeitpunkt oder relativer Offset, enabled |
| WidgetSettings | appWidgetId, angezeigter Monat, Layoutoptionen |
| AppSettings | Sprache, Theme, Wochenbeginn |

- dueDate als Kalenderdatum (LocalDate-Konzept), Uhrzeit optional (LocalTime-Konzept); nicht als UTC-Mitternacht modellieren.
- Zeitstempel wie createdAt als absolute Zeitpunkte. Erinnerungszeitpunkt aus Datum/Uhrzeit und lokaler Zeitzone bestimmen, einschließlich Sommerzeit. Das geplante lokale Datum soll bei Reisen nicht versehentlich einen Tag springen.
- Stabile IDs, eindeutige Serieninstanzen, Datenbanktransaktionen für zusammengehörige Änderungen.
- Schema-Migrationen müssen bestehende Daten erhalten. Keine destruktive Datenbankmigration im Release.
- Export/Import, sofern umgesetzt: versioniertes UTF-8-JSON, vollständige Daten, Eingabeprüfung vor Import, keine stillen Duplikate oder Überschreibung; Vorschau und Bestätigung.

## 9. Nichtfunktionale Anforderungen

- **Offline-first:** Aufgaben, Kalender, Widget und Kategorien funktionieren ohne Internet und ohne eigenes Backend. Ausnahme: systemabhängiger Spracherkennungsdienst und optional Play-Kauf.
- **Datenschutz:** kein Konto, keine Werbe-SDKs, keine unnötigen Berechtigungen; Mikrofon erst bei aktiver Sprachfunktion. Store-Datenschutzhinweise müssen das tatsächlich implementierte Verhalten widerspiegeln.
- **Zuverlässigkeit:** gespeicherte Aufgaben überleben Prozessende, Neustart und App-Updates.
- **Performance:** Monatsansicht und Änderungen mit mehreren Tausend Aufgaben flüssig nutzbar; gezielter Test mit 5.000 Aufgaben, ohne die komplette Historie bei jeder Widget-Aktualisierung zu laden.
- **Barrierefreiheit:** Touch-Ziele, skalierbare Schrift, Kontrast, TalkBack-taugliche Tagesbeschreibung (z. B. „12. Januar, fünf Aufgaben, zwei erledigt“); Status darf nicht nur durch Farbe vermittelt werden.
- **Internationalisierung:** Strings aus Ressourcen, lokalisierte Datumsformate, Wochenbeginn und Pluralformen; kein fest eingebauter deutscher Kalendermonat.
- **Fehlerbehandlung:** verständliche Hinweise bei Datenbank-/Importfehlern, verweigerter Berechtigung und nicht verfügbarem Sprachdienst.
- **Wartbarkeit:** klare Modulgrenzen, automatische Tests und kleine nachvollziehbare Git-Commits.

## 10. Technischer Lösungsrahmen (Vorschlag, kein bereits getesteter Stack)

- Android Studio, Kotlin, Jetpack Compose für die App.
- Jetpack Glance für Widget, mit technischer Validierung vor Produktentwicklung.
- Room für lokale Persistenz, Kotlin Coroutines/Flow für beobachtbaren Datenbestand.
- MVVM: Compose UI → ViewModel → Use Cases/Repository → Room.
- Hilt für Dependency Injection; einfache manuelle DI als vertretbare Alternative, falls Hilt im Spike unnötige Komplexität verursacht.
- DataStore für Einstellungen, Android SpeechRecognizer über Adapter, separate regelbasierte Parser-Bibliothek.
- Android-kompatible lokale Benachrichtigungsplanung; genaue Wahl von WorkManager/AlarmManager nach Anforderungen, Betriebssystemversion und Berechtigungen.
- GitHub, CI mit Gradle Build und Unit-Tests; GitHub Copilot Agent Mode oder bevorzugter lokaler Coding-Agent.
- minSdk vorläufig 26 (Android 8), abhängig vom Widget-Spike und ausgewählten Bibliotheken prüfen; targetSdk und Play-Anforderungen zum Veröffentlichungszeitpunkt anhand offizieller Dokumentation festlegen.

## 11. Akzeptanzkriterien und Testfälle

| Test-ID | Szenario | Erwartung |
|---|---|---|
| T01 | Aufgabe für 12.01. erstellen | Gesamtzahl steigt um 1, Strich in Kategorie-Farbe erscheint in App und Widget |
| T02 | Eine von fünf Aufgaben erledigen | Zahl bleibt 5; genau der betroffene Strich wird geriffelt; 4 Aufgaben offen |
| T03 | Erledigte Aufgabe wieder öffnen | Strich wieder durchgezogen, Gesamtzahl unverändert |
| T04 | Kategorie-Farbe ändern | Zugehörige Striche aktualisiert, Statusmuster unverändert |
| T05 | Aufgabe auf Folgetag verschieben | Ausgangstag verliert, Zieltag erhält Aufgabe; Erinnerung angepasst |
| T06 | Aufgabe ohne Datum anlegen | Im Posteingang, nicht im Widget |
| T07 | 12 Aufgaben an einem Tag, kleines Widget | Zahl 12 sichtbar; lesbare Anzahl Striche; Tagesansicht zeigt alle 12 |
| T08 | Monatswechsel/Schaltjahr (Feb. 2028) | 29. Februar und Wochentage korrekt |
| T09 | Tag im Widget antippen | Genau das gewünschte Datum wird geöffnet |
| T10 | Mikrofon im Widget antippen, Berechtigung verweigern | Manuelle Eingabe zugänglich, kein Absturz |
| T11 | Beispielsatz „Morgen um 17 Uhr ...“ | Datum und Uhrzeit korrekt erkannt, vor Speicherung editierbar |
| T12 | Gesamte App ohne Netz nutzen | Manuelle Aufgabenverwaltung und Widget voll nutzbar |
| T13 | Prozess beenden, Neustart, Upgrade | Daten und Status erhalten, Widget ggf. neu aktualisiert |
| T14 | Serienaufgabe einmal erledigen | Nur diese Instanz erledigt; keine Dubletten |
| T15 | Erinnerung auslösen, Aufgabe zuvor erledigen | Fällige offene Aufgabe erinnert; erledigte Aufgabe nicht mehr erinnert |
| T16 | Überfällige Aufgabe verschieben/erledigen | Roter Tagesrahmen entfällt, wenn keine weitere offene Aufgabe überfällig ist |
| T17 | Hell-/Dunkelmodus, Launcher-Resize | Striche und Schraffur lesbar, keine abgeschnittenen Zahlen |
| T18 | Zwei Widget-Instanzen mit unterschiedlichen Monaten | Beide erhalten Datenänderungen, Ansichtsmonate unabhängig |
| T19 | Zeitzonenwechsel und Sommerzeit | Angezeigte Kalendertage bleiben korrekt; Erinnerungen entsprechend neu geplant |
| T20 | Aufgabe löschen / Import fehlerhafter Datei | Keine verwaisten Erinnerungen; fehlerhafter Import verändert keine Daten |

Teststrategie: Parser, Datumslogik, Wiederholungen und Repository per Unit-/Integrationstests; Compose-UI-Tests für Standardabläufe, Widget manuell auf mindestens zwei unterschiedlichen Launchern und unterschiedlichen Bildschirmgrößen testen.

## 12. Umsetzung in vertikalen Meilensteinen

| Meilenstein | Ergebnis / Definition of Done |
|---|---|
| M0 – Machbarkeits-Spike | Android-Demo-Widget mit Monatsraster, Strichen und Riffelung, Resize, Tag-Tap, Mikrofon-Einstieg. Entscheidung über Glance dokumentiert. |
| M1 – Fundament | Git-Repository, Gradle Build, Architektur, Datenmodell, Room, erste Tests und Einstellungen. |
| M2 – Nutzbarer Kern | Aufgabe erstellen/ändern/erledigen/löschen, Kategorien, Tages- und Monatsansicht, Posteingang. |
| M3 – Live-Widget | Echte lokale Aufgaben erscheinen im Widget, Aktualisierung und Monatswechsel funktionieren. T01–T09 und T17–T18 bestanden. |
| M4 – Sprache | Erkennung, Parser, Korrektur/Bestätigung, direkter Einstieg aus Widget. T10–T11 bestanden. |
| M5 – Planung | Erinnerungen, Wiederholungen, überfällige Aufgaben, lokalisierte Kalenderlogik. |
| M6 – Beta | Reale Geräte, Englisch/Deutsch, Dark Mode, Offline-Test, Datenmigration, Nutzerfeedback; Priorität auf störungsfreien Kernnutzen. |
| M7 – Release | Store-Listing, Screenshots, Datenschutz, erforderliche Play-Tests, signiertes Release, Freigabe durch Product Owner. Optional Pro erst nach Validierung. |

**Wichtig:** Der Widget-Spike steht bewusst am Anfang. Erst prüfen, dass das zentrale Alleinstellungsmerkmal technisch und optisch überzeugend funktioniert, bevor viel Zeit in Nebenfunktionen fließt.

## 13. Arbeitsregeln für den Coding-Agenten

1. PRD lesen; keine Features außerhalb des aktuellen Meilensteins ohne Zustimmung entwickeln.
2. Vor Änderungen einen kurzen Plan mit betroffenen Komponenten und Akzeptanzkriterien vorlegen.
3. Bestehende Projektkonventionen respektieren; keine unnötigen Abhängigkeiten oder großen Refactorings.
4. Bei fachlicher Mehrdeutigkeit den Product Owner fragen oder Annahme dokumentieren.
5. Tests mit jeder Änderung ergänzen, Build ausführen, Fehler beheben; nicht nur behaupten, dass etwas funktioniert.
6. Keine Zugangsdaten, API-Schlüssel, Signaturschlüssel oder personenbezogenen Daten ins Repository schreiben.
7. Keine Veröffentlichung, kostenpflichtige Schnittstelle oder Cloud-Ressource ohne Freigabe.
8. Nach jedem Meilenstein Ergebnis, durchgeführte Tests, offene Risiken und nötige manuelle Prüfungen dokumentieren.

### Erster Auftrag an den Agenten
> Lies dieses PRD. Implementiere ausschließlich M0 als kleines Kotlin-Android-Projekt. Der Schwerpunkt liegt auf einem funktionierenden Homescreen-Monatswidget mit farbigen durchgezogenen und geriffelten Strichen, täglicher Gesamtaufgabenanzahl, mindestens vier Beispielkategorien, Tages-Tap, Mikrofon-Einstieg und Anpassung an die Widget-Größe. Nutze zunächst lokale Beispieldaten. Zeige mir vorab deinen Architekturplan, dokumentiere technische Einschränkungen und stelle eine lokal installierbare Debug-App mit Build- und Testanleitung bereit. Beginne noch nicht mit Room, Billing oder Synchronisation. Stoppe nach M0 zur Abnahme.

## 14. Monetarisierung und Veröffentlichung

- Erste Beta kostenlos, ohne Werbung und ohne Paywall für die Widget-Kernfunktion.
- Vorschlag nach Beta: einmaliger Pro-Kauf von ca. 4,99 € für erweiterte Widget-Anpassung, mehr Komfortfunktionen und ggf. erweiterte Sprachregeln. Grundlegende Spracheingabe und Kernwidget sollen erlebbar bleiben.
- Keine Datenbestände beim Verlust oder Wechsel der Pro-Berechtigung löschen.
- Kein Abo geplant. Preisgestaltung, tatsächliche Zahlungsbereitschaft und Store-Gebühren sind noch zu validieren.
- Vor Release separat prüfen: Name und Marke, Anforderungen des Google Play Stores (inkl. Testverfahren, Ziel-API, Abrechnung, Datenschutz), notwendige Developer-Konten, Store-Texte und Screenshots.
- Kein Veröffentlichungsdatum fest zugesagt; Releases folgen den Abnahmekriterien, nicht einem starren Zeitplan.

## 15. Offene Entscheidungen zur Product-Owner-Freigabe

1. Produktname TaskGrid oder Alternative (Name noch nicht recherchiert).
2. Zahl im Widget: vorgeschlagen und hier spezifiziert als Gesamtzahl offen + erledigt, nicht nur offene Aufgaben.
3. Standard-Kategorien: Arbeit, Privat, Einkaufen, Verein; Nutzer können frei anpassen.
4. Maximal sichtbare Striche: dynamisch nach Widget-Größe, vier als Startziel. Eine Zahl bleibt auch bei Überlauf sichtbar.
5. Riffelwinkel und genaue Optik: abhängig vom visuellen Ergebnis des M0-Spikes.
6. Monatswiederholung am 29.–31.: vorgeschlagen letzter verfügbarer Tag, wenn Monat kürzer.
7. Spracheingabe: Bestätigungsdialog obligatorisch für die erste Version; später optionaler Schnellmodus denkbar.
8. Abgrenzung und Preis späterer Pro-Funktionen.
9. Ob unterschiedliche Geräte unterstützt werden sollen, auf denen Spracheingabe nur online möglich ist.
10. Datenexport/-import vor oder direkt nach der Beta (vor öffentlichem Release empfohlen).

Die in diesem PRD genannten Defaults sind Produktvorschläge, nicht bereits bestätigte Einzelentscheidungen von Martin. **Die fachliche Kernidee – Monatswidget, farbige Aufgabenstriche, tägliche Anzahl, geriffelte erledigte Striche und Spracheingabe – bleibt verbindlicher Ausgangspunkt.**
