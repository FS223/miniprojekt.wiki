# Mini-Pflichtenheft: Kursverwaltung

## Problemstellung und Anforderungen
### Problemstellung:
Die in Deutschland ansässige Fitnessstudiokette "Kraftklub", bestehend aus 4 Standorten und etwa 50 Mitarbeitern, hat uns, die FS223 GmbH & Co. KG, mit der Entwicklung einer Software zur Erstellung und Verwaltung von Fitnesskursen beauftragt. Aktuell erfolgt die Kursverwaltung schriftlich auf Papier, was in vielerlei Hinsicht ineffizient und unsicher ist, da viel Papiermüll entsteht und die Dokumente sehr leicht verloren gehen können.

### Anforderungen:
**Mussziele**:
- Anzeige einer einfachen Listenübersicht aller Kurse
- Öffnen der Detailansicht per Klick auf den Kurs
- Bearbeiten der Kursdetails auf der Detailansicht über Bearbeiten-Button
- Speichern der geänderten Kursdetails per Speicher-Button
    
**Sollziele**:
- Datenvalidierung
- Hinzufügen von Kursen über Button auf der Listenübersicht
    - Öffnet leere Detailansicht zum Erstellen des neuen Kurses
- Löschen von Kursen über Button auf der Listenübersicht
    
**Kannziele**:
- Kursleiter im Kurs verwalten
- Kursabbruch-Benachrichtigung bei nicht genügend Kursteilnehmern
- Mehrere Kurse auf einmal löschen mithilfe von Checkboxen auf der Listenübersicht

**Abgrenzung**:
- Erstellung/ Verwaltung von Kundenkonten
- Erstellung/ Verwaltung von Mitarbeiterkonten
- Erstellung/ Verwaltung einer PostgreSQL-Datenbank

## Produkteinsatz
### Anwendungsbereiche
Kursübersicht:
* Listenübersicht aller existierenden Kurse
* Detailfenster zur Detailansicht existierender Kurse
* Detailfenster zur Erstellung/ Bearbeitung neuer Kurse
### Zielgruppe
* Mitarbeiter und Administratoren des Fitnessstudios

## Abgrenzung und Funktionsumfang
Unser Projekt umfasst ausschließlich die Kursverwaltung. Dazu gehört die Erstellung und Implementierung eines Templates zur groben Listenübersicht aller Kurse, sowie ein Template zur Darstellung einer Detailansicht eines spezifischen Kurses. Die Kursklasse die wir erstellen, besteht aus Kursinformationen, Termindaten und eingetragenen Kunden. Der Mitarbeiter oder Administrator soll in der Lage sein neue Kurse zu erstellen oder bestehende Kurse bearbeiten zu können. Die bestehenden Kurse entnehmen wir der Datenbank und neue Kurse werden dort eingepflegt.
Wir sind nicht verantwortlich für die Kundenkonten, die wir in unsere Kurse einpflegen, da der Bereich Kundenverwaltung von einem anderem Team übernommen wird. Das selbe gilt für die Datenbank auf die wir zugreifen und die Mitarbeiter-/ Administratorkonten die erstellt werden.

## Datenmodell
![Datenmodell](https://github.com/FS223/miniprojekt/assets/168530576/f96ac731-4139-4a61-aa1b-8bff0508fa98)

## Anwendungsfalldiagramm
![Kursverwaltung Use Case](https://github.com/FS223/miniprojekt/assets/168530576/99451020-4514-41b3-a4e2-8dc809eb9d30)

## Skizze der Benutzerführung
![image](https://github.com/FS223/miniprojekt/assets/155109510/315553c8-079a-4bdb-887b-7b44460e632d)

## Testplan
Unten aufzufinden sind Funktionen und wie wir deren Funktionalität testen können.
| Wie                                                             | Funktionalität       | Testmethode    | Erwarteter Ausgang                                                                                |
|-----------------------------------------------------------------|----------------------|----------------|---------------------------------------------------------------------------------------------------|
| Seite mit der Kursliste aufrufen                                | Kursliste anzeigen   | Black-Box-Test | Alle Kurse aus der Datenbank werden angezeigt                                                     |
| Kursdetails aufrufen                                            | Kursdetails anzeigen | Black-Box-Test | Alle Informationen des Kurses werden korrekt angezeigt                                            |
| In der Detailbearbeitung Details ändern und speichern           | Kursdetails ändern   | Black-Box-Test | Die Details wurden geändert und werden in der Übersicht geändert angezeigt                        |
| Löschen-Knopf beim Kurs drücken                                 | Kurs löschen         | Black-Box-Test | Kurs wird nicht mehr angezeigt                                                                    |
| Auf Hinzufügen-Knopf drücken, Details ausfüllen und abspeichern | Kurs hinzufügen      | Black-Box-Test | Neuer Kurs mit korrekten Informationen wird angezeigt                                             |
| Eingabe von korrekten Daten                                     | Eingabevalidierung   | Black-Box-Test | Objekte werden mit korrekten Daten erstellt                                                       |
| Eingabe von inkompatiblen/ unsinnigen Daten                     | Eingabevalidierung   | Black-Box-Test | Objekte werden nicht erstellt und Fehler werden angezeigt bzw. eine andere Eingabe wird gefordert |

### Qualitätsziele
| Qualitätsziel                                                             | Qualitätskriterien       | Qualitätserreichung    | Qualitätskontrolle                                                                                |
|-----------------------------------------------------------------|----------------------|----------------|---------------------------------------------------------------------------------------------------|
| Seite mit der Kursliste aufrufen                                | Kursliste anzeigen   | Black-Box-Test | Alle Kurse aus der Datenbank werden angezeigt                                                     |
| Kursdetails aufrufen                                            | Kursdetails anzeigen | Black-Box-Test | Alle Informationen des Kurses werden korrekt angezeigt                                            |
| In der Detailbearbeitung Details ändern und speichern           | Kursdetails ändern   | Black-Box-Test | Die Details wurden geändert und werden in der Übersicht geändert angezeigt                        |
| Löschen-Knopf beim Kurs drücken                                 | Kurs löschen         | Black-Box-Test | Kurs wird nicht mehr angezeigt                                                                    |
| Auf Hinzufügen-Knopf drücken, Details ausfüllen und abspeichern | Kurs hinzufügen      | Black-Box-Test | Neuer Kurs mit korrekten Informationen wird angezeigt                                             |
| Eingabe von korrekten Daten                                     | Eingabevalidierung   | Black-Box-Test | Objekte werden mit korrekten Daten erstellt                                                       |
| Eingabe von inkompatiblen/ unsinnigen Daten                     | Eingabevalidierung   | Black-Box-Test | Objekte werden nicht erstellt und Fehler werden angezeigt bzw. eine andere Eingabe wird gefordert |

## Darstellung des geplanten Systems
### Klassendiagramm/ERM:
![Klassendiagramm Kursverwaltung](https://github.com/FS223/miniprojekt/assets/155109510/98daa52f-a7ce-4c82-a3cb-a2eb23bf1dec)

## Organisatorisches und Technisches Umfeld
Zur Organisation wird ein GitHub Repository verwendet indem sowohl die Zwischenstände der Applikation, als auch die Rahmenbedingungen und organisatorischen Informationen gespeichert werden. Die Entwicklung der C# WPF-Anwendung wird in Microsoft Visual Studio durchgeführt. 

**Entwicklung:**
- Visual Studio
- C#
- WPF

**Organisation:**
- GitHub

## Schnittstellenbeschreibung:
Als Schnittstelle nutzen wir eine PostgreSQL Datenbank, in der unsere Tabellen liegen. Außerdem gibt es die User-Eingaben der Mitarbeiter und Administratoren, die wir bei der Erstellung neuer Fitnesskurse benötigen.
