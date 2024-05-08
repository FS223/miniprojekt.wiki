# Mini-Pflichtenheft: Kursverwaltung

## 1. Problemstellung und Anforderungen
### Problemstellung:
Die in Deutschland ansässige Fitnessstudiokette "Kraftklub", bestehend aus 4 Standorten und etwa 50 Mitarbeitern, hat uns, die FS223 GmbH & Co. KG, mit der Entwicklung einer Software zur Erstellung und Verwaltung von Fitnesskursen beauftragt.

### Anforderungen:
****Mussziele:
- Anzeige einer einfachen Listenübersicht aller Kurse
- Öffnen der Detailansicht per Klick auf den Kurs
- Bearbeiten der Kursdetails auf der Detailansicht über Bearbeiten-Button
- Speichern der geänderten Kursdetails per Speicher-Button
    
****Sollziele:
- Datenvalidierung
- Hinzufügen von Kursen über Button auf der Listenübersicht
    - Öffnet leere Detailansicht zum Erstellen des neuen Kurses
- Löschen von Kursen über Button auf der Listenübersicht
    
****Kannziele:
- Kursleiter im Kurs verwalten
- Kursabbruch-Benachrichtigung bei nicht genügend Kursteilnehmern
- Mehrere Kurse auf einmal löschen mithilfe von Checkboxen auf der Listenübersicht


## 2. Anwendungsfalldiagramm
![Kursverwaltung Use Case](https://github.com/FS223/miniprojekt/assets/168530576/99451020-4514-41b3-a4e2-8dc809eb9d30)

## 3. Skizze der Benutzerführung
[Hier zeichnest du eine einfache Skizze der Benutzeroberfläche und erklärst kurz die Navigation und die Interaktionsmöglichkeiten für den Benutzer.]

## 4. Testplan
[Hier legst du fest, wie das geplante System getestet werden soll, einschließlich der zu testenden Funktionen, Testmethoden und Kriterien für den Erfolg.]

| Wie                                                             | Funktionalität       | Testmethode    | Erwarteter Ausgang                                                         |
|-----------------------------------------------------------------|----------------------|----------------|----------------------------------------------------------------------------|
| Seite mit der Kursliste aufrufen                                | Kursliste anzeigen   | Black-Box-Test | Alle Kurse aus der Datenbank werden angezeigt                              |
| Kursdetails aufrufen                                            | Kursdetails anzeigen | Black-Box-Test | Alle Informationen des Kurses werden korrekt angezeigt                     |
| In Detailbearbeitung wechseln, Details ändern und speichern     | Kursdetails ändern   | Black-Box-Test | Die Details wurden geändert und werden in der Übersicht geändert angezeigt |
| Löschen-Knopf beim Kurs drücken                                 | Kurs löschen         | Black-Box-Test | Kurs wird nicht mehr angezeigt                                             |
| Auf Hinzufügen-Knopf drücken, Details ausfüllen und abspeichern | Kurs hinzufügen      | Black-Box-Test | Neuer Kurs mit korrekten Informationen wird angezeigt                      |

## 5. Darstellung des geplanten Systems
### Klassendiagramm/ERM:
![Klassendigramm Kursverwaltung](https://github.com/FS223/miniprojekt/assets/155109510/09c75e90-c31b-44b4-8be2-d2099dc49f52)

### Schnittstellenbeschreibung:
[Hier beschreibst du die geplanten Schnittstellen und Methoden des Systems, die verwendet werden sollen, um auf die Funktionalitäten zuzugreifen.]

### Grobalgorithmus:
[Wenn nötig, füge hier den Grobalgorithmus der Kernalgorithmen als Pseudo-Code, PAP, Struktogramm oder Aktivitätsdiagramm ein.]
